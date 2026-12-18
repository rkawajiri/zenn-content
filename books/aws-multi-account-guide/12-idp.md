---
title: "会社の ID 管理との連携（IdP）"
---

:::message
この章はアウトライン（執筆前の構成案）です。
:::

**読者ができるようになること**

- 会社の IdP（Entra ID、Google Workspace、Okta など）と Identity Center をつなぎ、社員が会社の ID で AWS にログインできるようにする。
- IdP のグループを使えない場合（管理権限がない、Google Workspace を使っている）でも、取れる選択肢を選べる。
- 入社・異動・退職に合わせて、AWS へのアクセスが自動で付いたり外れたりする流れを作れる。
- 緊急用のアクセス（break-glass）とルートユーザーの扱いを決めて実装できる。

（冒頭の段落）AWS 専用の ID をなくし、会社の ID に寄せる

## 接続の仕組み

- SAML（ログイン）と SCIM（ユーザーとグループの同期）
- 図：IdP → Identity Center → 許可セット → 各アカウント

## IdP ごとの違い

- 表：Entra ID、Google Workspace、Okta、IdP なし（組み込みのディレクトリ）。SCIM の対応、グループの同期（Google Workspace はグループを自動同期できない）、入れ子のグループの扱い
- 本書の手順は Entra ID を中心に書き、ほかの IdP は違いだけを示す

## Entra ID と接続する手順

- エンタープライズアプリケーションの作成、SAML の設定、SCIM の設定
- 入れ子のグループのユーザーは同期されない（直接のメンバーだけ）。同期は約 40 分ごと。グループの設計で避ける方法

## IdP のグループを使えない場合

- よくある状況は 2 つ：IdP は別の部署が管理していてグループを自由に作れない。または、Google Workspace のようにグループを自動同期できない IdP を使っている
- 選択肢の比較：管理権限の一部委任を依頼する（Entra ID なら管理単位の範囲でグループ管理者を割り当てる。管理者に P1 以上のライセンスが必要）、IdP 側はユーザーの同期だけにして Identity Center 側でグループを持つ、依頼の手順を決めて都度作ってもらう
- IdP の管理者に依頼するときの説明の例

## グループの設計と命名

- 命名規則の例（`AWS_<グループ>_<接続先>_<役割>` など）。グループと許可セットと割り当ての対応表
- 管理アカウントに入るグループは別にし、人数を最小限にする

## 許可セットと割り当てを Terraform で管理する

- 許可セット、割り当て、（IdP が Entra ID なら）azuread プロバイダでグループも管理する場合の範囲

## 入社・異動・退職の流れ

- IdP のグループの変更 → SCIM で同期 → AWS へのアクセスが変わる
- 退職時に AWS 側でやることがないことを確認する（IAM ユーザーや長期の鍵が残っていないこと）
- 定期的なアクセスの棚卸し（第 22 章で定期作業として）

## 緊急用のアクセス（break-glass）

- IdP や Identity Center が使えないときのための入り口
- 方式は書く前に決める（2026-12-18 の見直し）。候補：(a) 管理アカウントのルートユーザーを緊急用とする、(b) 管理アカウントに例外として緊急用の IAM ユーザーを置く、(c) 専用のアカウントに置く
- Identity Center のドキュメントは、IdP から IAM に直接フェデレーションする「緊急用のアカウント」と、各アカウントの読み取り用・作業用のロールを、障害の前に用意して定期的に試すよう勧めている（https://docs.aws.amazon.com/singlesignon/latest/userguide/emergency-access.html ）。IdP も使えない場合は Well-Architected の break-glass の手順を参照するよう案内している（未読）
- 第 4 章は管理アカウントに IAM ユーザーを置かないとしている。(b) を選ぶ場合は第 4 章の表に例外として書き足す
- 使ったら必ず通知が飛ぶようにする
- 誰が持つかは第 8 章、保管と引き継ぎは第 23 章

## ルートユーザーの扱い

- メンバーアカウントのルートの認証情報を削除する（ルートアクセスの一元管理。要確認：仕組みと委任）
- 管理アカウントのルートの守り方は第 8 章を参照し、ここでは繰り返さない

## チェックリスト

:::details 判断ポイントと結論

- IdP があるなら必ず接続する。IdP がない会社は Identity Center の組み込みのディレクトリで始める。
- IdP のグループを使えない場合（管理権限がない、または Google Workspace）は、まず委任を依頼し、無理なら Identity Center 側でグループを持つ。
- break-glass は小〜中規模なら別アカウントにせず、管理アカウントに置いて通知で見張る。

:::

:::details 図・コード・チェックリスト

- 図：IdP から各アカウントまでの流れ、入社・異動・退職の流れ
- 表：IdP ごとの違い、管理権限がない場合の選択肢、グループと許可セットの対応表
- コード：許可セットと割り当ての Terraform、azuread でのグループ作成の例、break-glass の利用を通知する EventBridge ルールの例
- チェックリスト：接続前、接続後、IAM ユーザーを廃止する前の確認

:::

:::details 参照する一次情報

- IAM Identity Center ユーザーガイド：外部 IdP との接続（Entra ID、Google Workspace、Okta の各手順）、SCIM、委任管理者
- Microsoft Learn：Entra ID と Identity Center の連携、プロビジョニングの制約（入れ子のグループ）、管理単位
- Organizations ユーザーガイド：ルートアクセスの一元管理

:::

:::details 他の章との関係

- 前提：第 6 章（Identity Center の仕組みと IdP の選択肢）、第 10 章（委任管理者の配置）、第 11 章（Terraform の実行環境）
- IAM ユーザーから移行する手順は第 14 章、外部の人のアクセスは第 18 章

:::

:::details 確認済みの事実（確認日 2026-12-18）

- Entra ID の SCIM は入れ子のグループのユーザーを同期しない。同期は約 40 分ごと https://learn.microsoft.com/en-us/entra/identity/app-provisioning/how-provisioning-works
- Google Workspace はグループを自動同期できない https://docs.aws.amazon.com/singlesignon/latest/userguide/gs-gwp.html
- Okta はグループも同期できる（割り当てと Group Push に同じグループは使えない） https://docs.aws.amazon.com/singlesignon/latest/userguide/gs-okta.html
- Entra ID のグループ管理者は管理単位の範囲で割り当てられる。P1 または P2 が必要 https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/manage-roles-portal
- ルートアクセスの一元管理：メンバーのルートの認証情報の削除、特権操作。IAM の委任管理者に対応 https://docs.aws.amazon.com/IAM/latest/UserGuide/id_root-enable-root-access.html

:::

:::details 要再確認

- ID ソースを Identity Center のディレクトリから外部の IdP に切り替えるときに、既存のユーザー・グループ・割り当てがどうなるか（第 6 章から参照）
- なし（第1ラウンドですべて確認済み）

:::
