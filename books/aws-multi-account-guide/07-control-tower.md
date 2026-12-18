---
title: "組織の初期構成とルールの自動適用（Control Tower）"
---

:::message
この章はアウトライン（執筆前の構成案）です。
:::

**読者ができるようになること**

- Control Tower が何をしてくれるかを説明できる。
- 自社で Control Tower を使うかどうか、使うならどのモードで使うかを判断できる。
- ドリフトを避けるために「Control Tower が作ったものは触らない」理由を説明できる。

（冒頭の段落）Organizations だけで全部を作る場合の作業量

## Control Tower の機能

- ランディングゾーン、コントロール、Account Factory、ダッシュボード

## Control Tower を使うかどうかの判断基準（章の最初の節）

- 表：使う場合／使わない場合（Organizations＋Terraform だけ）の比較。一人で保守する量、柔軟さ、費用（Config などの課金を含む）、更新の手間、既存 Organization の有無
- 結論：本書は使う前提。使わない場合は各章のコラムで読み替える

## Landing Zone 4.0 の変更点

- サービス統合が選択式になった（Config、CloudTrail、セキュリティロール、Backup）。どれを選ぶかは第 10 章
- Config の統合を外すと、検出コントロール、Account Factory、OU の登録などが使えなくなる（Control Tower を使う意味の多くがなくなる）
- Security OU の作成を強制しなくなった（統合用のアカウントは 1 つの親 OU にまとめる）
- ベースラインなしでコントロールだけを使う形（Controls-Only）
- 「ガードレール」は「コントロール」に、Controls Library は Control Catalog に名前が変わった

## コントロールの種類

- 予防（SCP／RCP）、検出（Config ルール）、事前（CloudFormation フック）
- 必須・強く推奨・選択の区分

## 既存の Organization に導入する場合

- 既存の Organization では Controls-Only モードも候補になる、という判断まで（要確認）。登録の手順は第 10 章

## 古い Landing Zone からの更新

- 更新前の確認。更新に失敗しても前のバージョンには戻らない（詳しくは第 22 章）

## Account Factory

- 本書では Terraform からの払い出しも比較する（第 17 章）

## ドリフトの原因と修正

- 何をするとドリフトになるか、どう直すか
- 「OU 間の移動は Control Tower 経由」の理由

## Control Tower を使わない場合（コラム）

## チェックリスト

:::details 判断ポイントと結論

- 一人で担当するなら、Control Tower を使って自前で作る量を減らす。
- 既存の Organization があるなら Controls-Only モードも候補にする（要確認）。
- AFT は使わない（数十アカウント規模では重い）。

:::

:::details 図・コード・チェックリスト

- 図：Control Tower が作るもの（OU、アカウント、ロール、トレイルなど）
- 表：使うかどうかの判断表、コントロールの種類
- コード：Terraform でコントロールを有効にする最小例（`aws_controltower_control`）

:::

:::details 参照する一次情報

- Control Tower ユーザーガイド：リリースノート（2025）、ドリフト、リソースの作成と変更のガイダンス
- AWS 規範ガイダンス：Terraform で Control Tower のコントロールを管理する
- クラスメソッドの LZ 4.0 解説は補足

:::

:::details 他の章との関係

- 構築手順は第 10 章、Terraform との境界は第 11 章、LZ の更新は第 22 章
- 予防コントロールの仕組みは第 5 章、使い分けは第 15 章

:::

:::details 確認済みの事実（確認日 2026-12-18）

- LZ 4.0 の統合の選択式化と依存関係 https://docs.aws.amazon.com/controltower/latest/userguide/key-changes-lz-v4.html
- Config の統合を外した場合に使えなくなる機能 https://docs.aws.amazon.com/controltower/latest/userguide/config-integration-feature-comparison.html
- 入れ子の OU は Root の下に 5 階層まで。Security OU の下に OU は登録できない https://docs.aws.amazon.com/controltower/latest/userguide/nested-ous.html
- ホームリージョンは後から変えられない https://docs.aws.amazon.com/controltower/latest/userguide/region-how.html
- Control Tower 自体は無料。Config、CloudTrail、S3 などの利用料がかかる https://aws.amazon.com/controltower/pricing/
- コントロールの区分（予防・検出・プロアクティブ）と名前の変更 https://docs.aws.amazon.com/controltower/latest/userguide/controls.html
- LZ の更新に失敗しても前のバージョンには戻らず、状態が不定になる場合がある https://docs.aws.amazon.com/controltower/latest/userguide/troubleshooting.html

:::

:::details 要再確認

- Controls-Only の前提条件と制約
- Security OU（統合用のアカウントの親 OU）に、統合用以外のアカウントを置けるか

:::
