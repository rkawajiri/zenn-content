---
title: "検出と対応"
---

この章では、組織全体で脅威と設定の問題を検出し、重要なものだけが担当者に届くようにします。検出のサービスを組織全体で有効にする方法、組織全体のログの探し方、通知の経路、よくある事故の初動の手順を扱います。

第 2 章では、アカウントごとに GuardDuty や Security Hub CSPM を有効にし、問題に気付ける状態を作りました。この章では、それを組織全体に広げ、新しいアカウントにも自動で適用されるようにします。あわせて、事故が起きたときに最初の 30 分で何をするかを、事前に書いておきます。

一人で担当していると、すべての検出結果に目を通すことはできません。この章では、見る対象を絞り、絞ったものは必ず見る形にします。

## 検出の仕組みの全体

```mermaid
flowchart LR
  GD["GuardDuty（脅威の検出）"] --> SH["Security Hub CSPM（集約）"]
  CF["Config（設定の記録）"] --> SH
  AA["IAM Access Analyzer（外部への公開）"] --> SH
  IN["Inspector（脆弱性）"] --> SH
  SH --> EB["EventBridge"]
  GD --> EB
  EB --> N["通知（メール、チャット）"]
```

| サービス | 検出するもの |
|---|---|
| GuardDuty | 不審な API の呼び出し、外部からの攻撃、マルウェアなど、脅威の兆候 |
| Security Hub CSPM | 公開されたバケットや MFA のないルートユーザーなど、設定の問題。ほかのサービスの検出結果も集める |
| Config | リソースの設定とその変更の記録。Security Hub CSPM の点検の材料になる |
| IAM Access Analyzer | 組織の外から使えるようになっているリソース |
| Inspector | EC2、コンテナイメージ、Lambda の脆弱性 |

