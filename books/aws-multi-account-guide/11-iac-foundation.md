---
title: "設定をコードで管理する準備（IaC）"
---

この章では、組織の設定（OU、SCP、許可セットと割り当てなど）をコードで管理するための準備をします。設定をコードで管理することを IaC（Infrastructure as Code）と呼びます。IaC のツールの選び方、Terraform の最低限の使い方、state と実行ロールを置く場所、新しいアカウントに最初から入れておくもの、Control Tower との境界、コンソールで作ったものの取り込み、変更の流れを扱います。

一人で組織を管理していると、「この SCP はいつ、なぜ付けたのか」を自分でも思い出せなくなります。コンソールでの変更は記録が残りにくく、担当者が替わったときに再現もできません。設定をコードにしておけば、変更の理由はプルリクエスト（PR）に残り、同じ構成を作り直すこともできます。ただし、最初からすべてをコードで作る必要はありません。この本では、まずコンソールで作り、落ち着いてからコードに取り込む順番を勧めます。

Terraform を書いたことがない読者も想定しています。この章のコードは、組織の設定に必要な部分だけを抜き出したものです。

## IaC のツールの選び方

| ツール | 組織の設定（OU、SCP、Identity Center） | IdP や GitHub も同じツールで扱えるか | state の管理 | 向いている使い方 |
|---|---|---|---|---|
| Terraform | 扱える | 扱える（各サービスのプロバイダがある） | 自分で置き場所を用意する | 組織の設定の全体 |
| OpenTofu | Terraform とほぼ同じ | 扱える | 自分で置き場所を用意する | Terraform のライセンスを避けたい場合 |
| CloudFormation（StackSets） | 一部は扱える | 扱えない | AWS が管理する | 新しいアカウントへの共通設定の配布 |
| CDK | CloudFormation と同じ | 扱えない | AWS が管理する（CloudFormation） | アプリケーションの構成 |

この本では、組織の設定は Terraform で管理し、新しいアカウントに最初から入れておく設定だけを StackSets で配ります。Terraform を選ぶ理由は、IdP のグループ（第 12 章）や GitHub の設定も同じツールで扱えることと、組織の設定に関する資料が多いことです。

Terraform は 1.6.0 以降、BSL 1.1 というライセンスになっています。社内で使う分には問題になりにくいライセンスですが、気になる場合は、Linux Foundation の配下にある OpenTofu を使えます。この本のコードは、OpenTofu でもほぼそのまま動く範囲で書きます。

開発チームがアプリケーションを CDK で作っている場合は、無理にそろえる必要はありません。アプリケーションは CDK、組織の土台は Terraform と、範囲で分けます。

## Terraform の最低限の使い方

Terraform は、作りたいリソースをコードで書き、今の状態との差分を計算して、その差分だけを適用するツールです。最低限、次の 4 つを知っていれば、この本のコードは読めます。

| 用語 | 中身 |
|---|---|
| プロバイダ | AWS や GitHub など、操作する対象ごとのプラグイン |
| plan | コードと今の状態の差分を表示する。何も変更しない |
| apply | plan の差分を実際に適用する |
| state | Terraform が管理しているリソースの記録。これをもとに差分を計算する |

この本のコードは、2026 年 12 月時点の最新の安定版である Terraform 1.17.3 と、AWS プロバイダ 6.75.0 で書いています。バージョンはコードの中で固定します。

```hcl
terraform {
  required_version = "1.17.3"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "6.75.0"
    }
  }
}
```

## state と実行ロールを置くアカウント

state には、管理しているリソースの ID や設定がすべて入ります。管理アカウントに置くと、管理アカウントに入る人と回数が増えるため、この本では第 10 章で作った shared-services のアカウントに置きます。

組織の設定を変更する操作（OU や SCP の作成など）は、管理アカウントか、委任管理者のアカウントでしかできません。そこで、管理アカウントに Terraform 専用のロールを作り、shared-services から、そのロールを引き受けて操作します。

```mermaid
flowchart LR
  P["自分（Identity Center）"] --> S["shared-services の実行ロール"]
  G["GitHub Actions（OIDC）"] --> S
  S --> B["state の S3 バケット（shared-services）"]
  S --> M["管理アカウントの Terraform 用ロール"]
  S --> D["委任管理者のアカウントのロール"]
```

