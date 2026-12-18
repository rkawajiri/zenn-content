---
title: "OU 設計"
---

:::message
この章はアウトライン（執筆前の構成案）です。
:::

**読者ができるようになること**

- 自社の OU ツリーを、AWS の推奨 OU をもとに必要な分だけ描ける。
- 社内向けのシステムと外向けのサービス（SaaS）を、どの階層で分けるかを判断できる。
- 新しいアカウントをどの OU に置くかを、この章の判断フローで決められる。
- OU を一度に全部作らず、段階的に増やす計画を立てられる。

（冒頭の段落）アカウントを集めた後、どうまとめるかで後のルール適用のしやすさが決まる

## OU を分ける基準

- 機能と、適用するルール（SCP など）の違いで分ける
- 組織図（部署）や作った人（ベンダー）では分けない。Organizations ユーザーガイドが明記しているアンチパターン
- 子 OU を作るのは「ルールが違うとき」。ルールが同じなら OU を分けない

## AWS の推奨アカウント構成（SRA）

- AWS Security Reference Architecture（SRA）が示すアカウントの役割：管理、Security（Log Archive／Security Tooling）、Infrastructure、Workloads
- 一人情シスの規模に合わせた縮小版（最初に作るアカウントは管理、Log Archive、Security Tooling、共通基盤の 4 つ程度）
- 最初から完成形を作らない。OU と同じく必要になった時点で足す

## AWS の推奨 OU

- 表：推奨 OU の一覧と役割（Security、Infrastructure、Workloads、Sandbox、Policy Staging、Exceptions、Transitional、Suspended、Deployments、Individual Business Users、Business Continuity）
- 2 つの資料の違い（ホワイトペーパーの 5 分類と、ユーザーガイドの「基盤＋追加」の 2 分類。Workloads の下の構造、Suspended の定義、Business Continuity の有無）。本書はユーザーガイドの構造（各 OU の下に Prod／SDLC）に寄せる

## 最初に作る OU と後から足す OU

- 最初：Security、Infrastructure、Workloads、Sandbox、Policy Staging、Suspended
- 移行を始めるとき：Transitional
- 必要になったら：Exceptions、Deployments、Business Continuity、Individual Business Users

## Workloads の下の分け方

### 本番と非本番（Prod／SDLC）

- 非本番は本番に依存させない
- 非本番をさらに Dev と Test に分ける選択肢（ホワイトペーパー）

### 社内向けと外向け（SaaS）の分け方

- 違い：顧客データ、可用性の要求、変更管理の厳しさ、デプロイの経路、認証（社員の IdP か顧客向けの認証か）、扱うリージョン
- 表：2 つの案の比較（下の「OU ツリー案」）
- 本書の推奨とその理由

### 顧客ごとにアカウントを分ける場合（テナント分離）

- 顧客ごとの専用アカウント（silo）と共有（pool）の違いだけ触れ、詳しくは第 19 章
- 置き場所の例：外向けの Prod の下に顧客用の子 OU

### それ以外で子 OU を分けるとき

- ルールが大きく違うワークロード群（共有データ基盤など）。ホワイトペーパーの例

## OU の深さ

- 上限は Root の下に 5 階層。本書の案は最も深いところで 4 階層（Root を除く）
- 深くするほど、どの SCP が効いているかを追うのが難しくなる

## OU を選ぶ判断フロー

- 新しいアカウントを置く OU を、質問の順に決める図（1 枚。払い出しの申請でも使う）
  1. 組織の土台（ログ、セキュリティ、ネットワーク、IaC）のためのアカウントか → Security／Infrastructure
  2. 検証用で、使い終わったら捨てるか → Sandbox
  3. 移行の途中か → Transitional
  4. 使っていない・閉じる予定か → Suspended
  5. 外部の顧客に提供するサービスか → CustomerFacing、違えば Internal
  6. 本番か → Prod、違えば SDLC
  7. 顧客ごとの専用アカウントか → Tenants
  8. 標準のルールに合わない事情があるか → Exceptions（期限付き）

## 判断に迷うアカウントの置き場所

- 分析基盤・研究用の環境：毎日使い実データを置くなら Workloads の本番。Sandbox ではない
- ベンダーが作ったシステム：専用 OU は作らず、機能で置く。標準のルールとぶつかるものだけ Exceptions
- リセラー経由のアカウント：ツリーの外。移すときは Transitional
- CI/CD のアカウント：最初は作らない。分けたくなったら Deployments
- Terraform の state と実行ロールのアカウント：Infrastructure の本番

## OU ごとの SCP の付け方（初期案）

- 表：付与先と内容（Root、Workloads の Prod／SDLC、外向けの Prod、Sandbox、Transitional、Suspended）
- 具体的なポリシーは第 15 章

## Terraform での OU の管理と Control Tower

- OU の作成と登録は Control Tower 経由か Terraform か（第 11 章の境界に従う）
- 入れ子の OU を Control Tower に登録するときの制約：Root の下に 5 階層まで、親 OU を先に登録する、Security OU の下には登録できない

## チェックリスト

## OU ツリー（案 A に決定）

案 A（推奨）：Workloads の下を先に「社内向け／外向け」で分ける

```
Root（管理アカウント）
├─ Security
│   ├─ log-archive
│   └─ security-tooling
├─ Infrastructure
│   ├─ Prod     … network, shared-services, iac-platform
│   └─ SDLC     … network-test
├─ Workloads
│   ├─ Internal          … 社内向けのシステム
│   │   ├─ Prod
│   │   └─ SDLC
│   └─ CustomerFacing    … 外向けのサービス（SaaS）
│       ├─ Prod
│       │   └─ Tenants   … 顧客ごとの専用アカウント（必要な場合だけ）
│       └─ SDLC
├─ Sandbox
├─ Policy Staging
├─ Exceptions（必要になったら）
├─ Transitional（移行を始めたら）
└─ Suspended
```

