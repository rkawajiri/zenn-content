---
title: "操作を禁止するルール（予防のコントロール）"
---

この章では、組織全体で禁止する操作を決め、SCP、RCP、宣言型ポリシー、権限境界で実装します。何をどこで禁止するか、ポリシーの例、変更を本番に影響を出さずに広げる手順、例外の運用を扱います。

第 13 章の検出で、「起きてはいけないこと」が見えてきたはずです。ログを止める操作、使っていないリージョンでのリソースの作成、本番での IAM ユーザーの作成などです。この章では、それらを起きないようにします。ポリシーの仕組みと評価の順番は第 5 章で説明したので、この章は「何を、どこで、どの順に禁止するか」に絞ります。

予防のルールは、強くしすぎると正当な作業まで止めます。この本では、検出で実態を見てから禁止すること、自分で書くポリシーは少数に絞ることを勧めます。

## 禁止する操作の決め方

禁止する候補は、次の 2 つから選びます。

- 第 13 章の検出で、実際に見つかった問題
- 起きると取り返しがつかないこと（ログの停止、組織からの離脱、バックアップの削除など）

決めた候補は、Control Tower のコントロールで足りるかどうかを先に確かめます。Control Tower のコントロールは AWS が保守するため、サービスが増えたときの例外の更新なども任せられます。自分で SCP を書くのは、Control Tower のコントロールにないものだけにします。

| 禁止したいこと | 実装 |
|---|---|
| 使わないリージョンでの操作 | Control Tower のリージョン拒否のコントロール |
| Control Tower が作ったログや設定の変更 | Control Tower の必須のコントロール（最初から有効） |
| 組織からの離脱、アカウントの閉鎖 | Root の SCP（コンソールで作った組織には自動で付く。第 10 章） |
| 検出のサービスの停止 | 自分で書く SCP |
| 本番での IAM ユーザーとアクセスキーの作成 | 自分で書く SCP |
| バックアップの削除 | 自分で書く SCP |
| 組織の外からのデータへのアクセス | RCP |
| EC2 やスナップショットの公開などの設定 | 宣言型ポリシー |

## OU ごとの禁止事項

第 9 章の初期案を具体的にすると、次のようになります。

| 付ける場所 | 禁止すること | 実装 |
|---|---|---|
| Root | 組織からの離脱、アカウントの閉鎖、検出のサービスの停止 | SCP |
| Infrastructure、Workloads、Sandbox | 使わないリージョンでの操作 | Control Tower の OU 単位のリージョン拒否 |
| Security | 使わないリージョンでの操作（break-glass の通知に使うリージョンは許可する） | Control Tower の OU 単位のリージョン拒否 |
| Workloads | IAM ユーザーとアクセスキーの作成、バックアップの削除 | SCP |
| Workloads の CustomerFacing | 顧客のデータを置いてよいリージョン以外での操作 | Control Tower のリージョン拒否（OU 単位） |
| Workloads | 組織の外からのデータへのアクセス | RCP |
| Root | EC2 のスナップショットと AMI の公開 | 宣言型ポリシー |
| Sandbox | 高額なサービスの利用、社内のネットワークにつなぐ操作 | SCP |
| Suspended | すべての操作 | SCP |

IAM ユーザーの禁止を Root ではなく Workloads に付けるのは、Security OU の break-glass のアカウント（第 12 章）で IAM ユーザーを使うためです。付ける場所を選べば、例外を条件で書く必要がなくなります。

## リージョンの制限

