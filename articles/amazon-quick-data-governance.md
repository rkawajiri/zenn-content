---
title: "Amazon Quick 導入時のデータガバナンス：スペースに入れたファイルをどう管理するか"
emoji: "🗂️"
type: "tech"
topics: ["aws", "amazonquick", "governance", "security", "cloudwatch"]
published: false
---

Amazon Quick を全社に展開するとき、いちばん悩ましいのが「スペースにアップロードされたファイル」の扱いです。この記事では、ファイルが誰に届くかを管理できる状態を保つための設計を、予防・共有の制御・検知の三層に分けて整理します。

:::message
この記事は 2026 年 12 月時点の情報をもとにしています。Quick は更新が速いので、設定項目や API の仕様は公式ドキュメントで確認してください。「要検証」と書いた箇所は、公式情報で裏が取れておらず、実機での確認が必要な点です。
:::

## 結論

- 社内文書は、S3 や SharePoint など **ACL を持てるナレッジベースに寄せる**。ナレッジベースの作成は管理者に限る。
- スペースへのアップロードは機能として禁止できないので、**容量上限（limit profile）と DLP で予防する**。
- スペースとエージェントの共有は、**カスタム権限で禁止するか、承認ワークフローを通す**。
- ただし承認は「誰に共有するか」の関門で、承認後に足された中身は審査されない。そこで **`DescribeSpace` の前日比較と vended logs で検知する**。

## なぜスペースのファイルが問題になるのか

Quick にデータが入る入口は、大きく 3 つあります。

| 入口 | アクセス制御 |
|---|---|
| ナレッジベース（S3、SharePoint など） | 元の場所の ACL を同期し、質問のたびにユーザーごとに照合できる |
| スペースへのアップロード | スペースの共有リスト（オーナー／閲覧者）で決まる |
| チャットへの添付 | その会話の中だけで使われる |

問題はスペースです。スペースにアップロードしたファイルは、**元の場所（SharePoint など）の権限から切り離されたコピー**になります。以後、誰が読めるかはスペースの共有リストで決まります。

- 閲覧者（viewer）も、アップロードされたファイルをダウンロードできる。
- オーナーは別の人を共同オーナー（co-owner）にでき、共同オーナーも共有を広げられる。

つまり、元の SharePoint では限られた人しか見られなかったファイルでも、スペースに入れた瞬間に、スペースの共有リストという別の管理下に移ります。共有リストは各オーナーの判断で変わるので、放っておくと「このファイルは今、誰が読めるのか」に答えられなくなります。

なお、エージェントを共有しても、エージェントが使うスペースは自動では共有されません。共有された人が見られるのは、その人自身に権限があるリソースだけです。「エージェント経由で漏れる」のではなく、「スペースの共有リストが元の権限と切り離されている」ことが本質です。

## 方針：ACL を持てるナレッジベースに寄せる

社内文書を Quick で使いたいなら、まずはナレッジベースに寄せます。ナレッジベースなら、元の場所の権限がそのまま効きます。

- **SharePoint：** サイト、ライブラリ、ファイル単位の権限を同期のたびに取り込み、質問のたびにユーザーの権限を照合します。Purview は不要です。
- **S3：** 文書やフォルダ単位で ACL を定義できます。ACL のない文書は取り込まれません。

### ナレッジベースの落とし穴

ACL を有効にしても、次の点に注意が必要です。

- **迂回：** 同じ S3 バケットに、ACL を無効にしたナレッジベースを別の人が作ると、文書単位の制御が丸ごと迂回されます。
- **反映の遅れ：** 元の場所で権限を変えても、Quick に反映されるのはナレッジベースの再同期の後です（手動同期か、毎日の自動更新）。
- **名前空間：** ACL はナレッジベース作成者の名前空間で解決されます。
- **S3 の ACL は元に戻せない：** 一度有効にすると無効にできないとされています（要検証）。

### 対策：ナレッジベースの作成を管理者に限る

- **カスタム権限：** 権限プロファイルの「Knowledge Base」項目で、ナレッジベースの作成と更新を制限できます。この制限を一般ユーザーのロール（Author、Reader）に割り当て、管理者には割り当てません。
- **IAM のポリシー割り当て：** ナレッジベースに使える S3 バケットを絞ります。迂回への対策です。

