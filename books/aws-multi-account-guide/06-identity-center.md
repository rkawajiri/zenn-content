---
title: "ログインと権限の一元管理（IAM Identity Center）"
---

この章では、組織のすべてのアカウントへのログインと権限を一か所で管理する AWS IAM Identity Center の仕組みを説明します。ID ソース、ユーザーとグループ、許可セット、割り当ての 4 つの構成要素と、インスタンスの種類、委任管理者、許可セットの設計、CLI での使い方を扱います。

アカウントを分けると、ログインの管理が問題になります。アカウントごとに IAM ユーザーを作ると、1 人の利用者がアカウントの数だけパスワードとアクセスキーを持つことになり、退職した人のユーザーを消し忘れる原因にもなります。Identity Center を使うと、利用者は 1 か所からログインし、割り当てられたアカウントと権限を選んで使えます。CLI でも、長期のアクセスキーの代わりに一時的な認証情報を使えます。

## Identity Center の仕組み

Identity Center は、次の 4 つの要素で権限を決めます。

```mermaid
flowchart LR
  ID["ID ソース<br/>（会社の IdP など）"] --> G["ユーザー・グループ"]
  G --> AS["割り当て"]
  PS["許可セット<br/>（権限のひな形）"] --> AS
  AC["AWS アカウント"] --> AS
```

割り当ては「どのグループ（またはユーザー）が、どのアカウントで、どの許可セットを使えるか」の組み合わせです。例えば「インフラ担当のグループが、すべてのアカウントで管理者の許可セットを使える」「開発者のグループが、開発用のアカウントで PowerUser の許可セットを使える」といった形で決めます。

### ID ソース

ID ソースは、ユーザーとグループをどこで管理するかの設定です。次の 3 つから選びます。

- Identity Center のディレクトリ（Identity Center の中でユーザーを作る）
- 外部の IdP（Microsoft Entra ID、Google Workspace、Okta など）
- Active Directory

会社で IdP を使っているなら、外部の IdP をつなぐのが基本です。退職した人のアカウントを IdP で止めれば、AWS にもログインできなくなります。主な IdP の違いは次のとおりです（2026 年 12 月時点）。

SCIM は、IdP のユーザーやグループを、ほかのサービスに自動で同期するための仕組みです。

