---
title: "OU（組織単位）の分け方"
---

この章では、組織の OU（組織単位）をどう分けるかを決めます。AWS が推奨するアカウントと OU の構成をもとに、この本で使う OU ツリーを示し、社内向けのシステムと外向けのサービスをどう分けるか、新しいアカウントをどの OU に置くかの判断フローを説明します。

第 4 章で説明したとおり、OU に付けたポリシーは、その下のすべてのアカウントに効きます。OU の分け方が、どのアカウントにどのルールをかけられるかを決めることになります。一方で、アカウントを OU の間で移すと、かかるルールが変わり、Control Tower では登録のし直しも必要になります。最初に方針を決めておくと、後の作業が楽になります。

## OU を分ける基準

OU は、適用するルールの違いで分けます。AWS も、OU は会社の報告系統（組織図）を写すのではなく、機能や共通の統制で分けるように書いています（[OU のベストプラクティス](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_ous_best_practices.html)、2026 年 12 月時点）。

- 部署で分けない。部署の再編のたびに、アカウントを移すことになります。
- 作った人（ベンダー）で分けない。ベンダーが変わっても、システムは残ります。
- 子 OU は、ルールが違うときだけ作る。ルールが同じなら、同じ OU に入れます。

## AWS のセキュリティの参考構成

AWS は、セキュリティの観点からのアカウント構成の参考として、AWS Security Reference Architecture（SRA）を公開しています。SRA では、次のアカウントと OU を置きます（[SRA のアーキテクチャ](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/architecture.html)、2026 年 12 月時点）。

| OU | アカウント | 役割 |
|---|---|---|
| （Root） | 管理アカウント | 組織とアカウントの管理、請求、Control Tower |
| Security | Security Tooling | GuardDuty や Security Hub などの委任管理者。検出結果を集めて見る |
| Security | Log Archive | 組織全体のログを保管する |
| Infrastructure | Network | 共通のネットワーク |
| Infrastructure | Shared Services | 共通のサービス（ディレクトリなど） |
| Workloads | Application | 業務のシステム |

Control Tower は、Security Tooling に当たるアカウントを「Audit（監査用のアカウント）」と呼びます。第 7 章の監査用のアカウントと、この表の Security Tooling は同じものです。この本では、Control Tower の画面の手順を書くとき以外は Security Tooling と呼びます。

一人で管理する規模では、最初からすべてを作る必要はありません。最初に作るのは、管理アカウント、Log Archive、Security Tooling、break-glass のアカウント（第 12 章）、共通の基盤用のアカウント（Terraform の実行環境など）の 5 つ程度で十分です。共通のネットワークが必要になったら Network のアカウントを足します（第 16 章）。

## AWS の推奨 OU

AWS は、推奨する OU を次のように示しています（[推奨 OU とアカウント](https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment/recommended-ous-and-accounts.html)、2026 年 12 月時点）。

| OU | 役割 |
|---|---|
| Security | ログの保管、セキュリティの監視、break-glass のアカウント |
| Infrastructure | ネットワークや IT サービスなど、共通の基盤 |
| Workloads | 業務のシステム。社外向けのアプリケーションも含む |
| Sandbox | 個人の実験用。社内のネットワークからは切り離す |
| Policy Staging | ポリシーの変更を、広く適用する前に試す |
| Exceptions | 標準と違うセキュリティの設定が必要なアカウント |
| Transitional | 買収したアカウントや移行中のアカウントを、一時的に置く |
| Suspended | 閉鎖して削除を待つアカウント。すべての操作を拒否する SCP を付ける |
| Deployments | CI/CD のパイプラインのアカウント |
| Individual Business Users | 開発者ではない業務の利用者のアカウント |
| Business Continuity | 事業継続のためのバックアップなど |

AWS 自身も、要件によってはすべてを作る必要はないとしています。この本では、Organizations のユーザーガイドにならい、Security、Infrastructure、Workloads の下を、本番（Prod）と本番以外（SDLC）に分けます。SDLC は開発・テスト・ステージングなど、ソフトウェアを作る過程の環境をまとめた呼び方です。

## この本の OU ツリー

この本では、次の OU ツリーを使います。

```
Root（管理アカウント）
├─ Security
│   ├─ log-archive
│   ├─ security-tooling
│   └─ break-glass    … 緊急用のアクセス（第 12 章）
├─ Infrastructure
│   ├─ Prod     … 共通の基盤（Terraform の実行環境、ネットワークなど）
│   └─ SDLC     … 共通の基盤を試す環境
├─ Workloads
│   ├─ Internal          … 社内向けのシステム
│   │   ├─ Prod
│   │   └─ SDLC
│   └─ CustomerFacing    … 顧客に提供するサービス
│       ├─ Prod
│       │   └─ Tenants   … 顧客ごとの専用アカウント（必要な場合だけ）
│       └─ SDLC
├─ Sandbox
├─ Policy Staging
├─ Suspended
├─ Transitional（移行を始めたら）
└─ Exceptions（必要になったら）
```

### 最初に作る OU と後から足す OU

