---
title: "データ・AI 基盤"
---

:::message
この章はアウトライン（執筆前の構成案）です。
:::

**読者ができるようになること**

- データ基盤と生成 AI の利用を、どのアカウントと OU に置くかを決められる。
- 使ってよい生成 AI のモデルとリージョンを、組織全体で制限できる。
- アカウントをまたいでデータを共有するときの方式を選べる。

**書き方の方針**

- 中心は Amazon Bedrock などの生成 AI の利用の統制。分析サービスは、アカウントの置き場所と共有の方式に絞る。
- 特定の分析サービスを前提にしない。SageMaker や QuickSight などは例として触れる。

（冒頭の段落）生成 AI を使いたいという依頼は、各部署から一斉に来る。個別に許可していくと、どのアカウントでどのモデルに何のデータを送っているか分からなくなる

## データ・AI のアカウントの置き場所

- データ基盤（データレイク、分析）のアカウント：社内向けの Workloads に置くか、専用の OU を作るか（第 9 章）
- 研究・検証用と事業用を分ける
- データを作るアカウントと使うアカウントを分ける考え方

## 生成 AI の利用の統制

- 使ってよいモデルとリージョンを SCP で制限する（モデルの ID を条件にする）
- リージョンをまたぐ推論（クロスリージョン推論）とリージョン制限の関係
- 入力するデータの区分（使ってよいデータ、使ってはいけないデータ）
- ログ：モデルの呼び出しの記録を残す設定
- 社内の利用ルールとの対応（ルールの文書そのものは本書の範囲外）

## データの共有

- 共有の方式：S3 のバケットポリシー、RAM、Lake Formation
- 組織の中だけに限る条件（`aws:PrincipalOrgID` など）とデータペリメーター（第 15 章）
- 移行や組織の変更で共有が切れる場合（第 14 章）

## 分析サービスの使い方とアカウント

- 分析サービスごとのインスタンスの持ち方（組織単位／アカウント単位）と、どのアカウントに置くか
- ユーザーの認証を Identity Center とつなぐ（第 6 章、第 12 章）
- 例：次世代の Amazon SageMaker（SageMaker Unified Studio、SageMaker AI）、AWS Quick（Quick Sight）

## 費用の管理

- 生成 AI の費用は使い方で急に増える。アカウントごとの予算とアラート（第 21 章）
- 部署ごとに費用を分けたい場合のアカウントとタグ

## チェックリスト

:::details 判断ポイントと結論

- 生成 AI のモデルとリージョンは SCP で許可したものだけにする。
- 研究・検証用と事業用のアカウントを分け、データの共有は組織の中に限る。
- モデルの呼び出しの記録を有効にし、費用のアラートを付ける。

:::

:::details 図・コード・チェックリスト

- 図：データを作るアカウントと使うアカウント、共有の経路
- 表：データ共有の方式の比較
- コード：使ってよいモデルだけを許可する SCP の例、組織の中に限るバケットポリシー
- チェックリスト：生成 AI を新しい部署に開放する前の確認

:::

:::details 参照する一次情報

- Amazon Bedrock ユーザーガイド：モデルへのアクセス、クロスリージョン推論、呼び出しのログ
- Organizations ユーザーガイド：SCP の例
- Lake Formation：クロスアカウントの共有
- AWS のデータペリメーターのガイダンス

:::

:::details 他の章との関係

- 前提：第 9 章（OU）、第 15 章（SCP、データペリメーター）
- 認証は第 6 章と第 12 章、費用は第 21 章、AI エージェントを管理作業に使う話は第 24 章

:::

:::details 確認済みの事実（確認日 2026-12-18）

- Bedrock：基盤モデルの ARN を指定して InvokeModel などを拒否する例は SCP にも使える。InvokeModel を拒否すると Converse なども止まる https://docs.aws.amazon.com/bedrock/latest/userguide/security_iam_id-based-policy-examples.html
- クロスリージョン推論：地理的プロファイルは行き先のリージョンをすべて許可、グローバルプロファイルは aws:RequestedRegion が unspecified の場合を許可する必要がある。有効にしていないリージョンにも送られうる https://docs.aws.amazon.com/bedrock/latest/userguide/cross-region-inference.html
- サービス名：SageMaker Unified Studio、SageMaker AI（旧 Amazon SageMaker）、AWS Quick Sight（AWS Quick の一部） https://aws.amazon.com/sagemaker/ https://aws.amazon.com/quicksight/

:::

:::details 要再確認

- Bedrock でモデルを制限する条件キー（リソース ARN 以外の方法）

:::