state のバケットは、S3 のバックエンドで指定します。state のロックは、S3 だけでできるようになりました（`use_lockfile`）。以前のように DynamoDB のテーブルを用意する必要はなく、DynamoDB を使ったロックは非推奨になっています（[S3 バックエンド](https://developer.hashicorp.com/terraform/language/backend/s3)、2026 年 12 月時点）。

```hcl
terraform {
  backend "s3" {
    bucket       = "example-tfstate-222222222222"
    key          = "organization/terraform.tfstate"
    region       = "ap-northeast-1"
    encrypt      = true
    use_lockfile = true
  }
}

# 組織の設定は、管理アカウントの Terraform 用ロールを引き受けて行う
provider "aws" {
  region = "ap-northeast-1"

  assume_role {
    role_arn = "arn:aws:iam::111111111111:role/terraform-organization"
  }
}
```

state のバケットには、バージョニングを有効にし、パブリックアクセスをブロックします。state には機密に近い情報が入るため、バケットに入れる人を、Terraform を実行する人とロールに絞ります。

管理アカウントの Terraform 用ロールと、state のバケットそのものは、Terraform を動かす前に必要です。この 2 つだけは、最初にコンソールか CloudFormation で作ります。後から Terraform に取り込むこともできます。

## 新しいアカウントに最初から入れておくもの（StackSets）

新しいアカウントには、Terraform の実行ロールのように、最初から入っていてほしいものがあります。これを Terraform で入れようとすると、「Terraform で操作するためのロールを、Terraform で作る」という順番の問題が起きます。

この本では、こうした共通の設定を CloudFormation の StackSets で配ります。サービスマネージドのアクセス許可で StackSets を作り、自動デプロイを有効にすると、対象の OU にアカウントが追加されたときに自動で配られます（[自動デプロイ](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/stacksets-orgs-manage-auto-deployment.html)、2026 年 12 月時点）。

| アカウントの動き | 自動デプロイの動作 |
|---|---|
| 対象の OU に追加された | スタックを作る |
| 対象の OU から外れた | スタックを削除するか残すかを、StackSets の設定で選ぶ |
| 対象の OU の間で移動した | 元の StackSets のスタックを削除し、移動先の StackSets のスタックを作る |

自動デプロイの設定は StackSets ごとに 1 つで、OU やアカウントごとには変えられません。また、AWS は自動デプロイを使うときに、マネージド実行（同時に動く操作の調整）を有効にすることを勧めています。

この本で配るのは、次のようなものです。

- Terraform の実行ロール（shared-services から引き受けられるもの。この本では `terraform-execution` という名前にする）
- break-glass のアカウントから引き受けられるロール（第 13 章）
- S3 のアカウント単位のパブリックアクセスのブロック（第 2 章、第 16 章）

サービスマネージドの StackSets は、管理アカウントには配られません。管理アカウントの Terraform 用ロールは、前の節のとおり別に作ります。

StackSets 自体も Terraform で書けます。StackSets の委任管理者（第 10 章で shared-services に登録）から操作する場合は、`call_as = "DELEGATED_ADMIN"` を指定します。このコードは、管理アカウントのロールを引き受ける前の節の provider ではなく、shared-services の認証情報のままで動く provider で実行します。下の例では、その provider に `shared_services` という別名（alias）を付けています。

```hcl
# shared-services の認証情報のままで動く provider
provider "aws" {
  alias  = "shared_services"
  region = "ap-northeast-1"
}

resource "aws_cloudformation_stack_set" "baseline" {
  provider         = aws.shared_services
  name             = "account-baseline"
  permission_model = "SERVICE_MANAGED"
  call_as          = "DELEGATED_ADMIN"
  capabilities     = ["CAPABILITY_NAMED_IAM"]
  template_body    = file("${path.module}/templates/account-baseline.yaml")

  auto_deployment {
    enabled                          = true
    retain_stacks_on_account_removal = false
  }

  managed_execution {
    active = true
  }
}

resource "aws_cloudformation_stack_set_instance" "baseline" {
  provider                  = aws.shared_services
  stack_set_name            = aws_cloudformation_stack_set.baseline.name
  call_as                   = "DELEGATED_ADMIN"
  stack_set_instance_region = "ap-northeast-1"

  deployment_targets {
    organizational_unit_ids = [
      "ou-xxxx-workloads",
      "ou-xxxx-infrastructure",
    ]
  }
}
```

IAM のロールのようにリージョンに関係しないものは、1 つのリージョンにだけ配ります。複数のリージョンに配ると、同じ名前のロールを作ろうとして失敗します。

## Control Tower との境界

Control Tower が作ったものを Terraform で変更すると、ドリフトの原因になります。Control Tower のドキュメントには、次のような注意があります（[Organizations を使うときの注意](https://docs.aws.amazon.com/controltower/latest/userguide/orgs-guidance.html)、2026 年 12 月時点）。

- 登録した OU に Control Tower が付けた SCP を、変更したり外したりしない。自分の SCP は別に作って付ける
- Organizations でアカウントを作ったり、招待したり、移動したりしても、そのアカウントは Control Tower に登録されない
- `FullAWSAccess` の SCP は付けたままにし、ほかの SCP とまとめない

この本では、次のように分担します。

| もの | 管理する方法 |
|---|---|
| ランディングゾーン、Control Tower のコントロール | Control Tower（コントロールは Terraform の `aws_controltower_control` でもよい。第 7 章） |
| Control Tower が付けた SCP、作ったロールやスタック | 触らない |
| OU の作成 | Terraform かコンソールのどちらかに決める（第 9 章）。登録は Control Tower のコンソールで行う |
| アカウントの作成と OU 間の移動 | 作成は Account Factory（第 18 章）。OU を移した後は Control Tower のコンソールでアカウントを更新する（第 15 章） |
| 自分で作る SCP、RCP、その他の組織のポリシー | Terraform |
| 許可セットと割り当て | Terraform（第 12 章） |
| 新しいアカウントに入れる共通の設定 | StackSets（Terraform で定義する） |

## コンソールで作ったものを Terraform に取り込む

コンソールで作った OU や SCP、許可セットは、`import` ブロックで Terraform の管理下に入れられます（[import](https://developer.hashicorp.com/terraform/language/import)、2026 年 12 月時点）。

```hcl
import {
  to = aws_organizations_organizational_unit.workloads
  id = "ou-xxxx-workloads"
}

resource "aws_organizations_organizational_unit" "workloads" {
  name      = "Workloads"
  parent_id = "r-xxxx"
}
```

対応するコードを手で書くのが手間なら、`terraform plan -generate-config-out=generated.tf` で、取り込む対象の設定をコードとして書き出せます。この機能は実験的な扱いになっているため、書き出されたコードは読んで整えてから使います。

取り込みは、依存の少ないものから順に行います。

1. OU
2. SCP などの組織のポリシーと、その付け先
3. 許可セットと、そのポリシー
4. 割り当て

取り込んだ後に `terraform plan` を実行し、差分が出ないことを確かめます。差分が出る場合は、コードを実際の設定に合わせてから次に進みます。取り込みの段階では、実際の設定を変えないようにします。

## 変更の流れ

取り込みが終わったら、以降の変更はコードと PR を通して行います。

1. ブランチでコードを変更し、PR を作る
2. GitHub Actions が `terraform plan` を実行し、結果を PR に表示する
3. plan の結果を読んで、意図した差分だけになっていることを確かめる
4. マージした後に `terraform apply` を実行する

一人で管理していると、PR を見る人が自分しかいないこともあります。それでも、plan の結果を読んでからマージするだけで、思わぬ削除や変更に気付けます。

GitHub Actions から AWS に入るときは、長期のアクセスキーを使わず、OIDC（外部のサービスの ID を AWS が信頼するための標準の仕組み）で一時的な認証情報を受け取ります。IAM に GitHub の OIDC プロバイダ（`https://token.actions.githubusercontent.com`）を登録し、ロールの信頼ポリシーで、受け付けるリポジトリとブランチを絞ります（[GitHub の OIDC の設定](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services)、2026 年 12 月時点）。

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::222222222222:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
          "token.actions.githubusercontent.com:sub": "repo:example-org@123456/aws-organization@456789:ref:refs/heads/main"
        }
      }
    }
  ]
}
```

`sub` の条件は必ず付けます。付けないと、GitHub 上のほかのリポジトリからもロールを引き受けられてしまいます。上の例は、2026 年 7 月 15 日以降に作られたリポジトリ（または設定で切り替えたリポジトリ）の形式で、`sub` の値にオーナーとリポジトリの ID が入ります。それより前に作られたリポジトリでは、ID を含まない形式（`repo:example-org/aws-organization:ref:refs/heads/main`）のままのことがあります。実際の値は、[GitHub の OIDC のリファレンス](https://docs.github.com/en/actions/reference/security/oidc)（2026 年 12 月時点）で自分のリポジトリの形式を確かめてから書きます。

plan 用と apply 用でロールを分け、plan 用のロールは読み取りだけにすると、PR のブランチから変更が適用される事故を防げます。apply 用のロールは、`main` ブランチからだけ引き受けられるようにします。

コンソールでの変更が紛れ込んでいないかは、定期的に `terraform plan` を実行して確かめます。週に 1 回、GitHub Actions で plan を実行し、差分があれば通知します。

## CI/CD 専用のアカウントを作る時期

最初は、Terraform の実行環境を shared-services に置いたままでかまいません。アプリケーションのデプロイのパイプラインが増えてきて、組織の設定と権限を分けたくなったら、第 9 章の Deployments OU を作り、パイプライン専用のアカウントを置きます。

## Control Tower を使わない場合（コラム）

Control Tower を使わない場合は、第 10 章のコラムで挙げたもの（組織の証跡、Config の記録、各アカウントへのロール）も Terraform と StackSets で作ります。境界の表の「Control Tower」の行がなくなり、すべてを Terraform で管理できる代わりに、コントロールに当たるものを自分で書いて維持する必要があります。

## チェックリスト

### Terraform の実行環境

- [ ] state のバケットを shared-services に作り、バージョニングとパブリックアクセスのブロックを有効にした
- [ ] 管理アカウントに Terraform 用のロールを作った
- [ ] Terraform と AWS プロバイダのバージョンを固定した
- [ ] 新しいアカウントに配る共通の設定を、StackSets で自動デプロイにした

### 変更の流れ

- [ ] コンソールで作った OU、SCP、許可セット、割り当てを取り込み、plan で差分がないことを確かめた
- [ ] GitHub Actions から OIDC で AWS に入れるようにし、`sub` の条件でリポジトリとブランチを絞った
- [ ] plan 用と apply 用のロールを分けた
- [ ] 定期的な plan で、コンソールでの変更に気付けるようにした

次の第 12 章では、会社の ID 管理（IdP）と Identity Center をつなぎます。
