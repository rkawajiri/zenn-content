---
title: "Entra ID を触ったことがない AWS 担当が、ほぼ無料で IAM Identity Center 連携を試して「情シスへの依頼書」を作る"
emoji: "🔑"
type: "tech"
topics: ["aws", "entraid", "iamidentitycenter", "sso", "情シス"]
published: false
---

<!--
骨子（2026-12-27 時点の調査ベース。実機では未検証）。
[要検証] = 実機で確かめてから書く箇所 / [画面] = スクリーンショットを撮る箇所
-->

## はじめに

- 状況：AWS 組織を新しく作ることになった。社員の ID は Entra ID にあり、管理は IT 管理部。自分は Entra ID を触ったことがない
- 困りごと：設定を頼む側が具体的な手順を伝える必要があるのに、画面を見たことがないので実感を持って伝えられない
- やること：個人の検証環境で **Entra 管理者と AWS 管理者の両方の役** を一人でやり、最後に依頼書にまとめる
- 連携手順だけなら公式チュートリアルや既存記事で足りる。この記事が足すのは次の 3 点
  1. 無料でどこまで試せるか（グループ割り当ての壁を含む）
  2. 各手順が「どちらの担当の作業か」
  3. IT 管理部にそのまま渡せる依頼書

### 対象読者 / 扱わないこと

- 対象：AWS は分かるが Entra ID は初めての人
- 扱わない：条件付きアクセスの設計、PIM、ABAC、Control Tower、オンプレ AD 同期

## 先に結論

- 試せる範囲と費用（下の表）
- 本番で IT 管理部に頼むことは 4 つ、こちらから渡すものは 2 組、もらうものは 1 つ
- 実際にかかった金額：[要検証] 円

| 試したいこと | Entra ID Free | P1 / P2（試用可） |
|---|---|---|
| SAML で AWS にサインイン | できる | できる |
| ユーザー個別の割り当て | できる | できる |
| SCIM でユーザーを同期 | できる見込み [要検証] | できる |
| **グループ単位の割り当て・同期** | **できない** | できる |
| 入れ子グループの展開 | できない | **できない** |

## 仕組みを 5 分で

- SAML = サインイン（本人確認の結果を渡す）、SCIM = 名簿の同期。別々の設定で、片方だけでも動く
- SAML だけではユーザーは AWS 側に作られない。だから SCIM か手動作成が要る
- 権限（許可セット）を決めるのは AWS 側。Entra 側が決めるのは「誰が・どのグループか」まで
- 用語の対応表：テナント / エンタープライズアプリケーション / 割り当て / プロビジョニング

```mermaid
flowchart LR
  subgraph E["Entra ID（IT 管理部）"]
    U["ユーザー・グループ"] --> A["エンタープライズアプリ<br>AWS IAM Identity Center"]
  end
  subgraph W["AWS（自分）"]
    I["IAM Identity Center"] --> P["許可セット"] --> C["AWS アカウント"]
  end
  A -- "SAML：サインイン" --> I
  A -- "SCIM：名簿の同期" --> I
```

## 費用と、始める前の注意

### Microsoft 側

- Azure 無料アカウントを作ると Entra ID Free のテナントが手に入る [要検証：登録直後の状態とテナント名]
- カード登録が必要。本人確認用で、従量課金へ自分で切り替えない限り請求されない
- **無料・試用のテナントから 2 つ目のテナントは作れない**。「テナントの作成」ボタンの手順を載せた古い記事のとおりには進めないことがある
- 会社のメールアドレスで登録しない。会社のテナントに混ざるのを避けるため、個人の Microsoft アカウントとブラウザの別プロファイルを使う
- Microsoft 365 開発者プログラムの無料 E5 は対象者が限られるので、今回は使わない

### AWS 側

- Organizations と IAM Identity Center に追加料金はない
- **無料プランのアカウントで Organizations を作ると、自動で有料プランに移り、無料クレジットは即時に失効する**。クレジットを残したいアカウントでは試さない
- 「アカウントインスタンス」なら Organizations は不要だが、許可セットが使えず AWS アカウントへのサインインを試せない。今回は「組織インスタンス」を使う
- 「マルチリージョン」を選ぶと KMS の料金がかかる。「シングルリージョン」を選ぶ
- 請求アラート（AWS Budgets）を先に設定する

## Step 1. Entra ID のテナントを用意する【Entra 管理者役】

- Azure 無料アカウントに登録 → Entra 管理センターを開く [画面]
- 見ておく場所：概要（テナント ID・ライセンス）、ユーザー、グループ、エンタープライズアプリ [画面]
- テストユーザーを 2 人作る。**名・姓・表示名を必ず埋める**（空だと同期に失敗する）
- セキュリティの既定値群で MFA 登録を求められる。テストユーザー用に認証アプリを準備
- ここで実感できること：IT 管理部が普段見ている画面

## Step 2. AWS 組織と IAM Identity Center を用意する【AWS 担当】

- 検証専用の AWS アカウントを新規に作る（会社のアカウントや、クレジットが残っている個人アカウントは使わない）
  - 登録時のプラン選択の画面と、組織を作った後にプランとクレジットの表示がどう変わるかを記録 [画面] [要検証]
  - 最初にルートユーザーの MFA と AWS Budgets のアラートを設定
- Organizations を作成し、IAM Identity Center を有効化（組織インスタンス・シングルリージョン・東京）[画面]
- リージョンは後から気軽に変えられないので、本番では先に決める
- 許可セットを作る（ReadOnlyAccess）
- メンバーアカウントは作らない。管理アカウントだけで試せて、片付けも楽
- ルートユーザーか IAM の管理者を残す。連携が壊れたときに入れなくなるのを防ぐ

