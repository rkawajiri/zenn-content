---
title: "組織の初期構成とルールの自動適用（Control Tower）"
---

この章では、AWS Control Tower が何をしてくれるか、使うかどうかをどう判断するか、使うときに何に気をつけるかを説明します。構築の手順は第 10 章で扱い、この章では判断に必要な仕組みに絞ります。

Organizations だけで組織を整える場合、ログを集めるアカウントの作成、組織全体の CloudTrail と Config の設定、セキュリティ担当のロールの配布、禁止のルールの作成とテスト、新しいアカウントへの初期設定の配布を、すべて自分で作って保守することになります。Control Tower は、これらをまとめて用意し、新しいアカウントにも自動で当てはめる仕組みです。

## Control Tower の機能

Control Tower の主な機能は 4 つです。

| 機能 | 内容 |
|---|---|
| ランディングゾーン | ログ保管用と監査用のアカウント、組織全体の CloudTrail と Config、セキュリティ担当のロールなど、組織の土台をまとめて作る |
| コントロール | 禁止のルールや設定の点検を、OU 単位で有効にする。AWS が用意したものから選ぶ |
| Account Factory | 決めた初期設定のとおりに、新しいアカウントを作る |
| ダッシュボード | OU とアカウントの登録状況、コントロールに違反しているリソースを一覧で見る |