| ID ソース | ユーザーの自動同期 | グループの自動同期 | 注意点 |
|---|---|---|---|
| Microsoft Entra ID | できる（SCIM） | できる（SCIM） | 入れ子になったグループの中のユーザーは同期されない（[Entra ID の手順](https://docs.aws.amazon.com/singlesignon/latest/userguide/idp-microsoft-entra.html)） |
| Google Workspace | できる（SCIM） | できない | グループは Identity Center の側で作る（[Google Workspace の手順](https://docs.aws.amazon.com/singlesignon/latest/userguide/gs-gwp.html)） |
| Okta | できる（SCIM） | できる | グループは Okta の Group Push で同期する（[Okta の手順](https://docs.aws.amazon.com/singlesignon/latest/userguide/gs-okta.html)） |
| Identity Center のディレクトリ | 不要（直接作る） | 不要（直接作る） | 入社・退職のたびに手で登録・削除する |

IdP がない会社や、IdP の管理権限を持っていない場合は、Identity Center のディレクトリで始めてもかまいません。あとから外部の IdP に切り替えることもできます（切り替えるときの注意点は第 12 章で扱います）。IdP とのつなぎ方、グループの命名、入社・異動・退職の流れは第 12 章で扱います。

### ユーザーとグループ

割り当ては、ユーザーではなくグループに対して行います。人が入れ替わっても、グループのメンバーを変えるだけで済むからです。例外は管理アカウントの許可セットで、これは後述するように個人に割り当てます。

### 許可セット

許可セットは、IAM ポリシーをまとめた権限のひな形です。許可セットをアカウントに割り当てると、Identity Center がそのアカウントに IAM ロールを作り、ポリシーを付けます（[許可セット](https://docs.aws.amazon.com/singlesignon/latest/userguide/permissionsetsconcept.html)、2026 年 12 月時点）。利用者がログインすると、このロールの一時的な認証情報が使われます。

### 割り当て

割り当てを変えると、Identity Center が各アカウントのロールを作ったり消したりします。各アカウントで IAM ロールを手で作る必要はありません。

### MFA

Identity Center のログインには、MFA を必須にします。Identity Center のディレクトリを使う場合は、Identity Center の認証の設定で MFA を必須にします。会社の IdP を使う場合は、ログインの認証は IdP が行うので、MFA も IdP の側で必須にします（第 12 章）。

## 組織インスタンスとアカウントインスタンス

Identity Center には、組織インスタンスとアカウントインスタンスの 2 種類があります（[インスタンスの種類](https://docs.aws.amazon.com/singlesignon/latest/userguide/identity-center-instances.html)、2026 年 12 月時点）。

| | 組織インスタンス | アカウントインスタンス |
|---|---|---|
| 有効にする場所 | 管理アカウント | メンバーアカウント、または組織に入っていないアカウント |
| AWS アカウントへのログイン（許可セット） | 使える | 使えない |
| 委任管理者 | 使える | 使えない |
| 範囲 | 組織全体 | 1 つのアカウントと 1 つのリージョン |

組織のアカウントへのログインに使えるのは、組織インスタンスだけです。この本では組織インスタンスを使います。

アカウントインスタンスは、特定のアプリケーション（Amazon Q Business などの一部の AWS のサービス）のユーザー管理に使うためのものです。開発チームが自分のアカウントで勝手に有効にすると、ユーザーの管理が分散します。使ってよいかどうかは、事前に相談してもらうようにします。

## 委任管理者

組織インスタンスは管理アカウントで有効にしますが、日々の管理はメンバーアカウントに委任できます（[委任管理](https://docs.aws.amazon.com/singlesignon/latest/userguide/delegated-admin.html)、2026 年 12 月時点）。委任すると、許可セットの作成や割り当ての変更を、管理アカウントにログインせずに行えます。委任先のアカウントは第 10 章で決めます。

委任管理者には、できないことがあります。

- 管理アカウントに割り当てた許可セットは変更できない
- Identity Center のインスタンス自体は、管理アカウントに残る

AWS は、ID ソースの変更、SCIM のトークンの管理、セッションの長さの設定といった Identity Center 自体の設定を、許可セットの管理とは別の担当にすることを勧めています。担当者が一人だと、同じ人が両方を持つことになります。それでも、Identity Center 自体の設定は管理アカウントでしか変えないと決めておくと、委任管理者のアカウントが侵害されたときの被害を抑えられます。

## 許可セットの設計

### 職務と権限の強さによる分け方

許可セットは、職務と権限の強さで分けます。最初は次の 5 つで始め、足りなくなったら増やします。

| 許可セット | 主なポリシー | 割り当てる相手 |
|---|---|---|
| Admin | `AdministratorAccess` | 組織の基盤を管理する人（自分）。メンバーアカウントに割り当てる |
| PowerUser | `PowerUserAccess`（IAM の操作を除くほぼすべて） | 開発用のアカウントの開発者 |
| ReadOnly | `ReadOnlyAccess` または `ViewOnlyAccess` | 調査や確認だけをする人 |
| Billing | `Billing`（AWS の職務別の管理ポリシー） | 経理や、費用を確認する人 |
| OrgAdmin | `AdministratorAccess` | 管理アカウント専用。後述 |

`ReadOnlyAccess` は、S3 のファイルの中身など、データそのものも読めます。設定だけを見せたい場合は `ViewOnlyAccess` を使います。

本番のアカウントで開発者に何を許すかは、ワークロードによって違います。最初は本番では ReadOnly だけを渡し、デプロイは CI/CD のパイプラインから行う形を勧めます。

許可セットを増やすときは、なぜ増やしたかを記録しておきます。理由の分からない許可セットが増えると、棚卸しができなくなります。

### ポリシーの種類の使い分け

許可セットには、次のポリシーを付けられます（[カスタム許可セット](https://docs.aws.amazon.com/singlesignon/latest/userguide/permissionsetcustom.html)、2026 年 12 月時点）。

| ポリシー | 特徴 | 使う場面 |
|---|---|---|
| AWS 管理ポリシー | AWS が用意し、更新する | 最初の 5 つの許可セットのような、一般的な権限 |
| カスタマー管理ポリシー | 割り当てる各アカウントに、同じ名前のポリシーを先に作っておく必要がある | アカウントごとに対象のリソースを変えたい場合 |
| インラインポリシー | 許可セットの中に直接書く。割り当てると各アカウントに作られる | AWS 管理ポリシーに少しだけ追加・制限したい場合 |

担当者が一人なら、AWS 管理ポリシーとインラインポリシーで始めるのが簡単です。カスタマー管理ポリシーは、各アカウントに同じ名前のポリシーを配る仕組み（第 11 章の StackSets など）が必要になります。

### 管理アカウント用の許可セット

管理アカウントには、ほかのアカウントとは別の許可セット（上の表の OrgAdmin）を作って割り当てます。管理アカウントに割り当てた許可セットは委任管理者から変更できないので、委任管理者のアカウントが侵害されても、管理アカウントへの権限を広げられることがありません。

この許可セットは、グループではなく個人に割り当てます（AWS の推奨）。グループに割り当てると、グループのメンバーを変えるだけで管理アカウントに入れる人が増えてしまうからです。割り当てる人は、最小限にします。

### セッションの長さ

許可セットには、ログインしたあとのセッションの長さを設定できます。既定は 1 時間で、最大 12 時間です（[セッションの長さ](https://docs.aws.amazon.com/singlesignon/latest/userguide/howtosessionduration.html)、2026 年 12 月時点）。Admin や OrgAdmin のような強い権限は短く、ReadOnly は長めにする、というように権限の強さに合わせて決めます。

これとは別に、Identity Center のアクセスポータル自体のセッションの長さ（既定 8 時間、15 分〜90 日）も設定できます。

## CLI での利用

Identity Center を使うと、CLI でも長期のアクセスキーが不要になります。`aws configure sso` を実行して質問に答えると、`~/.aws/config` に次のような設定が作られます（[AWS CLI の設定](https://docs.aws.amazon.com/cli/latest/userguide/sso-configure-profile-token.html)、2026 年 12 月時点）。

```ini
[profile attendance-dev]
sso_session = mycompany
sso_account_id = 888888888888
sso_role_name = PowerUser

[sso-session mycompany]
sso_region = ap-northeast-1
sso_start_url = https://d-xxxxxxxxxx.awsapps.com/start
sso_registration_scopes = sso:account:access
```

使うときは、ブラウザでログインしてからコマンドを実行します。

```bash
aws sso login --sso-session mycompany
aws s3 ls --profile attendance-dev
```

`sso-session` の部分は全員で共通にできるので、アクセスポータルの URL とリージョンを社内の手順書に書いておき、開発者には `aws configure sso` を実行してもらうのが簡単です。アクセスキーをすでに使っている人を移す手順は第 15 章で扱います。

## Terraform での管理

許可セットと割り当ては、Terraform の `aws_ssoadmin_*` のリソースで管理できます。次の例は、ReadOnly の許可セットを作り、あるグループに 1 つのアカウントで割り当てるものです。

```hcl
data "aws_ssoadmin_instances" "this" {}

locals {
  instance_arn      = tolist(data.aws_ssoadmin_instances.this.arns)[0]
  identity_store_id = tolist(data.aws_ssoadmin_instances.this.identity_store_ids)[0]
}

resource "aws_ssoadmin_permission_set" "read_only" {
  name             = "ReadOnly"
  instance_arn     = local.instance_arn
  session_duration = "PT8H"
}

resource "aws_ssoadmin_managed_policy_attachment" "read_only" {
  instance_arn       = local.instance_arn
  permission_set_arn = aws_ssoadmin_permission_set.read_only.arn
  managed_policy_arn = "arn:aws:iam::aws:policy/ReadOnlyAccess"
}

data "aws_identitystore_group" "readers" {
  identity_store_id = local.identity_store_id

  alternate_identifier {
    unique_attribute {
      attribute_path  = "DisplayName"
      attribute_value = "aws-readonly"
    }
  }
}

resource "aws_ssoadmin_account_assignment" "readers_prod" {
  instance_arn       = local.instance_arn
  permission_set_arn = aws_ssoadmin_permission_set.read_only.arn
  principal_id       = data.aws_identitystore_group.readers.group_id
  principal_type     = "GROUP"
  target_id          = "666666666666"
  target_type        = "AWS_ACCOUNT"
}
```

Terraform を動かす環境は第 11 章で作ります。それまではコンソールで設定し、あとから取り込んでもかまいません。

## チェックリスト

- [ ] Identity Center を組織インスタンスで有効にしている
- [ ] ID ソースを決めている（会社の IdP か、Identity Center のディレクトリか）
- [ ] ログインに MFA を必須にしている（IdP を使う場合は IdP の側で）
- [ ] 割り当てはグループに対して行っている（管理アカウントの許可セットを除く）
- [ ] 管理アカウント用の許可セットを別に作り、個人に割り当てている
- [ ] 許可セットのセッションの長さを、権限の強さに合わせて決めている
- [ ] CLI の利用者に、`aws configure sso` の手順を案内している

次の第 7 章では、組織の初期構成とルールの適用を自動化する Control Tower を説明します。