## Step 3. SAML でサインインできるようにする【往復あり】

一番混乱しやすい所。画面を行き来するので、受け渡しで区切って書く。

1. 【AWS】ID ソースの変更 → 外部 ID プロバイダー → サービスプロバイダーの値を控える
   - メタデータのファイルを変更の完了前に落とせるか、値を写すのかを確認 [要検証：公式文書の中でも記述が食い違う]
2. 【Entra】ギャラリーから「AWS IAM Identity Center」を追加 → SAML 設定に値を入れる
3. 【Entra】フェデレーションメタデータ XML をダウンロード → AWS 担当へ
4. 【AWS】XML をアップロードして変更を確定
5. 【Entra】ユーザーをアプリに割り当て
6. 【AWS】同じユーザー名のユーザーを手動で作り、許可セットを割り当て
7. サインインを試す [画面]

- わざと失敗させる：割り当てを外す / ユーザー名をずらす → それぞれのエラー画面を載せる（本番の切り分けに使える）

## Step 4. SCIM で名簿を同期する【往復あり】

1. 【AWS】自動プロビジョニングを有効化 → SCIM エンドポイントとアクセストークンを控える（**トークンが見えるのはこの一度だけ**）
2. 【Entra】プロビジョニング設定に入力 → 接続テスト → 開始 [画面]
3. 2 人目のユーザーを割り当て、「オンデマンドでプロビジョニング」ですぐ確認（通常の同期は約 40 分間隔）
4. Step 3 で手動で作ったユーザーがどう扱われるか [要検証]
5. Entra 側でユーザーを無効にすると AWS 側はどうなるか [要検証]：退職者対応の説明に直結する

- Free のままで通るか [要検証]。「SCIM には P1 が必要」と書く記事もあるが、Microsoft の文書で P1 が必要とされているのは **グループでの割り当て**。AWS の公式チュートリアルもユーザー単位の割り当てで進む

## Step 5. グループで権限を割り当てる【P2 の 30 日試用】

- まず Free のまま、グループを割り当てられない画面を見る [画面]
- P2 試用を有効化（試用後に自動で課金されないかを登録画面で確認 [要検証]）
- `aws-readonly` / `aws-admin` グループ → 割り当て → 同期 → 許可セットと結び付ける
- 入れ子グループのメンバーが **同期されない** ことを確かめる。会社が部署グループを入れ子にしていると本番で必ず当たる

## Step 6. IT 管理部への依頼書にまとめる

この記事の主役。Step 1〜5 で触った結果をテンプレートにする。

### 先に聞くこと

- ライセンスは P1 以上か（Microsoft 365 Business Premium や E3 には P1 が含まれる）
- 既存グループは使えるか、入れ子になっていないか
- UPN とメールアドレスは一致しているか、姓名は埋まっているか
- 条件付きアクセスや MFA の方針で、AWS へのサインインに影響するものはあるか
- 作業者は「クラウド アプリケーション管理者」以上のロールを持っているか

### 受け渡し表

| 向き | もの | 扱い |
|---|---|---|
| AWS → IT 管理部 | 識別子（Issuer URL）、応答 URL（ACS URL）、サインオン URL | 秘密ではない |
| IT 管理部 → AWS | フェデレーションメタデータ XML | 秘密ではないが、改ざんされない経路で |
| AWS → IT 管理部 | SCIM エンドポイント、アクセストークン | **トークンは秘密情報**。チャットに平文で貼らない |

### 依頼文テンプレート

- 目的 / お願いしたい 4 作業（アプリ追加、SAML 設定、グループ割り当て、プロビジョニング設定）/ 影響範囲（既存ユーザーのサインインは変わらない）/ 完了の確認方法 / 戻し方
- Step 3〜5 のスクリーンショットを添える

### 連携後の運用で決めておくこと

- SCIM トークンは **1 年で失効** し、同期が止まる。更新の担当と時期
- SAML 証明書の期限と通知先 [要検証：アプリの画面で確認]
- 入社・異動・退職時に、どちらが何をするか
- Entra ID が使えないときの緊急用アクセス

## 片付け

- 【Entra】プロビジョニングを停止 → アプリを削除
- 【AWS】IAM Identity Center を削除 → Organizations を削除。有料プランからは戻らないので、不要ならアカウントも解約
- 【Microsoft】P2 試用と Azure サブスクリプションを解約 → テナントを削除。サブスクリプションが残っている間は消せず、待ち時間が出る
- 数日後に両方の請求が 0 円であることを確認 [画面]

## まとめ

- やってみて初めて分かったこと（実機検証のあとに書く）
- 依頼するときの言い方がどう変わったか：Before / After

## 参考

- [Configure SAML and SCIM with Microsoft Entra ID and IAM Identity Center（AWS）](https://docs.aws.amazon.com/singlesignon/latest/userguide/idp-microsoft-entra.html)
- [Enable IAM Identity Center（AWS）](https://docs.aws.amazon.com/singlesignon/latest/userguide/enable-identity-center.html)
- [Account instances of IAM Identity Center（AWS）](https://docs.aws.amazon.com/singlesignon/latest/userguide/account-instances-identity-center.html)
- [AWS Free Tier のプラン（AWS）](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier-plans.html)
- [Create a new tenant in Microsoft Entra ID（Microsoft）](https://learn.microsoft.com/en-us/entra/fundamentals/create-new-tenant)
- [アプリへのユーザーとグループの割り当て（Microsoft）](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/assign-user-or-group-access-portal)
- [プロビジョニングの仕組み（Microsoft）](https://learn.microsoft.com/en-us/entra/identity/app-provisioning/how-provisioning-works)
