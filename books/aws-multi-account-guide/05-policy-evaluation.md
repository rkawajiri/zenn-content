---
title: "ポリシーの評価ロジック"
---

:::message
この章はアウトライン（執筆前の構成案）です。
:::

**読者ができるようになること**

- ある操作が許可されるか拒否されるかを、関係するポリシーから判断できる。
- SCP、RCP、権限境界、宣言型ポリシーのどれで何を制御すべきかを選べる。
- 「SCP は権限を与えない」ことを説明できる。

（冒頭の段落）SCP を設定したのに操作が通る／通らない例

## 最初に押さえる 3 点

- SCP は権限を与えず、上限を決めるだけ
- 明示的な拒否はすべてに優先する
- 管理アカウントには SCP が効かない
- ここまで読めば第 8〜16 章は進められる。以降の節は `:::details` で折りたたみ、必要になったら読む

## ポリシーの種類と役割

- 表：アイデンティティベース、リソースベース、権限境界、セッションポリシー、SCP、RCP、宣言型ポリシー
- 「権限を与えるもの」と「上限を決めるもの」の区別

## 評価の流れ

- 図：明示的な拒否 → 組織のポリシー（SCP・RCP）→ リソースベース → 権限境界 → セッションポリシー → アイデンティティベース
- 同じアカウント内とクロスアカウントの違い

## SCP

### SCP が制御する範囲（権限の付与ではなく上限）

### SCP が効かないアカウントとロール

### SCP で使える書き方

- 今の公式ドキュメント（SCP の構文のページ）に沿って説明する：Allow と Deny の両方で Condition を使える、Allow の Resource は `*` だけ
- 本書の例は Deny で書く（仕様の変更があっても動く書き方）
- 2025-09 の「IAM ポリシー言語への完全対応」は、執筆時に公式に確認できた場合だけ触れる

## RCP

- SCP との違い。対応サービス（要確認）

## 権限境界

## 宣言型ポリシー

## 目的別のポリシーの選び方

- 表：やりたいこと → 使うポリシー

## ポリシーの検証ツール

- IAM ポリシーシミュレーター、Access Analyzer のポリシー検証

## 評価の練習問題（3〜4 問）

## チェックリスト

:::details 判断ポイントと結論

- 「誰にも許したくないこと」は SCP。「外部からのアクセスを防ぎたい」は RCP。「権限の委任に上限を付けたい」は権限境界。「設定を固定したい」は宣言型ポリシー。
- 個別のポリシー例は第 15 章に回す。この章は仕組みの理解に集中する。

:::

:::details 図・コード・チェックリスト

- 図：評価の流れ
- 表：ポリシーの種類と役割、やりたいこと → 使うポリシー
- コード：SCP の最小例（2025-09 以降の書き方）と、旧来の書き方の比較

:::

:::details 参照する一次情報

- IAM ユーザーガイド：ポリシーの評価ロジック
- AWS Security Blog：SCP の IAM 言語完全対応（2025-09-19）
- Organizations ユーザーガイド：SCP、RCP、宣言型ポリシー

:::

:::details 他の章との関係

- 第 7 章（Control Tower の予防コントロールは SCP／RCP）、第 15 章（禁止のルールの設計）の前提
- 第 15 章と重複しやすい。この章は「仕組み」、第 15 章は「何をどこで禁止するか」

:::

:::details 確認済みの事実（確認日 2026-12-18）

- 評価の順序：明示的な Deny → RCP → SCP → リソースベース → アイデンティティベース → 権限境界 → セッションポリシー https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic_policy-eval-denyallow.html
- SCP は管理アカウントのユーザーとロールに効かない https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html
- RCP は管理アカウントのリソースとサービスリンクロールに効かない。対応サービスは約 90（S3、KMS、STS、SQS、Secrets Manager など） https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_rcps.html
- SCP と RCP はサービスリンクロールに効かないが、宣言型ポリシーは効く https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_declarative.html
- 宣言型ポリシー（EC2）の対象：VPC Block Public Access、シリアルコンソール、AMI の公開ブロック、許可する AMI、IMDS の既定値、EBS スナップショットの公開ブロックなど https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_ec2.html

:::

:::details 要再確認

- SCP の IAM 言語への完全対応（2025-09）の内容。ブログ本文を取得できず、SCP の構文のページには「Resource には * だけ」と書かれていて食い違う

:::