使わないリージョンの禁止は、Control Tower のリージョン拒否のコントロールを使います。リージョン拒否には 2 種類あります（[リージョン拒否のコントロール](https://docs.aws.amazon.com/controltower/latest/userguide/region-deny.html)、2026 年 12 月時点）。

| 種類 | 範囲 | 設定する場所 |
|---|---|---|
| ランディングゾーン全体のリージョン拒否 | 登録したすべての OU | ランディングゾーンの設定 |
| OU 単位のリージョン拒否（`CT.MULTISERVICE.PV.1`） | 指定した OU | コントロールの画面 |

どちらでも、ホームリージョンは拒否できません。IAM や Organizations のような、リージョンに関係しないグローバルなサービスは対象外になります。この本では、OU 単位のリージョン拒否を使い、OU ごとに許可するリージョンを決めます。ランディングゾーン全体のリージョン拒否はすべての OU に同じ設定がかかるため、次の break-glass の例外を作れないからです。CustomerFacing のように範囲を狭めたい OU は、許可するリージョンをさらに絞ります。

リージョンを制限するときは、次の例外を確かめます。

- 生成 AI のクロスリージョン推論を使う場合、推論が実際に動くリージョンも許可する必要がある（第 20 章）
- CloudFront を使う OU では、証明書を作る us-east-1 も許可する（第 8 章）
- break-glass のアカウントでは、コンソールのログインが記録されるリージョン（us-east-1、us-east-2、us-west-2、eu-north-1、ap-southeast-2 など）に、通知のルールを置く必要がある（第 12 章）。break-glass のアカウントがある Security OU では、これらのリージョンも許可する

Control Tower を使わない場合は、自分で SCP を書きます。対象外にするグローバルなサービスの一覧は、AWS のサンプル（[SCP の例](https://github.com/aws-samples/service-control-policy-examples)、2026 年 12 月時点）を元にしますが、サンプル自身も最新とは限らないとしています。新しいサービスを使い始めるたびに、拒否されないかを確かめます。

## SCP の例

SCP は、第 5 章で説明したとおり、禁止したい操作を `Deny` で書く方式にします。検出のサービスとバックアップの例では、Control Tower が使うロールと、設定を変える自社のロールを条件で除外しています。除外しないと、Control Tower や Terraform の操作まで拒否されます。

### 組織からの離脱の禁止

コンソールで 2026 年 7 月 10 日以降に作った組織では、同じ内容の SCP が自動で付いています（第 10 章）。付いていない組織だけ、次の SCP を Root に付けます。

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyLeaveOrganization",
      "Effect": "Deny",
      "Action": [
        "organizations:LeaveOrganization",
        "account:CloseAccount"
      ],
      "Resource": "*"
    }
  ]
}
```

### 検出のサービスの停止の禁止

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyDisablingDetection",
      "Effect": "Deny",
      "Action": [
        "guardduty:DeleteDetector",
        "guardduty:DisassociateFromAdministratorAccount",
        "guardduty:UpdateDetector",
        "securityhub:DisableSecurityHub",
        "securityhub:DisassociateFromAdministratorAccount",
        "access-analyzer:DeleteAnalyzer"
      ],
      "Resource": "*",
      "Condition": {
        "ArnNotLike": {
          "aws:PrincipalArn": [
            "arn:aws:iam::*:role/AWSControlTowerExecution",
            "arn:aws:iam::*:role/terraform-execution"
          ]
        }
      }
    }
  ]
}
```

`terraform-execution` は、第 11 章で各アカウントに配った Terraform の実行ロールです。第 13 章の Terraform は、このロールで検出のサービスの設定を変えます。`guardduty:UpdateDetector` は検出を止める操作にも使われますが、保護プランの設定の変更にも使われます。設定を変えるときは、例外のロールから行います。

### IAM ユーザーとアクセスキーの作成の禁止

Workloads に付けます。

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyIamUsers",
      "Effect": "Deny",
      "Action": [
        "iam:CreateUser",
        "iam:CreateAccessKey",
        "iam:CreateLoginProfile"
      ],
      "Resource": "*",
      "Condition": {
        "ArnNotLike": {
          "aws:PrincipalArn": "arn:aws:iam::*:role/AWSControlTowerExecution"
        }
      }
    }
  ]
}
```

外部の SaaS がどうしてもアクセスキーを必要とする場合は、例外の運用（後述）で扱います。

### バックアップの削除の禁止

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyBackupDeletion",
      "Effect": "Deny",
      "Action": [
        "backup:DeleteBackupVault",
        "backup:DeleteRecoveryPoint",
        "backup:UpdateRecoveryPointLifecycle",
        "backup:PutBackupVaultAccessPolicy"
      ],
      "Resource": "*",
      "Condition": {
        "ArnNotLike": {
          "aws:PrincipalArn": [
            "arn:aws:iam::*:role/AWSControlTowerExecution",
            "arn:aws:iam::*:role/backup-admin"
          ]
        }
      }
    }
  ]
}
```

