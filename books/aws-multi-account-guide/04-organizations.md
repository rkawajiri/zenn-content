---
title: "アカウントをまとめる仕組み（Organizations）"
---

:::message
この章はアウトライン（執筆前の構成案）です。
:::

**読者ができるようになること**

- Organizations の構成要素（管理アカウント、メンバーアカウント、OU、ポリシー）を説明できる。
- 管理アカウントに何を置き、何を置かないかを判断できる。
- 委任管理者の仕組みを理解し、どのサービスを委任するかを考える準備ができる。

（冒頭の段落）アカウントが個別に存在し、まとめて管理できていない状態

## 構成要素

### 管理アカウントとメンバーアカウント

### OU とポリシーの継承

### 組織のポリシーの種類（一覧のみ。中身は第 5 章）

### 「すべての機能」と「一括請求のみ」の違い

## 管理アカウントに置くもの・置かないもの

- SCP が効かない、侵害されたときの影響が組織全体に及ぶ
- 置いてよいもの：Organizations、請求、Control Tower、Identity Center（委任しない場合）

## 信頼されたアクセスと委任管理者

### 信頼されたアクセス

### 委任管理者

- 表：主なサービスと委任の可否
- 一括請求の基本：請求がどう見えるか。リセラー経由だと何が見えないか（詳しくは第 8 章、第 21 章）

## メンバーアカウントの作成と招待

- メールアドレスの扱い、ルートユーザー（新しく作るアカウントは既定でルートの認証情報を持たない）。閉鎖の手順は第 22 章
- 組織間の直接移管（2025-11）にも触れる。詳しくは第 14 章

## 既存の Organization を点検する

- 前任者やベンダーが作った Organization がある場合の確認項目（管理アカウントの持ち主とルートの MFA、すべての機能が有効か、OU と SCP、信頼されたアクセス、委任管理者、Control Tower の有無と LZ のバージョン）
- 点検結果から、第 7 章（Control Tower の導入・更新）と第 14 章（統合）へ

## Terraform での Organizations の管理

- Terraform の `aws_organizations_*` リソースの紹介。実装は第 11 章

## チェックリスト

:::details 判断ポイントと結論

- 管理アカウントにはワークロードを置かない。
- 委任できるものは委任する。委任先のアカウントは第 10 章で決める。

:::

:::details 図・コード・チェックリスト

- 図：管理アカウント、OU、メンバーアカウントの関係
- 表：サービスと委任の可否
- コード：OU を 1 つ作る Terraform の最小例

:::

:::details 参照する一次情報

- Organizations ユーザーガイド：マルチアカウント環境のベストプラクティス、管理アカウントのベストプラクティス
- Organizations ユーザーガイド：委任管理者に対応するサービスの一覧
- What's New：組織間の直接移管（2025-11-19）

:::

:::details 他の章との関係

- 第 5 章（ポリシー）、第 6 章（Identity Center）の前提
- 委任先の配置は第 10 章、アカウント移管の手順は第 14 章

:::

:::details 確認済みの事実（確認日 2026-12-18）

- OU は Root の下に 5 階層まで（Root は数えない）。アカウント数の既定の上限は 10 で、引き上げ可能。同時に作成できるのは 5 https://docs.aws.amazon.com/organizations/latest/userguide/orgs_reference_limits.html
- 委任管理者に対応：GuardDuty、Security Hub CSPM、Config、Access Analyzer、Identity Center、CloudTrail、Macie、Inspector、Detective、Firewall Manager、Backup、StackSets、IAM（ルートアクセス管理）、Account Management https://docs.aws.amazon.com/organizations/latest/userguide/orgs_integrate_services_list.html
- 新しく作るメンバーアカウントは既定でルートの認証情報を持たない（ルートアクセスの一元管理を有効にした場合） https://docs.aws.amazon.com/IAM/latest/UserGuide/id_root-enable-root-access.html

:::

:::details 要再確認

- ルートアクセスの一元管理は第 12 章が本拠地。この章では 1 行で触れる

:::
