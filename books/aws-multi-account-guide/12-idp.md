---
title: "会社の ID 管理との連携（IdP）"
---

この章では、会社の ID 管理の仕組み（IdP）と Identity Center をつなぎ、社員が会社の ID で AWS にログインできるようにします。接続の仕組み、Entra ID とつなぐ手順、IdP のグループを使えない場合の選択肢、グループの命名、許可セットと割り当ての Terraform での管理、入社・異動・退職の流れを扱います。後半では、IdP や Identity Center が使えないときの緊急用のアクセスと、メンバーアカウントのルートユーザーの扱いを決めます。

AWS 専用のユーザーとパスワードが残っていると、退職した人のアクセスを止め忘れたり、パスワードの使い回しから侵入されたりします。会社の ID に寄せておけば、IdP でアカウントを止めるだけで、AWS にもログインできなくなります。

Identity Center の構成要素（ID ソース、許可セット、割り当て）は第 6 章で説明しました。この章はその続きです。

## 接続の仕組み

外部の IdP と Identity Center は、2 つの仕組みでつながります。

| 仕組み | 役割 |
|---|---|
| SAML | ログイン。ユーザーは IdP で認証し、その結果を Identity Center が受け取る |
| SCIM | 同期。IdP のユーザーとグループを、Identity Center に自動で作成・更新・削除する |

```mermaid
flowchart LR
  I["IdP（Entra ID など）"] -- "SCIM：ユーザーとグループの同期" --> C["Identity Center"]
  I -- "SAML：ログイン" --> C
  C --> P["許可セット"]
  P --> A1["各アカウント"]
```

SAML だけでもログインはできますが、その場合はユーザーを Identity Center に手で作る必要があります。SCIM も設定し、ユーザーとグループの管理を IdP に任せます。

IdP ごとの違い（グループを同期できるかなど）は、第 6 章の表のとおりです。この章の手順は Entra ID を中心に書き、ほかの IdP は違う点だけを書きます。

## Entra ID とつなぐ手順