最初に作るのは、Security、Infrastructure（Prod と SDLC）、Workloads（Internal と、その下の Prod と SDLC）、Sandbox、Policy Staging、Suspended です。

ほかの OU は、必要になった時点で足します。

| OU | 足す時期 |
|---|---|
| Transitional | 既存のアカウントを組織に入れ始めるとき（第 14 章） |
| CustomerFacing | 顧客に提供するサービスを、このアカウント群で動かすとき |
| Tenants | 顧客ごとに専用のアカウントを作ると決めたとき（第 19 章） |
| Exceptions | 標準のルールに合わないアカウントが出てきたとき |
| Deployments | CI/CD のパイプラインを、専用のアカウントに分けたくなったとき |

顧客向けのサービスがない会社でも、Workloads の下には最初から Internal を作っておきます。後から CustomerFacing を足すときに、既存のアカウントを移さずに済むからです。

## Workloads の下の分け方

### 本番と本番以外

本番と本番以外は、OU を分けます。本番の OU には、入れる人の限定など、本番以外より厳しいルールをかけます。本番以外のアカウントは、本番のアカウントに依存させません。開発環境から本番のデータベースを参照するような構成は作らないということです。

本番以外を、さらに開発とテストの OU に分ける選択肢もあります。ルールに違いがなければ、最初は SDLC の 1 つで十分です。

### 社内向けと外向けの分け方

社内向けのシステムと、顧客に提供するサービス（SaaS など）では、求められるルールが違います。

| 観点 | 社内向けのシステム | 顧客に提供するサービス |
|---|---|---|
| 扱うデータ | 社員のデータ、社内の業務データ | 顧客のデータ |
| 可用性の要求 | 業務時間に動けばよいことが多い | 常に動いている必要がある |
| 変更の管理 | 比較的ゆるい | 厳しい。本番には人が直接入らない |
| 利用者の認証 | 社員の IdP | 顧客向けの認証 |
| 使うリージョン | 会社の拠点に近いリージョン | 顧客との契約で決まることがある |

この違いは、ほとんどが「外向けのほうが厳しい」という方向の違いです。そこでこの本では、Workloads の下を先に Internal と CustomerFacing に分け、その下に Prod と SDLC を置きます。外向けだけにかけるルール（リージョンをさらに絞る、データの扱いを制限するなど）を、CustomerFacing の 1 か所に付ければ済みます。顧客向けのサービスを開発するチームの範囲も、ツリーの 1 つの枝にまとまります。

逆に、先に Prod と SDLC で分け、その下を Internal と CustomerFacing にする方法もあります。本番に共通のルールを 1 か所に付けられる利点がありますが、外向けだけのルールを 2 か所に付けることになります。

| 観点 | この本の方法（Internal／CustomerFacing が先） | 逆の方法（Prod／SDLC が先） |
|---|---|---|
| 本番に共通のルール | 2 つの Prod OU に同じ SCP を付ける | Prod OU に 1 回付ければよい |
| 外向けだけのルール | CustomerFacing に 1 回付ければよい | 2 か所に付ける |
| 外向けのサービスを作るチームの範囲 | 1 つの枝にまとまる | Prod と SDLC に分かれる |

本番に共通のルールを 2 か所に付ける手間は、Terraform で管理していれば小さく済みます（第 11 章）。

### 顧客ごとにアカウントを分ける場合

SaaS には、顧客ごとに専用のリソースを用意する方式（サイロ）と、複数の顧客でリソースを共有する方式（プール）、その組み合わせ（ブリッジ）があります（[SaaS Lens](https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/silo-pool-and-bridge-models.html)、2026 年 12 月時点）。顧客ごとに専用の AWS アカウントを用意するのは、サイロの中でも最も分離の強い形です。

顧客ごとのアカウントを作る場合は、CustomerFacing の Prod の下に Tenants の OU を作って置きます。ここが、この本の OU ツリーで最も深い 4 階層目になります。顧客ごとに分けるかどうかの判断は、第 19 章で扱います。

### それ以外で子 OU を分けるとき

社内向けのシステムの中でも、ほかと大きくルールが違うものがあれば、子 OU を作ります。例えば、個人情報を集めて分析するデータ基盤を、アクセスできる人を絞るために別の OU にする、といった場合です。

## OU の深さ

OU は、Root の下に 5 階層まで作れます（[Organizations のクォータ](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_reference_limits.html)、2026 年 12 月時点）。この本のツリーは、最も深いところ（Workloads → CustomerFacing → Prod → Tenants）で 4 階層です。

深くするほど、あるアカウントにどの SCP が効いているかを追うのが難しくなります。4 階層を超える必要が出てきたら、OU の分け方を見直すほうがよいでしょう。

## OU を選ぶ判断フロー

新しいアカウントを作るときは、次の順に質問して、置く OU を決めます。アカウントの払い出しの申請（第 17 章）でも、この図を使います。