### Terraform で付ける

```hcl
resource "aws_organizations_policy" "deny_iam_users" {
  name    = "deny-iam-users"
  type    = "SERVICE_CONTROL_POLICY"
  content = file("${path.module}/policies/deny-iam-users.json")
}

resource "aws_organizations_policy_attachment" "deny_iam_users_workloads" {
  policy_id = aws_organizations_policy.deny_iam_users.id
  target_id = "ou-xxxx-workloads"
}
```

Control Tower に登録した OU に付ける場合も、Control Tower が付けた SCP には触らず、自分の SCP を別に作って付けます（第 11 章）。1 つの OU に付けられる SCP の数には上限があり（Control Tower のドキュメントでは 10 個まで）、Control Tower のコントロールも SCP の枠を使います。SCP は目的ごとに細かく分けすぎず、関係するものは 1 つのポリシーにまとめます。

## 組織の外からのアクセスを防ぐ（RCP）

SCP は、組織の中の人やロールが何をできるかを制限します。組織の外の人が、組織のリソース（S3 のバケットなど）にアクセスすることは、SCP では防げません。これを防ぐのが RCP です（第 5 章）。

RCP は、S3、STS、KMS、SQS、Secrets Manager など、約 90 のサービスに対応しています。対応しているサービスは増え続けているため、[RCP の説明](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_rcps.html)で確かめます。RCP は、サービスリンクロールの呼び出しと、管理アカウントのリソースには効きません。

AWS は、組織のデータを守る考え方をデータペリメーターと呼び、3 つの条件で説明しています。

| 条件 | 意味 |
|---|---|
| 信頼できる ID | 自社の組織の人とロール、または AWS のサービスだけがアクセスできる |
| 信頼できるリソース | 自社の組織のリソースにだけアクセスできる |
| 想定したネットワーク | 社内のネットワークや VPC など、想定した場所からだけアクセスできる |