案 B：Workloads の下を先に「Prod／SDLC」で分け、その下を社内向け／外向けにする

```
Workloads
├─ Prod
│   ├─ Internal
│   └─ CustomerFacing
└─ SDLC
    ├─ Internal
    └─ CustomerFacing
```

比較の観点：

| 観点 | 案 A | 案 B |
|---|---|---|
| 本番に共通のルール（IAM ユーザー禁止など） | 2 つの Prod OU に同じ SCP を付ける（Terraform なら手間は小さい） | Prod OU に 1 回付ければよい |
| 外向けだけのルール（リージョン、データの扱い） | CustomerFacing に 1 回付ければよい | 2 か所に付ける |
| SaaS 開発チームの範囲の分かりやすさ | 1 つの部分木にまとまる | Prod と SDLC に分かれる |
| AWS の資料との近さ | ホワイトペーパーの「ルールが違う群ごとに子 OU」に近い | ユーザーガイドの「Workloads の下に Prod／SDLC」に近い |
| 外向けサービスがない会社 | Internal だけ作ればよい（後から CustomerFacing を足せる） | 後から足すと Prod と SDLC の両方に子 OU が必要 |

**決定（2026-12-18）：案 A。** 外向けサービスは社内向けよりルールが厳しくなる方向で違いが大きく、その違いを 1 か所で管理できるため。外向けサービスがない会社は、最初は Internal も作らずに Workloads の直下に Prod／SDLC を置き、外向けサービスを始めるときに分ける道も示す（要検討：最初から Internal を作るほうが後で移動が要らない）。


:::details 判断ポイントと結論

- OU はルールの違いで分ける。組織図・作った人では分けない。
- 社内向けと外向けで Workloads を分ける（案 A）。
- 最初は最小限の OU から始め、移行や例外が出てきた時点で足す。
- 顧客ごとのアカウント分離は、必要になった場合だけ。判断は第 19 章。

:::

:::details 図・コード・チェックリスト

- 図：OU ツリー（案 A）。最初に作る OU と後から足す OU を色分け
- 表：推奨 OU の一覧、案 A と案 B の比較、OU ごとの SCP の付け方、判断に迷うアカウントの置き場所
- コード：Terraform で OU ツリーを作る例（`aws_organizations_organizational_unit` の入れ子）
- チェックリスト：OU を作る前の確認項目
- 図：OU を選ぶ判断フロー（1 枚）

:::

:::details 参照する一次情報（確認日 2026-12-18）

- Organizations ユーザーガイド：OU のベストプラクティス
  https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_ous_best_practices.html
  - 基盤の OU は Security と Infrastructure、各 OU の下に SDLC／Prod を置く構造。Workloads には外部向けのアプリケーションを含むアカウントを置くとしている
  - OU は報告系統を写すのではなく、機能や共通の統制で分けると明記
  - SDLC は本番に依存しない。SDLC の中で開発とプリプロダクションを分けてもよい
  - Suspended は「閉鎖済みで削除待ち」、全拒否の SCP を付ける
- ホワイトペーパー「Organizing Your AWS Environment Using Multiple Accounts」（公開 2025-04-30）
  https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment/recommended-ous-and-accounts.html
  https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment/application-ous.html
  https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment/advanced-ous.html
  - 推奨 OU を 5 分類（Foundational、Application、Experimental、Procedural、Advanced）。すべてを作る必要はない
  - 非本番を 1 つにまとめるか、Dev と Test に分けるかの選択肢
  - 異なる SCP や運用ポリシーが必要なワークロード群ごとに子 OU を作る
  - 事業部門が自律しておりポリシーが大きく違う場合は、事業部門ごとの子 OU もありうる（本書では採らない理由を書く）
- AWS SRA：アカウント構成（要確認：最新版）
- Organizations のクォータ：OU は Root の下に 5 階層まで
  https://docs.aws.amazon.com/organizations/latest/userguide/orgs_reference_limits.html
- SaaS Lens：silo／pool／bridge の定義
  https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/silo-pool-and-bridge-models.html

:::

:::details 他の章との関係

- 前提：第 3 章（分ける理由）、第 4 章（OU の仕組み）
- この章の OU を使う章：第 10 章（ランディングゾーンの構築）、第 15 章（SCP の付与先）、第 17 章（払い出し先）、第 14 章（Transitional）、第 19 章（外向け SaaS）、第 22 章（Suspended）
- 重複しやすい：第 19 章（テナント分離）。この章は置き場所だけ

:::

:::details 確認済みの事実（確認日 2026-12-18）

- OU は Root の下に 5 階層まで（Root は数えない） https://docs.aws.amazon.com/organizations/latest/userguide/orgs_reference_limits.html
- Control Tower の入れ子の OU の制約 https://docs.aws.amazon.com/controltower/latest/userguide/nested-ous.html
- LZ 4.0 では Security OU の作成を強制しない。統合用のアカウントは 1 つの親 OU にまとめる https://docs.aws.amazon.com/controltower/latest/userguide/key-changes-lz-v4.html

:::

:::details 要再確認・要検討

- SRA の最新のアカウント構成
- 社内向けと外向けを分ける例が AWS の公式資料にあるか（今回読んだ範囲では見つからなかった）
- 顧客ごとのアカウント分離（silo）について AWS の推奨（SaaS Tenant Isolation Strategies の本文を読めていない）
- 外向けの OU 名（CustomerFacing／External／Product など）。命名規則を決める

:::
