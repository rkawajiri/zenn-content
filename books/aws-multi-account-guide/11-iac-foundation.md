---
title: "設定をコードで管理する準備（IaC）"
---

:::message
この章はアウトライン（執筆前の構成案）です。
:::

**読者ができるようになること**

- 組織の設定（OU、SCP、許可セットなど）を管理する IaC のツールを選べる。
- Terraform の state と実行ロールを置くアカウントを作り、管理アカウントの権限を安全に使える。
- コンソールで作ったものを、後から Terraform に取り込める。
- Control Tower が管理するものと Terraform で管理するものの境界を決められる。

**書き方の方針**

- Terraform を書いたことがない読者も想定する。この章で最低限の使い方（plan と apply、state、モジュール）に触れる。
- 「最初から全部コードで」ではなく、「コンソールで作ったものを段階的に取り込む」道を示す。

（冒頭の段落）一人で管理するからこそ、設定を記録して再現できるようにする

## IaC のツールの選び方

- 表：Terraform、CloudFormation（StackSets）、CDK、OpenTofu の比較（組織の設定を扱えるか、IdP や GitHub も同じツールで扱えるか、学習コスト、state の管理）
- 本書の方針：Terraform をメインにし、StackSets を補助に使う
- 開発チームが CDK を使っている場合の分担（アプリは CDK、組織の土台は Terraform）

## Terraform の最低限の使い方

- plan と apply、state、プロバイダ、モジュール
- バージョンの固定（本書で使うバージョンを明記）

## state と実行ロールを置くアカウント

- iac-platform アカウント（Infrastructure の Prod）に state の S3 バケット
- 管理アカウントのロールを引き受けて組織の設定を変更する構成
- 図：実行する人／CI → iac-platform → 管理アカウントのロール

## 新しいアカウントに最初から入れておくもの（StackSets）

- Terraform の実行ロール、GitHub Actions の OIDC ロールなどのベースライン
- サービスマネージドの StackSets で、OU に追加されたアカウントへ自動で配る（アカウントの追加・削除・OU 間の移動で動く）
- これで state の「鶏と卵」問題を避ける

## Control Tower との境界

- Control Tower が作ったものは触らない
- OU 間のアカウントの移動は Control Tower 経由
- 表：リソースごとに、Control Tower と Terraform のどちらで管理するか

## コンソールで作ったものを Terraform に取り込む

- `import` ブロックによる取り込み、取り込む順番（OU → SCP → 許可セット）
- 取り込みの前後で差分がないことの確認

## 変更の流れ

- GitHub の PR で plan の結果を確認し、マージ後に apply する
- GitHub Actions から OIDC で AWS に入る（長期の鍵を置かない）
- ドリフトの検知（定期的な plan）

## CI/CD のアカウントを分けるか

- 最初は分けない。分けたくなったら Deployments OU（第 9 章）

## Control Tower を使わない場合（コラム）

## チェックリスト

:::details 判断ポイントと結論

- 組織の設定は Terraform で管理し、新しいアカウントのベースラインだけ StackSets で配る。
- 最初はコンソールで作ってもよい。落ち着いたら Terraform に取り込み、以降の変更は PR 経由にする。
- Control Tower が作ったものは Terraform で変更しない。

:::

:::details 図・コード・チェックリスト

- 図：Terraform の実行の流れ（人／CI → iac-platform → 管理アカウント）
- 表：IaC ツールの比較、Control Tower と Terraform の管理の分担
- コード：state のバックエンド設定、管理アカウントのロールを引き受けるプロバイダ設定、`import` ブロックの例、StackSets のテンプレートの例、GitHub Actions のワークフローの例（全体は `examples/aws-multi-account-guide/`）
- チェックリスト：Terraform の実行環境、変更の流れ

:::

:::details 参照する一次情報

- Terraform のドキュメント：import ブロック、S3 バックエンド
- AWS プロバイダのドキュメント：Organizations、SSO Admin、Control Tower のリソース
- CloudFormation ユーザーガイド：StackSets のサービスマネージドのアクセス許可と自動デプロイ
- Control Tower ユーザーガイド：リソースの作成と変更のガイダンス
- AWS 規範ガイダンス：Terraform で Control Tower のコントロールを管理する
- GitHub のドキュメント：OIDC による AWS への接続

:::

:::details 他の章との関係

- 前提：第 10 章（ランディングゾーン）
- この章の実行環境を使う章：第 12 章（許可セットと割り当て）、第 15 章（SCP）、第 17 章（アカウントの払い出し）、第 24 章（AI エージェント）

:::

:::details 確認済みの事実（確認日 2026-12-18）

- Terraform 1.17.3（最新の安定版）、hashicorp/aws プロバイダ 6.75.0（2026-12-03）。本書はこの組み合わせに固定する https://releases.hashicorp.com/terraform/ https://github.com/hashicorp/terraform-provider-aws/releases
- Terraform は BSL 1.1（1.6.0 以降）。OpenTofu は 1.13.0 で Linux Foundation の配下 https://github.com/hashicorp/terraform/blob/main/LICENSE https://opentofu.org/
- S3 バックエンドは `use_lockfile` で S3 だけでロックできる。DynamoDB でのロックは非推奨 https://developer.hashicorp.com/terraform/language/backend/s3
- StackSets の自動デプロイの仕様 https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/stacksets-orgs-manage-auto-deployment.html

:::

:::details 要再確認

- Control Tower が管理する OU で StackSets の自動デプロイを使うときの注意

:::