この本では、まず「信頼できる ID」だけを RCP で実装します。次の例は、組織の外の人が S3 のバケットや KMS のキーなどにアクセスすることを拒否します。AWS のサービスからのアクセスは除外します。

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EnforceOrgIdentities",
      "Effect": "Deny",
      "Principal": "*",
      "Action": [
        "s3:*",
        "kms:*",
        "sqs:*",
        "secretsmanager:*"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotEqualsIfExists": {
          "aws:PrincipalOrgID": "o-xxxxxxxxxx"
        },
        "BoolIfExists": {
          "aws:PrincipalIsAWSService": "false"
        }
      }
    }
  ]
}
```

この RCP を付けると、組織の外の取引先や SaaS が、バケットを直接読むような連携が止まります。付ける前に、IAM Access Analyzer の「組織の外からアクセスできるリソース」の一覧（第 13 章）で、外部と共有しているリソースを洗い出します。外部との連携の例外は第 18 章で扱います。

## 宣言型ポリシー

宣言型ポリシーは、サービスの設定を組織全体で固定する仕組みです（第 5 章）。2026 年 12 月時点で、EC2 について次の設定を固定できます（[宣言型ポリシーの構文](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_declarative_syntax.html)）。

| 設定 | 固定する内容の例 |
|---|---|
| VPC のパブリックアクセスのブロック | インターネットとの通信をアカウント単位で止める |
| シリアルコンソールへのアクセス | 無効にする |
| AMI のパブリックアクセスのブロック | AMI を公開できないようにする |
| スナップショットのパブリックアクセスのブロック | EBS のスナップショットを公開できないようにする |
| 許可するイメージ | 使ってよい AMI の提供元を限定する |
| インスタンスのメタデータの既定値 | IMDSv2 を必須にする |

この本では、まず AMI とスナップショットの公開のブロックを Root に付けます。どちらも、公開してしまう事故が実際に多く、正当な理由で公開することはほとんどないためです。VPC のパブリックアクセスのブロックは、インターネットに公開するサービスがある OU には付けられないので、Sandbox や社内向けの OU から検討します。

S3 の公開は、第 2 章のアカウント単位のパブリックアクセスのブロックで防ぎます。新しいアカウントにも、第 11 章の StackSets の共通の設定でこのブロックを入れておきます。さらに、Workloads の SCP で `s3:PutAccountPublicAccessBlock` を禁止すると、アカウントの中からブロックを外せなくなります。このとき、StackSets がブロックを入れるときに使うロール（`stacksets-exec-` で始まる名前）を条件で除外しておかないと、新しいアカウントにブロックを入れられません。

## 権限境界

開発チームに、自分たちのアプリケーションのロールを作る権限を渡すと、強い権限のロールを作って使うこともできてしまいます。これを防ぐのが権限境界です（第 5 章）。

権限境界は、ロールを作るときに「このポリシーを権限境界として付けること」を条件にして使います。開発チームのロールには、「権限境界を付けずにロールを作る操作」と「権限境界そのものを変える操作」を禁止します。組織全体で一律に付けるものではないため、開発チームに IAM の作業を任せるアカウントでだけ使います。

## 変更を安全に広げる

SCP や RCP は、付けた瞬間に組織のアカウントに効きます。間違えると、本番のシステムが止まります。変更は、次の順に広げます。

```mermaid
flowchart LR
  A["Policy Staging"] --> B["Sandbox"]
  B --> C["各 OU の SDLC"]
  C --> D["各 OU の Prod"]
```

各段階で、次のことを確かめます。

1. 付けたポリシーで拒否された操作を、CloudTrail で検索する。SCP や RCP で拒否された操作は、エラーコードとエラーメッセージに残る（第 13 章の Athena を使う）
2. 拒否されたのが意図した操作だけであることを確かめる
3. 数日おいて問題がなければ、次の段階に広げる

ポリシーの変更は、必ず PR で行い、理由を残します（第 11 章）。Policy Staging には、試験用のアカウントを 1 つ置き、本番に近い操作をしてみます。

## 例外の運用

標準のルールに合わないアカウントは、必ず出てきます。例外は、次のように運用します。

- 例外は申請で受け付け、理由、範囲、期限を記録する
- 期限を過ぎた例外は、更新するか外す
- 範囲の広い例外は、アカウントを Exceptions OU に移し、その OU の SCP を変える。範囲の狭い例外は、SCP の条件で特定のロールを除外する
- 例外にしたアカウントは、検出を強める。例えば、IAM ユーザーの作成を許した場合は、作成を EventBridge で通知する

例外の申請のひな形の例です。

```text
アカウント：
例外にするルール：
理由（なぜ標準のルールでは困るか）：
範囲（どの操作を、どのロールに許すか）：
期限：
代わりの対策（検出や通知）：
承認者：
```

## チェックリスト

- [ ] 第 13 章の検出の結果から、禁止する操作を決めた
- [ ] Control Tower のコントロールで足りるものは、それを使った
- [ ] リージョンの制限で、生成 AI と break-glass の例外を確かめた
- [ ] SCP を Policy Staging で試し、拒否された操作を CloudTrail で確かめた
- [ ] SCP を Sandbox、SDLC、Prod の順に広げた
- [ ] RCP を付ける前に、外部と共有しているリソースを洗い出した
- [ ] AMI とスナップショットの公開を、宣言型ポリシーでブロックした
- [ ] 例外の申請と期限の管理の方法を決めた

次の第 16 章では、アカウントをまたぐネットワークの基盤を決めます。