```mermaid
flowchart TB
  Q1{"組織の土台のためのアカウントか<br/>（ログ、セキュリティ、ネットワーク、IaC）"}
  Q1 -- はい --> A1["Security または Infrastructure"]
  Q1 -- いいえ --> Q2{"検証用で、使い終わったら捨てるか"}
  Q2 -- はい --> A2["Sandbox"]
  Q2 -- いいえ --> Q3{"移行の途中か"}
  Q3 -- はい --> A3["Transitional"]
  Q3 -- いいえ --> Q4{"使っていない、または閉じる予定か"}
  Q4 -- はい --> A4["Suspended"]
  Q4 -- いいえ --> Q5{"顧客に提供するサービスか"}
  Q5 -- はい --> Q6{"本番か"}
  Q5 -- いいえ --> Q7{"本番か"}
  Q6 -- はい --> Q8{"顧客ごとの専用アカウントか"}
  Q6 -- いいえ --> A6["CustomerFacing / SDLC"]
  Q8 -- はい --> A8["CustomerFacing / Prod / Tenants"]
  Q8 -- いいえ --> A9["CustomerFacing / Prod"]
  Q7 -- はい --> A10["Internal / Prod"]
  Q7 -- いいえ --> A11["Internal / SDLC"]
```

最後に、標準のルールに合わない事情（あるサービスを使う必要があるが、SCP で禁止しているなど）があるかを確かめます。ある場合は、期限を決めて Exceptions に置きます。Exceptions は Root の直下にあるので、Workloads にかけたルール（RCP やリージョンの禁止など）も外れます。外れてはいけないルールは、Exceptions にも付けます。

## 判断に迷うアカウントの置き場所

| アカウント | 置き場所 | 理由 |
|---|---|---|
| 分析基盤、研究用の環境 | 毎日使い、実際のデータを置くなら Workloads の本番 | Sandbox は捨てる前提の環境で、実データを置く場所ではない |
| ベンダーが作ったシステム | ほかのシステムと同じく、機能で置く。標準のルールとぶつかるものだけ Exceptions | ベンダー専用の OU は作らない |
| リセラー経由のアカウント | 組織に入れるまではツリーの外。入れるときは Transitional | 第 14 章 |
| CI/CD のアカウント | 最初は作らない。分けたくなったら Deployments を作る | 一人の規模では、デプロイは各アカウントの中で足りることが多い |
| Terraform の state と実行ロールのアカウント | Infrastructure の Prod | 組織の土台の一部 |

## OU ごとの SCP の付け方

OU ごとにかけるルールの初期案は、次のとおりです。具体的な SCP は第 15 章で扱います。

| 付ける場所 | 主な内容 |
|---|---|
| Root | 組織から抜ける操作、ログや脅威の検出を止める操作の禁止 |
| Workloads | IAM ユーザーとアクセスキーの作成の禁止、バックアップの削除の禁止 |
| Infrastructure、Workloads、Sandbox、Security | 使わないリージョンの禁止（Control Tower の OU 単位のコントロール） |
| CustomerFacing | 顧客のデータを置いてよいリージョンへの限定 |
| Sandbox | 高額なサービスや、社内のネットワークにつなぐ操作の禁止 |
| Transitional | Root の SCP だけ。移行の妨げになるルールはかけない |
| Suspended | すべての操作の禁止 |
| Policy Staging | 試したい SCP を付ける |

## Terraform での OU の管理と Control Tower

OU は、第 4 章で紹介した `aws_organizations_organizational_unit` を入れ子にして作れます。

```hcl
data "aws_organizations_organization" "this" {}

locals {
  root_id = data.aws_organizations_organization.this.roots[0].id
}

resource "aws_organizations_organizational_unit" "workloads" {
  name      = "Workloads"
  parent_id = local.root_id
}

resource "aws_organizations_organizational_unit" "internal" {
  name      = "Internal"
  parent_id = aws_organizations_organizational_unit.workloads.id
}

resource "aws_organizations_organizational_unit" "internal_prod" {
  name      = "Prod"
  parent_id = aws_organizations_organizational_unit.internal.id
}

resource "aws_organizations_organizational_unit" "internal_sdlc" {
  name      = "SDLC"
  parent_id = aws_organizations_organizational_unit.internal.id
}
```

Control Tower を使う場合は、作った OU を Control Tower に登録します。入れ子の OU の登録には、次の制約があります（[入れ子の OU](https://docs.aws.amazon.com/controltower/latest/userguide/nested-ous.html)、2026 年 12 月時点）。

- 親の OU を先に登録する。子の OU は 1 つずつ登録する
- Security OU（統合用のアカウントを置く OU）の下には、OU を登録できない

OU の作成を Terraform で行うか、Control Tower の画面で行うかは、第 11 章の境界の決め方に従います。

## チェックリスト

- [ ] OU を、部署やベンダーではなく、ルールの違いで分けている
- [ ] Workloads の下を Internal（と必要なら CustomerFacing）に分け、その下を Prod と SDLC に分けている
- [ ] 最初に作る OU と、後から足す OU を区別している
- [ ] Suspended に、すべての操作を拒否する SCP を付ける予定にしている
- [ ] 新しいアカウントを置く OU を、判断フローで決められる

次の第 10 章では、ここで決めた OU ツリーをもとに、ランディングゾーンを作ります。