2025 年 12 月に、新しい AWS Security Hub が提供されました。新しい Security Hub は、GuardDuty、Inspector、Security Hub CSPM の結果を関連付けて、優先度の高い問題を示すサービスです。以前からある Security Hub は Security Hub CSPM という名前になり、別の製品として併用できます（[Security Hub のよくある質問](https://aws.amazon.com/security-hub/faqs/)、2026 年 12 月時点）。

この本では、Security Hub CSPM で設定の問題を見つけ、新しい Security Hub の基本機能（追加の料金なし）で全体を見る形を勧めます。新しい Security Hub の有料の Essentials プランは、検出結果が多くなり、優先順位付けに手が回らなくなってから検討します。

## 組織全体で有効にする

各サービスは、第 10 章で委任管理者にした Security Tooling から、組織全体で有効にします。新しいアカウントで自動的に有効にする方法は、サービスごとに違います。

| サービス | 組織全体での有効化 | 新しいアカウント |
|---|---|---|
| GuardDuty | 委任管理者から、メンバーの自動有効化を設定する。リージョンごとに設定する | 自動有効化を「すべてのアカウント（ALL）」か「新しいアカウント（NEW）」にすると、組織に加わったアカウントで有効になる |
| Security Hub CSPM | 組織のポリシー（Security Hub のポリシー）を OU に付ける | ポリシーを付けた OU に加わったアカウントは、ポリシーを引き継ぐ |
| Inspector | 組織のポリシーを使うと、組織のアカウントで複数のリージョンにまとめて有効にできる | ポリシーを付けた OU に加わったアカウントで有効になる |
| Config | Control Tower の Config の統合が、登録したアカウントで記録を有効にする | Account Factory で作ったアカウントでは、最初から有効 |
| IAM Access Analyzer | 委任管理者で、組織を対象にした分析を作る。リージョンごとに作る | 分析の対象は組織。アカウントを足した後に、そのアカウントのリソースが結果に出ることを確かめる |

Security Hub CSPM の組織での設定には、以前は「中央設定」という方法が使われていました。2026 年 12 月時点では中央設定は旧来の機能という扱いになり、組織のポリシーを使う方法が勧められています（[ポリシーによる組織の管理](https://docs.aws.amazon.com/securityhub/latest/userguide/accounts-orgs-policies.html)、2026 年 12 月時点）。2 つの方法は同時には使えません。これから設定する場合は、組織のポリシーを使います。

GuardDuty はリージョンごとのサービスで、委任管理者もリージョンごとに設定します。第 2 章では全リージョンで有効にしましたが、組織に移った後は、使うリージョンのすべてで同じ設定を繰り返します。使わないリージョンを第 15 章で禁止するまでは、全リージョンで有効にしたままにします（[GuardDuty の設定](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_settingup.html)、2026 年 12 月時点）。使わないリージョンは、第 15 章でリージョンごと使えないようにします。

### Terraform での例

GuardDuty の委任管理者の登録と、自動有効化の設定の例です。委任管理者の登録は管理アカウントで、自動有効化の設定は委任管理者のアカウントで行います。

```hcl
# 管理アカウントで実行する
resource "aws_guardduty_organization_admin_account" "this" {
  admin_account_id = "444444444444" # Security Tooling
}

# Security Tooling（委任管理者）で実行する
resource "aws_guardduty_detector" "this" {
  enable = true
}

resource "aws_guardduty_organization_configuration" "this" {
  detector_id                      = aws_guardduty_detector.this.id
  auto_enable_organization_members = "ALL"
}
```

2 つのアカウントにまたがるため、第 11 章のように、プロバイダを 2 つ用意してそれぞれのロールを引き受けます。リージョンごとの設定は、リージョンを変えたプロバイダで同じリソースを作ります。

### 費用の見積もり

検出のサービスの料金は、サービスごとに決まり方が違います。料金のページで、自分の使い方に当てはめて確かめます。GuardDuty は、アカウントとリージョンごとに、初めて有効にしたときから 30 日間の無料期間があります（[GuardDuty の料金](https://aws.amazon.com/guardduty/pricing/)、2026 年 12 月時点）。無料期間中も、コンソールで無料期間が終わった後の費用の見積もりを確認できるため、それをもとに予算を見積もります。費用の抑え方は第 21 章で扱います。

## 組織全体のログを使う

事故の調査では、「いつ、誰が、どのアカウントで、何をしたか」を CloudTrail のログで確かめます。第 10 章で作った組織の証跡のログは、Log Archive のバケットに集まっています。

このログを検索するには、Amazon Athena を使います。Athena は、S3 に置いたログを SQL で検索するサービスで、検索で読み込んだデータの量に応じて料金がかかります。日付やアカウントで区切って検索すると、読み込む量を減らせます。

CloudTrail Lake という、CloudTrail のログを SQL で検索する専用の機能もありますが、2026 年 5 月 31 日以降は新しい利用者の受け付けを止めています（[CloudTrail Lake](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-lake.html)、2026 年 12 月時点）。これから始める場合は、Athena を使います。

Athena で検索するアカウントは Log Archive にします。ランディングゾーン 4.0 では、Control Tower が管理するログのバケットの変更を禁止する必須のコントロールがあるため、バケットのポリシーを変えて別のアカウントから読ませる形は取りません（[必須のコントロール](https://docs.aws.amazon.com/controltower/latest/userguide/mandatory-controls.html)、2026 年 12 月時点）。Log Archive に検索用のロールを作り、調査のときだけそのロールで入ります。検索用のテーブルの作り方は、[Athena のドキュメントの CloudTrail のログの検索](https://docs.aws.amazon.com/athena/latest/ug/cloudtrail-logs.html)を参照してください。

## 通知の経路

### 重要度で分ける

検出結果は、重要度で分けて通知先を変えます。

| 重要度 | 例 | 通知先 | 見るタイミング |
|---|---|---|---|
| すぐに見る | GuardDuty の High と Critical、緊急用のアクセスの利用（第 12 章）、ルートユーザーのログイン | メールとチャット | 届いたらすぐ |
| まとめて見る | Security Hub CSPM の CRITICAL と HIGH、GuardDuty の Medium | チャット | 週に 1 回 |
| 一覧で見る | それ以外 | 通知しない | 月に 1 回、ダッシュボードで |

GuardDuty の重要度は 1.0〜10.0 の数値で、Low は 1.0〜3.9、Medium は 4.0〜6.9、High は 7.0〜8.9、Critical は 9.0〜10.0 です（[GuardDuty の重要度](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_findings-severity.html)、2026 年 12 月時点）。

### EventBridge から通知する

GuardDuty と Security Hub CSPM は、検出結果を EventBridge に送ります。委任管理者のアカウントの EventBridge には、メンバーアカウントの検出結果も届きます。そのため、通知のルールは Security Tooling に作れば足ります。

GuardDuty の High 以上を通知するルールの例です。

```hcl
resource "aws_cloudwatch_event_rule" "guardduty_high" {
  name = "guardduty-high-and-critical"

  event_pattern = jsonencode({
    "source"      = ["aws.guardduty"]
    "detail-type" = ["GuardDuty Finding"]
    "detail" = {
      "severity" = [{ "numeric" = [">=", 7] }]
    }
  })
}

resource "aws_cloudwatch_event_target" "guardduty_high" {
  rule = aws_cloudwatch_event_rule.guardduty_high.name
  arn  = aws_sns_topic.security_urgent.arn
}
```

GuardDuty はリージョンごとのサービスなので、このルールも使うリージョンのそれぞれに作ります。Security Hub CSPM は、検出結果が新しく入ったときと更新されたときに「Security Hub Findings - Imported」というイベントを送ります。

チャットへの通知は、SNS のトピックから、Amazon Q Developer in chat applications（旧 AWS Chatbot）を使って Slack や Microsoft Teams に送れます。

### 通知を減らす

通知が多すぎると、本当に重要なものを見落とします。通知が多いと感じたら、次の順に減らします。

1. 自社の環境では問題にならない点検項目は、Security Hub CSPM でその項目（コントロール）を無効にする。AWS も、ある項目の検出結果を出したくない場合は、後述の自動化ルールではなく、項目自体を無効にすることを勧めている
2. 特定のリソースだけ例外にしたい場合は、Security Hub CSPM の自動化ルールで、条件に合う検出結果を「抑制（SUPPRESSED）」にする。自動化ルールは委任管理者のアカウントでだけ作れ、作ったリージョンでだけ効く（[自動化ルール](https://docs.aws.amazon.com/securityhub/latest/userguide/automation-rules.html)、2026 年 12 月時点）
3. GuardDuty で、問題のないと分かっている検出結果（社内の脆弱性診断のツールからの通信など）は、抑制ルールで自動的にアーカイブする。アーカイブされた検出結果は EventBridge に送られない

無効にした項目と抑制した理由は、Terraform のコードのコメントか、第 8 章の決定事項の記録に残します。

## 初動の手順

事故が起きてから手順を考えると、時間がかかり、証拠を消してしまうこともあります。よくある事故については、最初の 30 分でやることを事前に書いておきます。次の手順は、この本が勧める初動の例です。自社の連絡先や体制に合わせて書き換えて使います。

### アクセスキーの漏洩

GitHub などにアクセスキーを公開してしまった場合や、GuardDuty が漏洩の可能性を検出した場合の手順です。

1. 漏れたキーを無効にする（削除はまだしない。調査で使うため）
2. 同じ IAM ユーザーに、ほかのキーやコンソールのパスワードがあれば、それも止める
3. CloudTrail で、そのキーが使われた操作を検索する。キーの ID（`AKIA` で始まる値）で絞る
4. そのキーで作られたリソース（EC2 のインスタンス、IAM のユーザーやロール、Lambda の関数など）を洗い出し、止める
5. AWS サポートから連絡が来ていれば、その指示に従う。来ていなくても、不正な利用があればサポートに連絡する
6. 調査が終わってから、キーを削除する。IAM ユーザーそのものを廃止できないかも検討する（第 14 章）

AWS は、公開されたアクセスキーを見つけると、その IAM ユーザーに `AWSCompromisedKeyQuarantineV3` という管理ポリシーを自動で付けることがあります。このポリシーは、IAM ユーザーやキーの作成、EC2 インスタンスの起動、生成 AI のモデルの呼び出しなど、攻撃者がよく使う操作を拒否します。AWS はこのポリシーを外さず、サポートのケースの指示に従うよう案内しています（[AWSCompromisedKeyQuarantineV3](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AWSCompromisedKeyQuarantineV3.html)、2026 年 12 月時点）。

### 不審な API の呼び出し、見慣れないリージョンでの操作

GuardDuty の検出結果や、使っていないリージョンでのリソースの作成に気付いた場合の手順です。

1. 検出結果から、操作したプリンシパル（ユーザーやロール）と、アカウント、リージョンを確かめる
2. 正当な作業かどうかを、本人やチームに確認する
3. 正当でなければ、そのプリンシパルの権限を止める。ロールなら、セッションの取り消し（その時点より前に発行された認証情報を無効にする）を使う。Identity Center のユーザーなら、IdP でユーザーを止め、Identity Center でセッションを取り消す
4. 作られたリソースを洗い出し、止める
5. 同じプリンシパルによるほかの操作を、CloudTrail で検索する

使っていないリージョンでの操作は、第 15 章でリージョンを制限すると、そもそも起きにくくなります。

### 想定外の請求

予算のアラート（第 2 章）やコストの異常検出で、想定外の費用に気付いた場合の手順です。

1. Cost Explorer で、費用が増えたアカウント、サービス、リージョンを確かめる
2. そのリソースが正当なものかを確かめる。見覚えのない大きなインスタンスや、使っていないリージョンのリソースは、認証情報の漏洩を疑う
3. 漏洩が疑われる場合は、上の 2 つの手順に進む
4. 正当なリソースでも、止めてよいものは止める
5. 不正な利用による請求は、AWS サポートに相談する

### 手順書に書いておくこと

どの事故でも、次の 4 つを手順書に書いておきます。

| 項目 | 書くこと |
|---|---|
| 最初の 30 分でやること | 上の手順のうち、自社の環境での具体的な操作 |
| 止め方 | キーの無効化、ロールのセッションの取り消し、IdP でのユーザーの停止の手順 |
| 証拠の残し方 | CloudTrail の検索結果の保存先。調査が終わるまでリソースやキーを削除しない |
| 誰に連絡するか | 上司、IdP の管理者、AWS サポート、契約しているパートナーや MSP |

## 一人で対応できない時間帯

一人で担当していると、夜間や休日、休暇中に検出された問題に、すぐ対応できないことがあります。

- すぐに見る通知の数を絞り、届いたら確実に見られる量にする
- 夜間や休日の対応を外部（MSP）に任せるかどうかは、第 8 章で決めた範囲に従う
- 不在の間の連絡先と、緊急用のアクセスを持つもう一人（第 12 章）を決めておく
- 第 15 章の予防のルールで、起きてはいけない事故そのものを減らす

一人で担当することの全体的な対策は、第 23 章で扱います。

## 定期的に見るもの

通知とは別に、定期的に次のものを見ます。手順と間隔は第 22 章で定期作業としてまとめます。

- Security Hub CSPM の点検の結果で、CRITICAL と HIGH が増えていないか（週に 1 回）
- IAM Access Analyzer の、組織の外に公開されているリソースの一覧（月に 1 回）
- 抑制ルールと無効にした項目が、今も妥当か（四半期に 1 回）
- 初動の手順書の連絡先が、今も正しいか（四半期に 1 回）

## チェックリスト

### 有効化

- [ ] GuardDuty を、使うすべてのリージョンで、組織のメンバーに自動で有効にした
- [ ] Security Hub CSPM を、組織のポリシーで組織全体に有効にした
- [ ] IAM Access Analyzer の組織を対象にした分析を作った
- [ ] 新しい Security Hub の基本機能を有効にした
- [ ] Log Archive のログを Athena で検索できるようにした

### 通知と手順

- [ ] 重要度ごとの通知先を決め、EventBridge のルールを作った
- [ ] テスト用の検出結果を出して、通知が届くことを確かめた
- [ ] アクセスキーの漏洩、不審な API、想定外の請求の初動の手順書を作った
- [ ] 夜間・休日・不在のときの連絡先を決めた

次の第 14 章では、既存のアカウントと IAM ユーザーを、ここまでで作った組織に移していきます。