Entra ID の場合、手順は次のとおりです（[Microsoft のチュートリアル](https://learn.microsoft.com/en-us/entra/identity/saas-apps/aws-single-sign-on-provisioning-tutorial)、2026 年 12 月時点）。作業には、Identity Center を管理できる権限と、Entra ID でエンタープライズアプリケーションを設定できる権限の両方が必要です。

1. Entra ID のギャラリーから、AWS IAM Identity Center のエンタープライズアプリケーションを追加する
2. SAML のシングルサインオンを設定する。Entra ID のフェデレーションのメタデータを Identity Center に、Identity Center のメタデータを Entra ID に登録する
3. Identity Center の ID ソースを「外部 ID プロバイダー」に変更する
4. Identity Center の設定で自動プロビジョニングを有効にし、SCIM のエンドポイントとアクセストークンを控える
5. Entra ID のアプリケーションの「プロビジョニング」の画面に、エンドポイントとトークンを入力し、接続をテストする
6. 同期の範囲を「割り当てたユーザーとグループだけ」にし、AWS を使うグループをアプリケーションに割り当てる
7. プロビジョニングを開始し、ログでユーザーとグループが同期されたことを確かめる
8. Entra ID の条件付きアクセスで、このアプリケーションへのログインに MFA を必須にする。条件付きアクセスには Entra ID P1 のライセンスが必要です。ない場合は、無料の「セキュリティの既定値群」を有効にして、すべてのユーザーに MFA を求めます（[セキュリティの既定値群](https://learn.microsoft.com/en-us/entra/fundamentals/security-defaults)、2026 年 12 月時点）

同期について、次の点に注意します。

- 同期はおよそ 40 分ごとに行われる。IdP でグループに人を足しても、すぐには AWS に反映されない
- 入れ子になったグループの中のユーザーは同期されない。同期されるのは、アプリケーションに割り当てたグループの直接のメンバーだけ（[Entra ID のプロビジョニングの仕組み](https://learn.microsoft.com/en-us/entra/identity/app-provisioning/how-provisioning-works)、2026 年 12 月時点）
- SCIM のアクセストークンの有効期限は 1 年。期限の 90 日前から、Identity Center のコンソールと AWS Health で通知が出る。期限が切れると同期が止まる（[自動プロビジョニング](https://docs.aws.amazon.com/singlesignon/latest/userguide/provision-automatically.html)、2026 年 12 月時点）

トークンの更新は忘れやすい作業です。第 22 章の定期作業の一覧に入れておきます。

ほかの IdP の場合、Okta はグループの同期に Group Push を使います。Google Workspace はユーザーは同期できますが、グループは同期できないため、次の節の選択肢を使います。

### Identity Center のディレクトリから切り替える場合

第 10 章で Identity Center のディレクトリにユーザーを作って始めた場合も、後から外部の IdP に切り替えられます。外部の IdP から SCIM で自動同期するようにした後は、Identity Center のコンソールでユーザーを追加したり編集したりできなくなり、ユーザーは IdP の側で作ります（[自動プロビジョニング](https://docs.aws.amazon.com/singlesignon/latest/userguide/provision-automatically.html)、2026 年 12 月時点）。切り替えても、Identity Center にあるユーザー、グループ、メンバーシップ、割り当ては残ります（[ID ソースを変更するときの注意](https://docs.aws.amazon.com/singlesignon/latest/userguide/manage-your-identity-source-considerations.html)、2026 年 12 月時点）。

ただし、切り替えた後の割り当てが効くのは、IdP から届くユーザー名が、Identity Center にあるユーザー名と一致する場合だけです。切り替えの前に、両方のユーザー名の形式（メールアドレスかどうかなど）をそろえておきます。切り替えた時点でログインしているセッションは、自動では切れず、セッションの長さの上限まで続きます。

## IdP のグループを使えない場合

IdP のグループを AWS の権限に使えない状況は、主に 2 つあります。

- IdP は別の部署が管理していて、AWS 用のグループを自由に作れない
- Google Workspace のように、グループを同期できない IdP を使っている

どちらの場合も、次の選択肢があります。

| 選択肢 | やり方 | 向いている場合 |
|---|---|---|
| 管理権限の一部を委任してもらう | Entra ID なら、AWS 用のグループだけを入れた管理単位を作り、その範囲のグループ管理者にしてもらう | IdP の管理者と相談できる |
| Identity Center の側でグループを持つ | IdP からはユーザーだけを同期し、グループとそのメンバーは Identity Center で管理する | Google Workspace の場合、委任が難しい場合 |
| 依頼の手順を決めて、都度作ってもらう | グループの作成とメンバーの変更を、IdP の管理者に依頼する | 変更がめったにない場合 |

Entra ID の管理単位の範囲でグループ管理者を割り当てるには、Entra ID P1 または P2 のライセンスが必要です（[Entra ID のロールの割り当て](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/manage-roles-portal)、2026 年 12 月時点）。

この本では、まず委任を依頼し、難しければ Identity Center の側でグループを持つことを勧めます。Identity Center の側でグループを持つ場合、ユーザーの削除は IdP から同期されるため、退職した人がログインできなくなる点は変わりません。ただし、異動のときのグループの付け替えは、自分で行う必要があります。

IdP の管理者に委任を依頼するときは、次のような説明を添えます。

```text
AWS のアクセス管理のため、Entra ID に「AWS_」で始まるグループを作り、
そのメンバーの管理を情報システム担当に任せていただけないでしょうか。

- 対象は、AWS 用のグループを入れた管理単位の中だけです
- ユーザーの作成・削除は、これまでどおり貴部署で行っていただきます
- 退職者は、Entra ID でアカウントを止めれば AWS にもログインできなくなります
```

## グループの設計と命名

グループの名前から、どのアカウントにどの権限で入れるかが分かるようにします。この本では、次の形式を使います。

```text
AWS_<アカウントのまとまり>_<許可セット>
```

| グループ | 許可セット | 割り当てるアカウント |
|---|---|---|
| AWS_Workloads-Prod_ReadOnly | ReadOnly | Workloads の Prod のすべて |
| AWS_Workloads-SDLC_PowerUser | PowerUser | Workloads の SDLC のすべて |
| AWS_Security_ReadOnly | ReadOnly | すべてのアカウント |
| AWS_Platform_Admin | Admin | Infrastructure と Security のアカウント |
| （グループではなく個人） | OrgAdmin | 管理アカウントだけ |

許可セットの分け方は第 6 章で決めました。管理アカウントの OrgAdmin は、第 6 章のとおりグループではなく個人に割り当て、割り当てる人を最小限にします。一人で管理している場合でも、日常の作業には AWS_Platform_Admin のグループを使い、管理アカウントに入るのは組織の設定を変えるときだけにします。

## 許可セットと割り当てを Terraform で管理する

第 6 章では、1 つのグループを 1 つのアカウントに割り当てる例を書きました。アカウントが増えると、割り当ての数は「グループ × アカウント」で増えていきます。Terraform では、上の表をそのままデータとして書き、そこから割り当てを作ります。

```hcl
locals {
  # グループ名 => 許可セットと、割り当てるアカウントの一覧
  assignments = {
    "AWS_Workloads-Prod_ReadOnly" = {
      permission_set = "ReadOnly"
      accounts       = ["666666666666", "777777777777"]
    }
    "AWS_Workloads-SDLC_PowerUser" = {
      permission_set = "PowerUser"
      accounts       = ["888888888888"]
    }
  }

  # グループとアカウントの組み合わせを 1 件ずつに展開する
  assignment_pairs = merge([
    for group, a in local.assignments : {
      for account in a.accounts :
      "${group}/${account}" => {
        group          = group
        permission_set = a.permission_set
        account        = account
      }
    }
  ]...)
}

data "aws_identitystore_group" "this" {
  for_each          = local.assignments
  identity_store_id = local.identity_store_id

  alternate_identifier {
    unique_attribute {
      attribute_path  = "DisplayName"
      attribute_value = each.key
    }
  }
}

resource "aws_ssoadmin_account_assignment" "this" {
  for_each = local.assignment_pairs

  instance_arn       = local.instance_arn
  permission_set_arn = aws_ssoadmin_permission_set.this[each.value.permission_set].arn
  principal_id       = data.aws_identitystore_group.this[each.value.group].group_id
  principal_type     = "GROUP"
  target_id          = each.value.account
  target_type        = "AWS_ACCOUNT"
}
```

`local.instance_arn` と `local.identity_store_id` の取得、`aws_ssoadmin_permission_set.this` の定義は、第 6 章の例と同じです。この例では、グループは IdP から同期されたものを名前で参照しています。Identity Center の側でグループを持つ場合は、`aws_identitystore_group` のリソースでグループそのものも Terraform で作れます。

割り当てる先のアカウントを ID で並べる代わりに、OU の中のアカウントを Organizations のデータソースで取得することもできます。その場合、アカウントを OU に足すと、次の apply で割り当ても増えます。

## 入社・異動・退職の流れ

IdP とつないだ後は、AWS へのアクセスは IdP のグループで決まります。

| 出来事 | IdP でやること | AWS で起きること |
|---|---|---|
| 入社 | ユーザーを作り、職務に合うグループに入れる | 同期の後、割り当てられたアカウントに入れるようになる |
| 異動 | グループを付け替える | 同期の後、権限が変わる |
| 退職 | ユーザーを止める | 同期の後、Identity Center のユーザーも無効になる。止めた後は新しくログインできない |

退職のときに AWS の側でやることがない状態にするには、IAM ユーザーとアクセスキーを残さないことが前提になります。IAM ユーザーから Identity Center に移る手順は第 14 章で扱います。

同期には時間がかかり、ログイン中のセッションはセッションの長さの上限まで続きます。すぐにアクセスを止める必要がある場合（懲戒解雇など）は、IdP でユーザーを止めたうえで、Identity Center のコンソールでそのユーザーのセッションを取り消します。

誰がどのグループに入っているかは、四半期に 1 回などの間隔で見直します。手順は第 22 章で扱います。

## 緊急用のアクセス（break-glass）

IdP が止まったり、Identity Center に障害が起きたりすると、誰も AWS にログインできなくなります。その間に事故が起きても対応できません。そのときに使う入り口を、緊急用のアクセス（break-glass）と呼びます。

### AWS のドキュメントが示す方法

Identity Center のドキュメントは、Identity Center が使えないときのために、IdP から IAM に直接つなぐ緊急用のアカウントを用意し、障害が起きる前に設定して、定期的に試しておくことを勧めています（[緊急時のコンソールへのアクセス](https://docs.aws.amazon.com/singlesignon/latest/userguide/emergency-access.html)、2026 年 12 月時点）。ただしこの方法は、IdP が動いていることが前提です。

IdP も使えない場合について、Well-Architected フレームワークの以前の版のセキュリティの柱は、緊急用のアクセスだけに使う専用のアカウントを用意し、そこに強いパスワードと MFA を設定した IAM ユーザーを作っておく方法を示しています。あわせて、そのアカウントへのログインと操作を EventBridge で見張ること、定期的に試すこと、使った後は認証情報を替えることを勧めています（[緊急用のアクセスの手順](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/sec_permissions_emergency_process.html)、2026 年 12 月時点。このページは過去の版として残されているものです）。

### 専用のアカウントに IAM ユーザーを置く方式

この本では、IdP と Identity Center のどちらが止まっても使えるように、専用のアカウントに IAM ユーザーを置く方式を取ります。

- Security OU に、緊急用のアクセスだけに使うアカウント（break-glass）を作る（第 9 章）。作り方はほかのアカウントと同じく Account Factory を使う。作成先に Security OU を選べない場合は、登録済みの別の OU に作ってから移し、Control Tower のコンソールでアカウントを更新する（第 14 章）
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

### 使ったら通知する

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

注意が必要なのは、ログインの記録が残るリージョンです。IAM ユーザーのログインは、使ったサインインのエンドポイントによって、us-east-1、us-east-2、eu-north-1、ap-southeast-2、またはリージョンのエンドポイントのリージョンに記録されます。ルートユーザーのログインは、us-east-1、us-east-2、us-west-2 のいずれかに記録されます（[コンソールのサインインのイベント](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-aws-console-sign-in-events.html)、2026 年 12 月時点）。そのため、このルールは記録されうるすべてのリージョンに作ります。第 15 章で使わないリージョンを禁止するときは、このルールが動くように、break-glass のアカウントを例外にします。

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

### 定期的に試す

緊急用のアクセスは、半年に 1 回などの間隔で、実際にログインし、ロールを引き受けられること、通知が届くことを確かめます。試した後は、パスワードを替えます。保管と引き継ぎの方法は第 23 章で扱います。

## メンバーアカウントのルートユーザー

メンバーアカウントのルートユーザーは、IAM のルートアクセスの一元管理で扱います。有効にすると、次の 2 つが使えるようになります（[ルートアクセスの一元管理](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_root-enable-root-access.html)、2026 年 12 月時点）。

| 機能 | できること |
|---|---|
| ルートの認証情報の管理 | メンバーアカウントのルートユーザーのパスワード、アクセスキー、MFA を削除する。削除した後は、メンバーアカウントのルートユーザーでログインできなくなる |
| 特権的な操作 | ルートユーザーでしかできない一部の操作（すべてのプリンシパルを拒否してしまった S3 のバケットポリシーや SQS のポリシーの削除など）を、管理アカウントや委任管理者から行う |

この機能を有効にした後に Organizations で作ったアカウントには、最初からルートユーザーの認証情報がありません。既存のアカウントは、認証情報を削除します。

管理は、IAM の委任管理者（第 10 章で Security Tooling に登録）から行えます。管理アカウントのルートユーザーは、この機能の対象外です。守り方は第 8 章のとおりです。

## チェックリスト

### 接続の前

- [ ] IdP の管理者と、Identity Center の管理者（自分）の作業範囲を決めた
- [ ] IdP のグループを使えるか確かめ、使えない場合の選択肢を決めた
- [ ] グループの命名と、グループ・許可セット・アカウントの対応表を作った
- [ ] Identity Center のディレクトリから切り替える場合、ユーザー名の形式をそろえた

### 接続の後

- [ ] SAML でログインでき、SCIM でユーザーとグループが同期された
- [ ] SCIM のトークンの期限を、定期作業の一覧に入れた
- [ ] 許可セットと割り当てを Terraform で管理し始めた
- [ ] 退職者を IdP で止めると、AWS にもログインできなくなることを確かめた

### 緊急用のアクセスとルートユーザー

- [ ] break-glass のアカウントと、緊急用の IAM ユーザーを作り、MFA を設定した
- [ ] 各アカウントと管理アカウントに、緊急用のロールを置いた
- [ ] ログインの通知が、記録されうるすべてのリージョンで届くことを確かめた
- [ ] 緊急用のアクセスを試す日を決めた
- [ ] ルートアクセスの一元管理を有効にし、メンバーアカウントのルートの認証情報を削除した

次の第 13 章では、組織全体で脅威と設定の問題を検出し、通知と初動の手順を決めます。