### 補足：S3 なら Amazon Macie も併用できる

S3 をナレッジベースにする場合、Amazon Macie でバケットの中身を検査できます。

- **機密データの検出：** 個人情報や認証情報などを含むファイルを見つけます。広い範囲に ACL を付けたフォルダに機密データが紛れていないかの確認に使えます。社内独自の機密区分（プロジェクトコードなど）は、カスタムデータ識別子で定義します。
- **通知：** 検出結果は EventBridge に流れるので、後述の検知の仕組みと同じ通知先にまとめられます。
- **限界：** Macie が見るのは S3 だけです。スペースへのアップロードやチャットへの添付は Quick の内部に保存されるので、対象外です。また、検出するのはデータの種類で、ACL が適切かどうかまでは判断しません。

## スペース機能ごと止めるのは現実的ではない

カスタム権限で、アカウント全体のスペース機能を無効にすることはできます。ただ、スペースは Quick を使う理由の中心です。止めると利用者が個人の生成 AI ツールに流れ、かえってデータの行き先が見えなくなります。

一方で、**ファイルのアップロードだけを禁止する設定はありません**。そこで、アップロード自体は残したまま、予防・共有の制御・検知を重ねます。

## 予防①：limit profile で容量を絞る

limit profile では、ユーザーごとのインデックス容量とエージェント利用時間の上限を決め、ユーザー・ロール・アカウント全体（新しくグループにも対応）に割り当てられます。容量の上限に達すると、**新しいアップロードとナレッジベースの取り込みがブロック**されます。既存の中身は消えません。

- 一般ユーザーには小さい上限を割り当てる。
- ナレッジベースを作る管理者には十分な容量を割り当てる（取り込みも止まるため）。

これで、スペースは使えるのに大量のファイルは入れられない状態にできます。

:::message alert
**要検証：** 上限に 0 を設定できるか、ナレッジベースの使用量が作成者の分として数えられるか、上限に達した状態でスペースへのアップロードが確実に失敗するか。
:::

## 予防②：DLP で機密ファイルの持ち込みを止める（Purview 利用組織向け）

2026 年 8 月から、Microsoft Purview と連携した DLP が使えます。Purview の秘密度ラベルごとに、ブロック・警告・許可を割り当てます。対象はチャット、スペース、ナレッジベースで、スペースではアップロードの時点で判定されます。

- **ラベルのないファイル：** 既定のアクションを設定できます。設定後に作られたラベルにも適用されます。
- **Purview に接続できないとき：** アップロードを止める設定（fail-closed）を選べます。
- **判定結果：** `DLP_LOGS` として出力されます。

DLP はファイルごとに判定するので、承認済みのスペースに後からファイルを足しても効きます。ただし前提として、社内ファイルに秘密度ラベルを付ける運用が回っている必要があります。DLP のためだけに Purview を導入するのは重いので、ラベル運用がない組織は、容量上限と検知で対応するのが現実的です。

## 共有の制御：禁止か承認か

### カスタム権限で共有を禁止する

カスタム権限には、資産の種類ごとの共有禁止項目があります。「Share spaces」「Share chat agents」「Share all knowledge bases」などです。作成と利用はそのままで、共有だけを止められます。

注意点として、共有の禁止はそれ以降の共有を止めるだけで、**すでに共有済みのものは取り消されません**。導入前に設定するのが理想です。

### 承認ワークフローを通す

禁止までしたくない場合は、承認ワークフローを使います。スペース、ナレッジベース、チャットエージェントを共有するとき、承認者グループの承認を必須にできます。

- 新しい人への共有だけでなく、閲覧者からオーナーへの権限の引き上げも承認の対象です。
- エージェントは、使っているナレッジベース、コネクタ、スペースとまとめて一括で承認できます。
- 申請、承認、却下、取り消しは CloudTrail に記録されます。
- 承認者グループには、承認後も閲覧者としてのアクセスが残ります。

### 承認は「中身の関門」ではない

ここが落とし穴です。承認ワークフローが審査するのは「誰に共有するか」です。**承認された後にスペースへ足されたファイルは審査されません**（要検証：Quick Flows には変更時に再承認を求める仕様がありますが、スペースについての記載は見つかりませんでした）。

