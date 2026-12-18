---
title: "ログインと権限の一元管理（IAM Identity Center）"
---

:::message
この章はアウトライン（執筆前の構成案）です。
:::

**読者ができるようになること**

- Identity Center の構成要素（ID ソース、ユーザー・グループ、許可セット、割り当て）を説明できる。
- 組織インスタンスとアカウントインスタンスのどちらを使うかを判断できる。
- 許可セットを「職務 × 強さ」で設計する方針を立てられる。

（冒頭の段落）人ごとに IAM ユーザーとアクセスキーがある状態

## Identity Center の仕組み

### ID ソース（組み込み、外部 IdP、AD）

- 表：IdP の選択肢ごとの違い（Entra ID／Google Workspace／Okta／IdP なしで組み込みのディレクトリ）。SCIM の可否、グループの同期（Google Workspace はグループを自動同期できない）
- IdP がない会社や、IdP の管理権限を持っていない場合の選び方

### ユーザーとグループ

### 許可セット

### 割り当て

- 図：この 4 つの関係

## 組織インスタンスとアカウントインスタンス

- 表：違いと使い分け。アカウントインスタンスでは AWS アカウントへのアクセス（許可セット）と委任管理者が使えない。アカウントインスタンスに対応するアプリの例（Amazon Q Business、AWS Quick、SageMaker Unified Studio など）

## 委任管理者

- 管理アカウントの外で運用する。できないこと（管理アカウントに割り当てた許可セットは変更できない）。ID ソースの変更と SCIM トークンの管理は、許可セットの管理と別の担当にすることを AWS が推奨

## 許可セットの設計

### 職務と権限の強さによる分け方（Admin／PowerUser／Developer／ReadOnly／Billing）

### AWS 管理ポリシーとカスタマー管理ポリシー、インラインポリシーの使い分け

### 管理アカウント用の許可セット

### セッションの長さ

## CLI での利用（`aws sso login` とプロファイル）

- `aws sso login` とプロファイルの設定。開発者向けの案内文の例

## チェックリスト

:::details 判断ポイントと結論

- 組織インスタンスを使い、委任管理者のアカウントで運用する。
- 許可セットは少数から始め、増やすときは理由を残す。
- 管理アカウント用の許可セットは別に作り、割り当てる人を最小限にする。

:::

:::details 図・コード・チェックリスト

- 図：ID ソース、グループ、許可セット、アカウントの関係
- 表：インスタンスの種類、許可セットの初期セット
- コード：許可セットと割り当ての Terraform の最小例

:::

:::details 参照する一次情報

- IAM Identity Center ユーザーガイド：組織インスタンスとアカウントインスタンス、委任管理者、許可セット
- クラスメソッドの記事（許可セットを管理アカウント用と分ける）は補足

:::

:::details 他の章との関係

- IdP との接続、グループの命名、break-glass、入社・異動・退職の流れは第 12 章
- IAM ユーザーからの移行手順は第 14 章
- 外部ベンダー向けの許可セットは第 18 章

:::

:::details 確認済みの事実（確認日 2026-12-18）

- 委任管理者は管理アカウントに割り当てた許可セットを変更できない https://docs.aws.amazon.com/singlesignon/latest/userguide/delegated-admin.html
- アカウントインスタンスは 1 アカウント・1 リージョンに閉じ、AWS アカウントへのアクセスや委任管理者が使えない。組織インスタンスを推奨 https://docs.aws.amazon.com/singlesignon/latest/userguide/identity-center-instances.html
- アカウントインスタンスに対応するアプリの一覧 https://docs.aws.amazon.com/singlesignon/latest/userguide/awsapps-that-work-with-identity-center.html
- Google Workspace はユーザーを SCIM で同期できるが、グループは自動同期できない https://docs.aws.amazon.com/singlesignon/latest/userguide/gs-gwp.html
- Okta はユーザーとグループ（Group Push）を同期できる https://docs.aws.amazon.com/singlesignon/latest/userguide/gs-okta.html

:::

:::details 要再確認

- なし（第1ラウンドですべて確認済み）

:::
