---
title: "ランディングゾーンの構築"
---

:::message
この章はアウトライン（執筆前の構成案）です。
:::

**読者ができるようになること**

- 管理アカウントを準備し、Control Tower（LZ 4.0）でランディングゾーンを作れる。
- LZ 4.0 で選択式になったサービス統合のうち、どれを有効にするかを決められる。
- 委任管理者をどのアカウントに置くかを決め、設定できる。

（冒頭の段落）第 8 章で決めた事項を前提に、組織の土台を作る

## 作業の全体の流れ

- 図：管理アカウントの準備 → Organization の作成 → ランディングゾーンの作成 → 委任管理者の設定 → 確認

## 管理アカウントの準備

- 新しく作るか、既存のアカウントを管理アカウントにするか（既存アカウントを使う場合の注意。要確認）
- ルートの MFA、代替連絡先、請求の設定、IAM ユーザーを作らない

## Organization の作成と「すべての機能」の有効化

## ランディングゾーンの設定

### ホームリージョンと管理対象のリージョン

### サービス統合の選び方（Config、CloudTrail、セキュリティロール、Identity Center、Backup）

- 表：統合ごとに、有効にした場合に Control Tower が作るもの、無効にした場合に自分で用意するもの、費用への影響
- 統合の間の依存関係（セキュリティロールは Config が前提、Identity Center と Backup の統合はセキュリティロールが前提）
- 本書の推奨：Config、CloudTrail、セキュリティロールは有効にする。Backup は必要になってから

### Log Archive と Security Tooling（Audit）のアカウント

- LZ 4.0 では Security OU は必須ではないが、統合用のアカウントは 1 つの親 OU にまとめる必要がある。本書では Security OU を作ってそこに置く（第 9 章）

### OU の作成（第 9 章の OU ツリーのうち、最初に作る OU）

## 委任管理者の配置

- 表：サービス（Security Hub、GuardDuty、Config、Access Analyzer、Identity Center、ルートアクセス管理、Backup など）と委任先のアカウント
- Identity Center の委任管理者を置くアカウント（shared-services）

## 組織全体の CloudTrail とログの保管

- 保管先、保管期間、削除できないようにする設定（S3 Object Lock。コンプライアンスモードはルートユーザーでも削除できない）
- ログの使い方は第 13 章

## 既存の Organization がある場合

- 既存 OU とアカウントの登録、Controls-Only モード（第 7 章）

## 作った後の確認

- Control Tower のダッシュボード、ドリフトがないこと、ログが届いていること

## Control Tower を使わない場合（コラム）

- Organizations と Terraform で同じ構成を作るときに、自分で用意するものの一覧

## チェックリスト

:::details 判断ポイントと結論

- 管理アカウントは新しく作るのが基本（既存アカウントを管理アカウントにすると、そこにあるワークロードが SCP の対象外になる）。
- Config の統合は有効にする。外すと Account Factory、検出コントロール、OU の登録が使えなくなる。費用は記録の範囲で調整する（第 21 章）。
- 委任できるサービスは管理アカウントから外し、Security Tooling か shared-services に置く。

:::

:::details 図・コード・チェックリスト

- 図：作業の流れ、ランディングゾーン作成後のアカウントと OU
- 表：サービス統合の選択、委任管理者の配置
- コード：ランディングゾーンの作成はコンソールで行う（Terraform で作るかは第 11 章の境界に従う。要確認：`aws_controltower_landing_zone` の扱い）
- チェックリスト：作成前の確認、作成後の確認

:::

:::details 参照する一次情報

- Control Tower ユーザーガイド：ランディングゾーンの作成、LZ 4.0 のリリースノート、既存 Organization への導入
- Organizations ユーザーガイド：委任管理者に対応するサービス
- AWS SRA：Security Tooling アカウント、Log Archive アカウント

:::

:::details 他の章との関係

- 前提：第 7 章（Control Tower）、第 8 章（導入前の決定）、第 9 章（OU ツリー）
- 第 11 章（IaC の土台）は、この章で作った環境の上に Terraform の実行環境を作る
- 第 13 章（検出と対応）は、この章で作ったログと委任管理者を使う

:::

:::details 確認済みの事実（確認日 2026-12-18）

- S3 Object Lock のコンプライアンスモードとガバナンスモード https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html
- Config の統合を外した場合に使えなくなる機能 https://docs.aws.amazon.com/controltower/latest/userguide/config-integration-feature-comparison.html

:::

:::details 要再確認

- 既存アカウントを管理アカウントにする場合の制約
- 統合ごとの費用への影響
- Terraform の `aws_controltower_landing_zone` の扱い（Registry のページを取得できなかった）

:::