承認時には無害だったスペースに、後から機密ファイルが足されると、承認済みの共有先全員に届きます。だから、予防（容量上限と DLP）と検知を組み合わせる必要があります。

## 検知①：スペースの中身と共有先を毎日比較する

スペースに足されたファイルの一覧を返す API はありません。`ListSpaceResources` が返すのは紐付けた資産（ナレッジベース、ダッシュボード、データセットなど）だけです。

ただし `ListSpaces` と `DescribeSpace` は、次の情報を返します。

| 項目 | 内容 |
|---|---|
| `consumedSourceDocCount` | スペース内の文書数 |
| `consumedSourceSize` | スペースの容量 |
| `Contributors` | 投稿者ごとのユーザー名、`rawFileSizeBytes`、全体に占める割合 |
| `updatedAt` | 最終更新日時 |

これを使って、1 日 1 回 Lambda で前日分と比べます。

1. `ListSpaces` でスペースを列挙する。
2. スペースごとに `DescribeSpace`（投稿者）と `DescribeSpacePermissions`（共有先）を呼ぶ。
3. 前日分と比べて、次の場合にアラートを出す。
   - 文書数か容量が増えた。
   - 投稿者が増えた、または誰かの投稿量が増えた。
   - 共有先が増えた、または広がった（グループや名前空間全体への共有など）。

リスクは「**共有範囲 × 中身の増加**」で判定します。共有先が広いスペースに文書が増えたら優先度を高く、オーナー 1 人だけのスペースなら記録のみ、といった扱いです。

```python
import boto3

qs = boto3.client("quicksight")
ACCOUNT_ID = "123456789012"

def list_spaces():
    # ListSpaces には SDK の paginator がないので NextToken で回す
    kwargs = {"AwsAccountId": ACCOUNT_ID}
    while True:
        page = qs.list_spaces(**kwargs)
        yield from page.get("SpaceSummaries", [])
        if not page.get("NextToken"):
            break
        kwargs["NextToken"] = page["NextToken"]

def snapshot():
    result = {}
    for s in list_spaces():
        space_id = s["spaceId"]
        d = qs.describe_space(AwsAccountId=ACCOUNT_ID, SpaceId=space_id)
        p = qs.describe_space_permissions(AwsAccountId=ACCOUNT_ID, SpaceId=space_id)
        result[space_id] = {
            "name": s.get("name"),
            "doc_count": s.get("consumedSourceDocCount", 0),
            "size": s.get("consumedSourceSize", 0),
            "updated_at": str(s.get("updatedAt")),
            "contributors": {c["userName"]: c["rawFileSizeBytes"] for c in d.get("Contributors", [])},
            "principals": sorted(
                f'{x["Principal"]}:{",".join(sorted(x["Actions"]))}' for x in p.get("Permissions", [])
            ),
        }
    return result
```

前日分のスナップショットを S3 か DynamoDB に置いておき、差分があれば SNS や Slack に通知します。文書数・容量・更新日時は `ListSpaces` の一覧に含まれるので、`DescribeSpace` は投稿者（`Contributors`）を取るためだけに呼んでいます。項目名は AWS SDK（botocore）の API 定義で確認していますが、実際の値の入り方は実機の応答で確かめてください。

この方式の限界も押さえておきます。

- **ファイル名と中身は分からない：** 検知したら、担当者がスペースの画面で中身を確認する運用になります。
- **リアルタイムではない：** 最大 1 日分の遅れが出ます。
- **入れ替えは見逃す：** 同じ日に 1 件消して 1 件足すと、件数が変わりません。容量の変化と `updatedAt` もあわせて見ると、ある程度は補えます。

## 検知②：vended logs を CloudWatch Logs で監視する

Quick は、次のログを CloudWatch Logs、S3、Firehose に送れます。初期状態では何も送られません。

