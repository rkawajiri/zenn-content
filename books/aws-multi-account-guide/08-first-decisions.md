---
title: "導入前に決める事項"
---

:::message
この章はアウトライン（執筆前の構成案）です。
:::

**読者ができるようになること**

- 組織を作り始める前に決めておくべき事項（契約形態、体制、管理アカウントの守り方、ホームリージョン）を決められる。
- 上司に、作業の内容・期間・費用を説明して承認を得る準備ができる。

（冒頭の段落）後から変えにくいものを先に決める

## 契約形態

- 表：直接契約、リセラー経由（Billing Transfer 非対応）、リセラー経由（Billing Transfer 対応）の違い。自社の Organization を持てるか、請求の見え方、割引、CloudTrail などの見え方
- 判断の流れ：今の契約のまま自社の Organization を作れるか
- パートナーに確認する質問のリスト（Billing Transfer への対応、Organization を作った場合の割引の扱い、ログを誰が見られるか、移行時の手順）
- 移行の手順は第 14 章

## サポートプラン

- 表：プランごとに得られるもの（Basic、Business Support+、Enterprise Support、Unified Operations。2025〜2026 年にプランの構成が変わった）
- 一人で担当する場合に、どのプランが必要かの考え方
- 料金や TAM の有無など変わりやすい点は書かず、公式のページへリンクする

## 管理アカウントを誰がどう守るか

- 管理アカウントのルートのメールアドレス（共有アドレス、受信できる人）
- MFA デバイスの保管（ハードウェア MFA を 2 つ、別の場所に）
- 管理アカウントに入れる人を最小限に
- 緊急用のアクセス（break-glass）を誰が持つか。実装は第 12 章、保管と引き継ぎは第 23 章

## ホームリージョンと使うリージョン

- Control Tower のホームリージョンは後から変えられない
- 使うリージョンの決め方（データの置き場所、使いたいサービスの提供状況）

## 体制と外部の支援

- 外部の手を借りる選択肢（MSP、パートナー、サポートプラン）と、それぞれに任せられること
- 自分でやることと任せることの線引き

## 経営への説明と予算

- 説明に含める内容：なぜ必要か（第 3 章）、何をどの順で（第 1 章）、期間と費用（第 1 章、第 21 章）、やらない場合のリスク
- 費用の内訳：統制の仕組み自体の費用、サポートプラン、外部の支援

## 決定事項の記録

- Control Tower を使うか（第 7 章の判断基準で決めた結論）もここに記録する
- 決めたことと理由を残すひな形（後任者のため）

## チェックリスト

:::details 判断ポイントと結論

- リセラー経由でも、Billing Transfer に対応したパートナーなら自社の Organization を持てる。まずパートナーに確認する。
- 管理アカウントの守り方（メールアドレス、MFA デバイス、入れる人）は、組織を作る前に決める。
- 一人で抱え込まず、任せる範囲を最初に決める。

:::

:::details 図・コード・チェックリスト

- 表：契約形態の比較、パートナーへの質問リスト、サポートプランの比較、任せられることの一覧
- 図：契約形態の判断の流れ
- ひな形：決定事項の記録、経営への説明資料の構成
- コード：なし

:::

:::details 参照する一次情報

- What's New：Billing Transfer（2025-11-19）、Billing Transfer のドキュメント
- AWS サポートプランのページ
- Control Tower ユーザーガイド：ホームリージョン
- Organizations ユーザーガイド：管理アカウントのベストプラクティス

:::

:::details 他の章との関係

- 第 7 章（Control Tower を使うかの判断）の結論を使う
- 第 14 章（リセラー配下からの移行）、第 12 章（break-glass の実装）、第 23 章（属人化対策）へ続く

:::

:::details 確認済みの事実（確認日 2026-12-18）

- Control Tower のホームリージョンは後から変えられない https://docs.aws.amazon.com/controltower/latest/userguide/region-how.html
- サポートプランは Basic、Business Support+、Enterprise Support、Unified Operations。最低料金は Business Support+ が月 29 ドル、Enterprise が月 5,000 ドル https://aws.amazon.com/premiumsupport/plans/ https://aws.amazon.com/premiumsupport/pricing/
- Billing Transfer：パートナーが請求の責任を持ち、顧客は自分の管理アカウントを持ち続ける https://aws.amazon.com/about-aws/whats-new/2025/11/aws-channel-partner-billing-transfer

:::

:::details 要再確認

- Billing Transfer の料金と、顧客側から対応パートナーを確かめる方法
- サポートプランのうち TAM が付くもの

:::
