---
title: "緊急用のアクセスとルートユーザー"
---

この章では、IdP や Identity Center が使えなくなったときに組織に入るための緊急用のアクセス（break-glass）と、メンバーアカウントのルートユーザーの扱いを決めます。第 12 章で日常のログインを会社の ID に寄せたので、ここではその仕組みが止まったときの入り口と、日常では使わない強い認証情報の守り方を扱います。

## 緊急用のアクセスが必要になる場面

IdP が止まったり、Identity Center に障害が起きたりすると、誰も AWS にログインできなくなります。その間に事故が起きても対応できません。そのときに使う入り口を、緊急用のアクセス（break-glass）と呼びます。

## AWS のドキュメントが示す方法

Identity Center のドキュメントは、Identity Center が使えないときのために、IdP から IAM に直接つなぐ緊急用のアカウントを用意し、障害が起きる前に設定して、定期的に試しておくことを勧めています（[緊急時のコンソールへのアクセス](https://docs.aws.amazon.com/singlesignon/latest/userguide/emergency-access.html)、2026 年 12 月時点）。ただしこの方法は、IdP が動いていることが前提です。

IdP も使えない場合について、Well-Architected フレームワークの以前の版のセキュリティの柱は、緊急用のアクセスだけに使う専用のアカウントを用意し、そこに強いパスワードと MFA を設定した IAM ユーザーを作っておく方法を示しています。あわせて、そのアカウントへのログインと操作を EventBridge で見張ること、定期的に試すこと、使った後は認証情報を替えることを勧めています（[緊急用のアクセスの手順](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/sec_permissions_emergency_process.html)、2026 年 12 月時点。このページは過去の版として残されているものです）。

## 専用のアカウントに IAM ユーザーを置く方式

この本では、IdP と Identity Center のどちらが止まっても使えるように、専用のアカウントに IAM ユーザーを置く方式を取ります。

- Security OU に、緊急用のアクセスだけに使うアカウント（break-glass）を作る（第 9 章）。作り方はほかのアカウントと同じく Account Factory を使う。作成先に Security OU を選べない場合は、登録済みの別の OU に作ってから移し、Control Tower のコンソールでアカウントを更新する（第 15 章）
- break-glass のアカウントに、緊急用の IAM ユーザーを作る。持つ人は第 8 章で決めた人（例：自分と上司）で、1 人に 1 ユーザー
- 各ユーザーに、強いパスワードと MFA（セキュリティキー）を設定する。アクセスキーは作らない
- 各メンバーアカウントに、break-glass のアカウントから引き受けられるロールを置く。読み取り用と作業用の 2 つ。StackSets で配る（第 11 章）。配る先の OU には、Workloads と Infrastructure だけでなく、Security と Sandbox も含める
- 管理アカウントにも同じロールを置く。StackSets では配られないため、別に作る

```mermaid
flowchart LR
  U["緊急用の IAM ユーザー（break-glass アカウント）"] --> R1["各メンバーアカウントのロール"]
  U --> R2["管理アカウントのロール"]
  U -. "ログインと操作" .-> N["通知（EventBridge）"]
```

管理アカウントに IAM ユーザーを置かないのは、第 4 章で書いた「管理アカウントには IAM ユーザーを置かない」との整合のためです。緊急用の入り口を別のアカウントに分けておけば、管理アカウントの設定は平常時のまま保てます。

管理アカウントのルートユーザーは、それでも足りないときの最後の手段として残します。守り方は第 8 章のとおりです。

## 使ったときの通知

緊急用のユーザーは、使われたらすぐに分かるようにします。break-glass のアカウントで、コンソールへのログインを検知する EventBridge のルールを作り、SNS からメールやチャットに通知します。

```hcl
resource "aws_cloudwatch_event_rule" "break_glass_sign_in" {
  name        = "break-glass-sign-in"
  description = "緊急用のアカウントへのコンソールのログインを通知する"

  event_pattern = jsonencode({
    "source"      = ["aws.signin"]
    "detail-type" = ["AWS Console Sign In via CloudTrail"]
    "detail" = {
      "userIdentity" = {
        "type" = ["IAMUser", "Root"]
      }
    }
  })
}
```

注意が必要なのは、ログインの記録が残るリージョンです。IAM ユーザーのログインは、使ったサインインのエンドポイントによって、us-east-1、us-east-2、eu-north-1、ap-southeast-2、またはリージョンのエンドポイントのリージョンに記録されます。ルートユーザーのログインは、us-east-1、us-east-2、us-west-2 のいずれかに記録されます（[コンソールのサインインのイベント](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-aws-console-sign-in-events.html)、2026 年 12 月時点）。そのため、このルールは記録されうるすべてのリージョンに作ります。第 16 章で使わないリージョンを禁止するときは、このルールが動くように、break-glass のアカウントを例外にします。

break-glass のユーザーが各アカウントのロールを引き受けた操作（`AssumeRole`）は、呼び出した側の break-glass のアカウントの CloudTrail にも記録されます（[CloudTrail での IAM と STS の記録](https://docs.aws.amazon.com/IAM/latest/UserGuide/cloudtrail-integration.html)、2026 年 12 月時点）。ログインとは別のイベントなので、break-glass のアカウントに、次のパターンのルールを足して同じ SNS のトピックに送ります。

```json
{
  "source": ["aws.sts"],
  "detail-type": ["AWS API Call via CloudTrail"],
  "detail": {
    "eventName": ["AssumeRole"],
    "userIdentity": { "type": ["IAMUser"] }
  }
}
```

コンソールでロールを切り替えた場合に、このルールで拾えるかは、後述の定期的な試験で実際に通知が届くことを確かめます。

管理アカウントのルートユーザーのログインも、同じ形のルール（`userIdentity.type` が `Root`）を管理アカウントに置いて通知します。メンバーアカウントのルートユーザーは、後述のルートアクセスの一元管理で認証情報を消すので、ログインできなくなります。

## 定期的な試験

緊急用のアクセスは、半年に 1 回などの間隔で、実際にログインし、ロールを引き受けられること、通知が届くことを確かめます。試した後は、パスワードを替えます。保管と引き継ぎの方法は第 24 章で扱います。

## メンバーアカウントのルートユーザー

メンバーアカウントのルートユーザーは、IAM のルートアクセスの一元管理で扱います。有効にすると、次の 2 つが使えるようになります（[ルートアクセスの一元管理](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_root-enable-root-access.html)、2026 年 12 月時点）。

| 機能 | できること |
|---|---|
| ルートの認証情報の管理 | メンバーアカウントのルートユーザーのパスワード、アクセスキー、MFA を削除する。削除した後は、メンバーアカウントのルートユーザーでログインできなくなる |
| 特権的な操作 | ルートユーザーでしかできない一部の操作（すべてのプリンシパルを拒否してしまった S3 のバケットポリシーや SQS のポリシーの削除など）を、管理アカウントや委任管理者から行う |

この機能を有効にした後に Organizations で作ったアカウントには、最初からルートユーザーの認証情報がありません。既存のアカウントは、認証情報を削除します。

管理は、IAM の委任管理者（第 10 章で Security Tooling に登録）から行えます。管理アカウントのルートユーザーは、この機能の対象外です。守り方は第 8 章のとおりです。

## チェックリスト

- [ ] break-glass のアカウントと、緊急用の IAM ユーザーを作り、MFA を設定した
- [ ] 各アカウントと管理アカウントに、緊急用のロールを置いた
- [ ] ログインの通知が、記録されうるすべてのリージョンで届くことを確かめた
- [ ] 緊急用のアクセスを試す日を決めた
- [ ] ルートアクセスの一元管理を有効にし、メンバーアカウントのルートの認証情報を削除した

次の第 14 章では、組織全体で脅威と設定の問題を検出し、通知と初動の手順を決めます。