| logType | 中身 | ガバナンスでの使い道 |
|---|---|---|
| `CHAT_LOGS` | チャットのやりとり | チャットへの添付（`file_attachment`）、回答の根拠（`cited_resource`）、使われたエージェント（`agent_id`） |
| `DLP_LOGS` | DLP の判定結果（`policy_action` など） | ブロックや警告の検知 |
| `INDEX_USAGE_LOGS` | 入口ごとのインデックス使用量 | スペースへのアップロードを容量の増加として捉える（要検証） |
| `AGENT_METADATA_LOGS` | エージェントの作成・更新・削除 | 新しいエージェントの把握 |
| `KB_FILE_SYNC_LOGS` | ナレッジベースの同期状況（文書単位） | 取り込まれた文書の棚卸し、失敗の検知 |
| `AGENT_HOURS_LOGS` | エージェント利用時間 | コストの把握 |
| `FEEDBACK_LOGS` | 回答への評価 | 品質改善 |

`file_attachment` に記録されるのは、チャットに添付したファイルの名前と種類だけで、中身は含まれません。また、`CHAT_LOGS` の会話本文（`user_message`、`system_text_message`）は、出力するかどうかを選べます。監視が目的なら本文はなくても足ります。

ログはリージョンごとに設定が必要で、**設定前の分は遡れません**。導入初日から、Quick を使う全リージョンで出しておきます。

### ログの送信設定

```bash
REGION=ap-northeast-1
ACCT=123456789012
QUICK_ARN=arn:aws:quicksight:${REGION}:${ACCT}:account/${ACCT}

aws logs create-log-group --log-group-name /quick/governance --kms-key-id <KMSキーARN>
aws logs put-retention-policy --log-group-name /quick/governance --retention-in-days 400

aws logs put-delivery-destination --name quick-governance-cwl \
  --delivery-destination-configuration \
  destinationResourceArn=arn:aws:logs:${REGION}:${ACCT}:log-group:/quick/governance

for t in CHAT_LOGS DLP_LOGS INDEX_USAGE_LOGS AGENT_METADATA_LOGS KB_FILE_SYNC_LOGS; do
  aws logs put-delivery-source --name quick-${t,,} \
    --resource-arn ${QUICK_ARN} --log-type ${t}
  aws logs create-delivery --delivery-source-name quick-${t,,} \
    --delivery-destination-arn arn:aws:logs:${REGION}:${ACCT}:delivery-destination:quick-governance-cwl
done
```

実行する人には `quicksight:AllowVendedLogDeliveryForResource` の権限が必要です。

### 件数の異常はメトリクスフィルタとアラームで

:::message
以下のフィルタは、ログの JSON 構造（`file_attachment` が配列かどうかなど）を実機で確認したうえで合わせ込んでください。
:::

```bash
aws logs put-metric-filter --log-group-name /quick/governance \
  --filter-name dlp-block \
  --filter-pattern '{ $.logType = "DLP_LOGS" && $.policy_action = "BLOCK" }' \
  --metric-transformations metricName=DlpBlock,metricNamespace=Quick/Governance,metricValue=1,defaultValue=0

aws cloudwatch put-metric-alarm --alarm-name quick-dlp-block \
  --namespace Quick/Governance --metric-name DlpBlock \
  --statistic Sum --period 3600 --evaluation-periods 1 --threshold 5 \
  --comparison-operator GreaterThanOrEqualToThreshold \
  --treat-missing-data notBreaching --alarm-actions <SNSトピックARN>
```

### 誰が何をしたかはサブスクリプションフィルタで

アラームでは件数しか分かりません。ユーザーやファイル名を通知するには、サブスクリプションフィルタで Lambda に流します。

```bash
aws logs put-subscription-filter --log-group-name /quick/governance \
  --filter-name quick-notify \
  --filter-pattern '{ ($.logType = "CHAT_LOGS" && $.file_attachment[0] = *) || ($.logType = "DLP_LOGS") }' \
  --destination-arn <LambdaのARN>
```

Lambda では `user_arn`、`file_attachment`、`agent_id`、`user_selected_resources`、`policy_action` を取り出して通知します。添付先が個人のチャットか、共有エージェントかで危険度が違うので、`agent_id` で区別します。

### 定期レポートは Logs Insights で

```
fields @timestamp, user_arn, agent_id, file_attachment
| filter logType = "CHAT_LOGS" and ispresent(file_attachment)
| sort @timestamp desc
```

```
fields source_type, source_name, consumed_source_size, user_arn
| filter logType = "INDEX_USAGE_LOGS"
| stats latest(consumed_source_size) as size by source_type, source_name, user_arn
| sort size desc
```