Control Tower 自体は無料です。ただし、Control Tower が有効にする Config、CloudTrail、S3 などの利用料はかかります。特に Config は、記録するリソースの数と変更の回数に応じて課金されるので、費用の中心になります（[料金](https://aws.amazon.com/controltower/pricing/)、2026 年 12 月時点）。費用の見積もり方は第 21 章で扱います。

## Control Tower を使うかどうかの判断基準

この本は、Control Tower を使う前提で書いています。担当者が一人の場合、自分で作って保守するものを減らせる効果が大きいからです。ただし、使わない選択が合う場合もあります。

| 観点 | Control Tower を使う | 使わない（Organizations と Terraform だけ） |
|---|---|---|
| 自分で作って保守する量 | 少ない。土台とコントロールは AWS が用意する | 多い。ログの集約、ロール、禁止のルールをすべて自分で書く |
| 柔軟さ | Control Tower が作ったものは自由に変えられない | すべて自由に決められる |
| 費用 | Config などの利用料がかかる | 有効にするサービスを自分で選べる |
| 更新の手間 | ランディングゾーンの更新を定期的に行う | 自分のコードの保守だけ |
| 向いている場合 | 一人または少人数で、標準的な構成でよい | Terraform に慣れていて、Control Tower の制約と合わない事情がある |

次のどれかに当てはまる場合は、使わない選択も検討します。

- アカウントが数個で、増える予定がない
- すでに Terraform で組織の土台を作り込んでいて、置き換える利点が小さい
- Control Tower のホームリージョン（後から変えられない）や、作られるリソースの構成が、会社の要件と合わない

使わない場合の読み替えは、この章の最後のコラムと、各章の該当する節で書きます。

## ランディングゾーン 4.0 の変更点

ランディングゾーンにはバージョンがあり、2026 年 12 月時点で最新の 4.0 では、次の点が変わりました（[ランディングゾーン 4.0 の主な変更点](https://docs.aws.amazon.com/controltower/latest/userguide/key-changes-lz-v4.html)）。

- Config、CloudTrail、セキュリティ担当のロール、Identity Center、Backup との統合を、それぞれ有効にするか選べるようになった。統合の間には依存関係がある（例えば、Config の統合を外すと、セキュリティ担当のロール、Identity Center、Backup の統合も外す必要がある）。どれを選ぶかは第 10 章で決める
- Security OU の作成を強制しなくなった。統合で使うアカウントは、1 つの親 OU にまとめて置けばよい
- 既存の OU に、コントロールを直接有効にできるようになった
- ドリフト（後述）の通知が、SNS から EventBridge に変わった

Config の統合を外すと、Account Factory、検出のコントロール、OU の登録などが使えなくなります（[Config の統合の有無による違い](https://docs.aws.amazon.com/controltower/latest/userguide/config-integration-feature-comparison.html)、2026 年 12 月時点）。Control Tower を使う利点の多くがなくなるので、この本では Config の統合は有効にします。

古い資料で「ガードレール」と呼ばれているものは、今は「コントロール」と呼ばれています。この本では「コントロール」と書きます。

## コントロールの種類

コントロールには、働き方で 3 つの種類があります（[コントロール](https://docs.aws.amazon.com/controltower/latest/userguide/controls.html)、2026 年 12 月時点）。

| 種類 | 実装 | 働き |
|---|---|---|
| 予防 | SCP、RCP（第 5 章） | 禁止した操作を、そもそもできなくする |
| 検出 | Config ルール | 違反している設定を見つけて知らせる |
| プロアクティブ | CloudFormation フック | CloudFormation で作る前に、設定が規則に合っているかを確かめる |

また、AWS の推奨度で 3 つに区分されています。必須のコントロールは常に有効で、外せません。強く推奨と選択のコントロールは、OU ごとに有効にするかを選べます。

コントロールは OU 単位で有効にします。予防のコントロールは下の階層の OU にも効きますが、検出とプロアクティブのコントロールは自動では引き継がれません（[入れ子の OU](https://docs.aws.amazon.com/controltower/latest/userguide/nested-ous.html)、2026 年 12 月時点）。どのコントロールをどの OU で有効にするかは、第 15 章で扱います。

## 既存の Organization に導入する場合

すでに Organization がある場合も、Control Tower を後から導入できます。ランディングゾーンを作ったあと、既存の OU を Control Tower に登録すると、その中のアカウントが Control Tower の管理下に入ります（[既存の組織への導入](https://docs.aws.amazon.com/controltower/latest/userguide/importing-existing.html)、2026 年 12 月時点）。1 つの OU に入っているアカウントが 1,000 を超えると、まとめて登録できません。

登録すると、各アカウントに `AWSControlTowerExecution` というロールが作られます。このロールは、管理アカウントからそのアカウントを管理者として操作するためのものです。

登録できなかったアカウントは、前提条件を直してから登録し直します。登録の前に確かめることがいくつかあるので、手順と確認項目は第 10 章で扱います。

## 古いランディングゾーンからの更新

前任者が Control Tower を導入していて、ランディングゾーンのバージョンが古い場合は、更新を検討します。更新には注意が必要です。更新に失敗しても前のバージョンには戻らず、状態が不定になる場合があります（[トラブルシューティング](https://docs.aws.amazon.com/controltower/latest/userguide/troubleshooting.html)、2026 年 12 月時点）。

3.3 以前から 4.0 に更新するときは、更新の途中で Config やセキュリティ担当のロールの統合を外さないように、と案内されています。更新の手順と事前の確認は第 22 章で扱います。

## Account Factory

Account Factory は、決めた初期設定のとおりに新しいアカウントを作る機能です。AWS Service Catalog の仕組みの上で動いています（[Account Factory](https://docs.aws.amazon.com/controltower/latest/userguide/account-factory.html)、2026 年 12 月時点）。

Terraform でアカウントを作る仕組みとして、AWS は Account Factory for Terraform（AFT）も提供しています。AFT は、専用のアカウントとパイプラインを別に用意して動かす仕組みで、数十アカウントの規模では準備と保守の負担のほうが大きくなります。この本では、まずコンソールの Account Factory を使います。AFT は、アカウントの作成が頻繁になったときの選択肢として第 17 章で触れます。

## ドリフトの原因と修正

ドリフトは、Control Tower が作ったものや管理しているものを、Control Tower の外から変えたときに起きる状態です（[ドリフト](https://docs.aws.amazon.com/controltower/latest/userguide/drift.html)、2026 年 12 月時点）。ドリフトが起きると、その部分に Control Tower のルールが正しく当たらなくなったり、ランディングゾーンの更新ができなくなったりします。

| ドリフトの原因になる操作 | 直し方 |
|---|---|
| 登録した OU の間で、Organizations の画面からアカウントを移す | アカウントを更新するか、OU を登録し直す |
| Control Tower が作った SCP を、Organizations の画面から変える・外す | OU を登録し直す |
| Security OU など、土台の OU を消す | ランディングゾーンを更新する |
| Control Tower のロール（`AWSControlTowerAdmin` など）を消す | ランディングゾーンを更新する |
| Organizations で Control Tower の信頼されたアクセスを無効にする | ランディングゾーンをリセットする |

一方で、登録した OU の名前を変える、土台以外の OU を消す、アカウントのメールアドレスを変える、といった操作はドリフトになりません（[ガバナンスのドリフト](https://docs.aws.amazon.com/controltower/latest/userguide/governance-drift.html)、2026 年 12 月時点）。

ドリフトを避けるには、Control Tower が作ったもの（名前に `aws-controltower` や `AWSControlTower` が付くリソース、Control Tower が付けた SCP）は触らず、アカウントの OU 間の移動も Control Tower から行います。Terraform で組織を管理するときに、どこまでを Terraform で扱い、どこからを Control Tower に任せるかは、第 11 章で決めます。

## Terraform でコントロールを有効にする

コントロールは、Terraform の `aws_controltower_control` で有効にできます。`control_identifier` には、Control Catalog で調べたコントロールの ARN を、`target_identifier` には OU の ARN を指定します。

```hcl
resource "aws_controltower_control" "example" {
  control_identifier = "arn:aws:controlcatalog:::control/<コントロールの ID>"
  target_identifier  = aws_organizations_organizational_unit.workloads.arn
}
```

この本で自分で有効にするコントロールは、リージョンの拒否（第 15 章）が中心です。強く推奨と選択のコントロールは、一覧を見て、自社の SCP と重ならないものから少しずつ足します。Terraform を動かす環境は第 11 章で扱います。

## Control Tower を使わない場合（コラム）

Control Tower を使わない場合は、Control Tower が用意するものを自分で作ります。主に次のものです。

| Control Tower が用意するもの | 自分で作る方法 | 扱う章 |
|---|---|---|
| ログ保管用・監査用のアカウント | Organizations でアカウントを作る | 第 10 章 |
| 組織全体の CloudTrail | 組織の証跡を作る | 第 10 章 |
| 組織全体の Config | Config の委任管理者と、各アカウントの記録の設定 | 第 10 章、第 13 章 |
| 予防のコントロール | SCP と RCP を自分で書く | 第 15 章 |
| 検出のコントロール | Security Hub CSPM の標準や Config ルールで代わりにする | 第 13 章 |
| 新しいアカウントの初期設定 | CloudFormation StackSets の自動デプロイ | 第 11 章、第 17 章 |

量は多いですが、どれも Organizations と Terraform で作れます。

## チェックリスト

- [ ] Control Tower を使うかどうかを決め、理由を記録した（第 8 章の決定事項の記録）
- [ ] 使う場合、Config の統合を有効にする前提で進めている
- [ ] 既存の Control Tower がある場合、ランディングゾーンのバージョンを確認した
- [ ] Control Tower が作ったものを、Control Tower の外から変えないことを、関係者と共有した

次の第 8 章では、組織を作り始める前に決めておくこと（契約の形、管理アカウントの守り方、体制など）を扱います。