## 全体像

| 層 | 対象 | 手段 |
|---|---|---|
| 方針 | 社内文書 | ACL 付きナレッジベース（作成は管理者のみ、IAM でバケットを制限） |
| 検知 | ナレッジベースの元の S3 バケット | Macie の機密データ検出 |
| 予防 | アップロードの量 | limit profile の容量上限 |
| 予防 | 機密ファイル | DLP（Purview のラベル、ラベルなしの既定アクション、fail-closed） |
| 共有の制御 | スペース・エージェントの共有先 | カスタム権限で禁止、または承認ワークフロー |
| 検知 | スペースの中身と共有先の変化 | `DescribeSpace` と `DescribeSpacePermissions` の前日比較 |
| 検知 | 添付・DLP 判定・エージェントの変化 | vended logs と CloudWatch Logs |
| 検知 | 共有の申請・承認 | CloudTrail と EventBridge |

## 運用で決めておくこと

- **検知した後の対応：** 通知を受けた担当者が本人に確認し、必要ならスペースの共有を外すかファイルを削除する。結論を記録する。
- **ログの扱い：** 会話本文を残すなら、ロググループの閲覧権限を絞り、データ保護ポリシーで個人情報をマスクする。プライバシーや従業員モニタリングの社内規程も確認する。
- **既存の共有の棚卸し：** 共有の禁止や承認は遡って効かないので、導入時点の共有状態を一度確認する。
- **ダウンロードとエクスポート：** 共有の制御とは別に、カスタム権限で CSV、Excel、PDF のエクスポートや印刷を制限できる。

## 実機で確認すること

- limit profile の容量上限を 0 や極小にできるか。そのときスペースへのアップロードが失敗するか。
- ナレッジベースの使用量が、作成者の分として数えられるか。
- 承認済みのスペースにファイルを足したとき、再承認が求められないか。
- 承認ワークフローが、共同オーナーの追加にも効くか。
- スペースへのアップロードが `INDEX_USAGE_LOGS` にどう出るか（`source_type` の値など）。
- `CHAT_LOGS` の `file_attachment` の JSON 構造。

## 参考

- [Organize, collaborate, and share resources with spaces in Amazon Quick](https://docs.aws.amazon.com/quick/latest/userguide/working-with-spaces.html)
- [Managing a space](https://docs.aws.amazon.com/quick/latest/userguide/managing-spaces.html)
- [Share and manage agents](https://docs.aws.amazon.com/quick/latest/userguide/share-manage-agents.html)
- [Best practices for managing ACLs in knowledge bases](https://docs.aws.amazon.com/quick/latest/userguide/acl-best-practices-kb.html)
- [Restrict access to sensitive documents in your Amazon Quick knowledge bases for Amazon S3](https://aws.amazon.com/blogs/machine-learning/restrict-access-to-sensitive-documents-in-your-amazon-quick-knowledge-bases-for-amazon-s3/)
- [Amazon Quick now supports document-level access controls for SharePoint knowledge bases](https://aws.amazon.com/about-aws/whats-new/2026/04/quick-sharepoint-access-control/)
- [Managing custom permissions](https://docs.aws.amazon.com/quick/latest/userguide/custom-permissions.html)
- [Approval workflows](https://docs.aws.amazon.com/quick/latest/userguide/approval-workflows.html)
- [Limit profiles](https://docs.aws.amazon.com/quick/latest/userguide/limit-profiles.html)
- [Managing data loss prevention](https://docs.aws.amazon.com/quick/latest/userguide/data-loss-prevention.html)
- [Monitoring with CloudWatch Logs](https://docs.aws.amazon.com/quick/latest/userguide/monitoring-cloudwatch-logs.html)
- [Monitoring with AWS CloudTrail](https://docs.aws.amazon.com/quick/latest/userguide/monitoring-cloudtrail.html)
- [ListSpaceResources API](https://docs.aws.amazon.com/quicksight/latest/APIReference/API_ListSpaceResources.html)
- [Amazon Macie](https://aws.amazon.com/macie/)
- [aws-samples/sample-quick-ai-governance](https://github.com/aws-samples/sample-quick-ai-governance)（AWS 公式の参考実装。サポート対象外）
