---
title: "Amazon Quick 導入時のデータガバナンス：スペースに入れたファイルをどう管理するか"
emoji: "🗂️"
type: "tech"
topics: ["aws", "amazonquick", "governance", "security", "cloudwatch"]
published: false
---

Amazon Quick を全社に展開するとき、いちばん悩ましいのが「スペースにアップロードされたファイル」の扱いです。この記事では、ファイルが誰に届くかを管理できる状態を保つための設計を、予防と検知に分けて整理します。

:::message
この記事は 2026 年 12 月時点の公式ドキュメントと API 定義をもとにしています。Quick は更新が速いので、設定項目や API の仕様は公式ドキュメントで確認してください。「要検証」と書いた箇所は、公式情報で裏が取れておらず、実機での確認が必要な点です。
:::

## 結論

- 社内文書は、S3 や SharePoint など **ACL を持てるナレッジベースに寄せる**。ナレッジベースの作成は管理者に限る。
- 本当に効くのはスペースへのアップロードの禁止だが、その設定はない。代わりに **limit profile で一般ユーザーのインデックス容量を 0 にする**。実機で試したところ、スペースへのアップロードはエラーになり、チャットへの添付はそのまま使えた。
- 共有の承認ワークフローには頼らない。審査するのは共有の時点の「誰に」だけで、後から足される中身は審査しないから。
- 例外的に容量を与えた人や既存のスペースは、**`INDEX_USAGE_LOGS` と、スペースの共有先の前日比較で検知する**。Purview を使っている組織は DLP も重ねる。

## なぜスペースのファイルが問題になるのか

Quick にデータが入る入口は、大きく 3 つあります。

| 入口 | アクセス制御 |
|---|---|
| ナレッジベース（S3、SharePoint など） | 元の場所の ACL を取り込み、質問のたびにユーザーごとに照合できる |
| スペースへのアップロード | スペースの共有リスト（オーナー／閲覧者）で決まる |
| チャットへの添付 | その会話の中だけで使われる |

問題はスペースです。公式ドキュメントには、次のように書かれています。

> Quick resources added to a space respect user access permissions. If a user can't access a resource outside a space, they won't be able to access it inside a space. Files uploaded to a space are always available to everyone with access to the space.
> （スペースに紐付けた Quick のリソースは、ユーザーのアクセス権限に従う。一方、スペースにアップロードしたファイルは、スペースにアクセスできる全員が常に使える）

つまり、スペースにアップロードしたファイルは、**元の場所（SharePoint など）の権限から切り離されたコピー**になります。以後、誰が読めるかはスペースの共有リストで決まります。

- 閲覧者（viewer）も、アップロードされたファイルをダウンロードできる。
- オーナーは別の人を共同オーナー（co-owner）にでき、共同オーナーも共有を広げられる。

元の SharePoint では限られた人しか見られなかったファイルでも、スペースに入れた瞬間に、スペースの共有リストという別の管理下に移ります。共有リストは各オーナーの判断で変わるので、放っておくと「このファイルは今、誰が読めるのか」に答えられなくなります。

なお、エージェントを共有しても、エージェントが使うスペースは自動では共有されません。共有された人が見られるのは、その人自身に権限があるリソースだけです。「エージェント経由で漏れる」のではなく、「スペースの共有リストが元の権限と切り離されている」ことが本質です。

## 方針：ACL を持てるナレッジベースに寄せる

社内文書を Quick で使いたいなら、まずはナレッジベースに寄せます。ナレッジベースなら、元の場所の権限がそのまま効きます。

- **SharePoint：** 管理者が作成するナレッジベースで、文書単位の ACL を有効にできます。同期のたびに SharePoint の ACL を取り込み、さらに回答のたびに、そのユーザーの SharePoint 上の現在の権限をリアルタイムで確認します。SharePoint で権限を外せば、次の同期を待たずに回答から外れます。Purview は不要です。
- **S3：** フォルダ単位のグローバル ACL ファイルか、文書ごとのメタデータファイルで ACL を定義します。ACL のない文書は取り込まれません。権限の変更は、次の同期（既定では 24 時間ごと、変更可）で反映されます。

### ナレッジベースの落とし穴

- **ACL の有無は作成時に決まる：** 後から ACL を有効にすることも、無効にすることもできません。変えるには作り直しです。
- **迂回：** 同じ S3 バケットに、ACL を無効にしたナレッジベースを別の人が作ると、文書単位の制御が丸ごと迂回されます（AWS の公式ブログで指摘されています）。
- **Quick Research とは併用できない：** ACL を有効にしたナレッジベースは、現時点で Quick Research から使えません。公式ドキュメントは、Research 用に ACL なしのナレッジベースを別に作るよう案内しています。便利さのために ACL なしのナレッジベースが増えていく入口になるので、作る判断は管理者に寄せます。

### 対策：ナレッジベースの作成を管理者に限る

- **カスタム権限：** 「Creating or updating all knowledge bases」で、ナレッジベースの作成と更新を制限できます。この制限を一般ユーザーのロール（Author、Reader）やグループに割り当て、管理者には割り当てません。
- **IAM のポリシー割り当て：** ナレッジベースに使える S3 バケットを絞ります。迂回への対策です。

### 補足：S3 なら Amazon Macie も併用できる

S3 をナレッジベースにする場合、Amazon Macie でバケットの中身を検査できます。

- **機密データの検出：** 個人情報や認証情報などを含むファイルを見つけます。広い範囲に ACL を付けたフォルダに機密データが紛れていないかの確認に使えます。社内独自の機密区分（プロジェクトコードなど）は、カスタムデータ識別子で定義します。
- **通知：** 検出結果は EventBridge に流れるので、後述の検知の仕組みと同じ通知先にまとめられます。
- **限界：** Macie が見るのは S3 だけです。スペースへのアップロードやチャットへの添付は Quick の内部に保存されるので、対象外です。また、検出するのはデータの種類で、ACL が適切かどうかまでは判断しません。

## スペース機能ごと止めるのは現実的ではない

カスタム権限で、アカウント全体のスペース機能を無効にすることはできます。ただ、スペースは Quick を使う理由の中心です。止めると利用者が個人の生成 AI ツールに流れ、かえってデータの行き先が見えなくなります。

一方で、カスタム権限のスペース関連の項目は「Spaces（全体）」「Create spaces」「Share spaces」の 3 つだけで、**ファイルのアップロードだけを禁止する項目はありません**。そこで、アップロード自体は残したまま、予防と検知を重ねます。

## 予防①：limit profile で容量を 0 にする（本線）

アップロードを止める設定はありませんが、容量なら止められます。limit profile では、ユーザーごとのインデックス容量の上限を決め、ユーザー・IdP のグループ・ロール・アカウント既定値に割り当てられます。上限に達すると、**新しいアップロードとナレッジベースの取り込みがブロック**されます。既存の中身は消えません。

インデックス容量を使うのは、**スペースにアップロードしたファイルと、ナレッジベースが取り込んだデータの 2 つだけ**です（公式ドキュメントでは「インデックス容量をすべて解放するには、すべてのナレッジベースとスペースのファイルを削除する」と説明されています）。ダッシュボードやデータセット用の SPICE とは別の容量です。

### 実機で試した結果

自分のユーザーにだけ、上限 0 MB の limit profile を割り当てて試しました。

| 操作 | 結果 |
|---|---|
| スペースへのファイルのアップロード | **できない**。「処理中」のまま進み、最後にエラーになる |
| チャットへのファイルの添付 | **できる** |

つまり、上限 0 で、スペースは使えるのにファイルは入れられない状態、実質的なアップロード禁止になります。チャットへの添付は残るので、一般ユーザーの使い勝手はほとんど変わりません。

### 設定方法

1. 管理者として Quick にサインインし、**Quick Admin → Limit profiles** を開きます。
2. プロファイルを作り、**Storage limit** に 0 を設定します。エージェント利用時間（Agent hours per month）は空けておきます。空けておけば、利用時間の上限は上位の割り当てや既定の契約枠のまま変わりません。画面で 0 を入れられない場合は、API（`CreateLimitsProfile`）なら上限値 0、単位 MB で作れます。
3. プロファイルの **Assign profile → Manage assignment** で、一般ユーザーに割り当てます。
4. **Check effective limits** で、実際にどの上限が効いているかを確認します。反映には最大 15 分かかります。

ナレッジベースを作る管理者には、十分な容量を割り当てます。0 にすると、ナレッジベースの取り込みも止まります。

### 割り当てで気をつける点

- **複数グループでは最大値が勝つ：** 複数のグループに属するユーザーには、各グループの上限のうち**最大値**が適用されます（カスタム権限は逆に最も厳しい組み合わせ）。0 のグループに入れても、別のグループで大きい上限が付いていれば効きません。0 をアカウント既定値やロールに割り当て、容量が必要な人にだけユーザー単位で上限を与える形が分かりやすいです（ユーザー単位の割り当てが最優先です）。
- **グループへの割り当ては Enterprise エディションのみ：** ロールへの割り当ては管理画面でしかできません。
- **名前空間ごと：** 名前空間が複数あるアカウントでは、それぞれに設定します。
- **全リージョン共通：** 上限はリージョンをまたいで合算されます。

業務上どうしてもスペースにファイルを入れたい人には、ユーザー単位で例外的に容量を与えます。その人たちのアップロードは、後述の検知で追います。

## 予防②：DLP で機密ファイルの持ち込みを止める（Purview 利用組織向け）

Microsoft Purview と連携した DLP では、Purview の秘密度ラベルごとに、ブロック・警告・許可を割り当てます。対象はスペース、チャット、ナレッジベースなどで、スペースとチャットではアップロードの時点で判定されます。Block されたファイルはインデックスに取り込まれません。

ここで効いてくるのが**既定のアクション**です。次のファイルには、ラベルごとの設定ではなく既定のアクションが適用されます。

- ラベルが付いていないファイル
- Purview がラベル付けに対応していない形式のファイル
- 500 MB を超えるファイル、空のファイル
- 保護（暗号化）付きのラベルが付いたファイル
- 設定後に新しく作られたラベルのファイル

既定のアクションを Block にし、明示的に Allow するのは「公開」などのラベルだけにすれば、**許可したラベルのファイルしかスペースに入れられない**状態になります。Purview に接続できないときのアクション（provider outage action）も Block（fail-closed）にしておきます。

前提と制約もあります。

- Purview（または Microsoft 365）のテナントで秘密度ラベルが公開済みであることと、Quick がラベルを読むための Entra ID アプリの登録が必要です。
- 有効にできる DLP 設定は、1 アカウントに 1 つだけです。

:::message alert
**要検証：** 既定のアクションを Block にすると、ナレッジベースの同期でもラベルのない文書が取り込まれなくなります。適用範囲をスペースとチャットだけに絞れるか（設定ウィザードには「Scope enforcement」とある）を確認してください。
:::

DLP はファイルごとにアップロードの時点で判定するので、容量の例外を与えた人にも効きます。社内ファイルに秘密度ラベルを付ける運用が回っている組織なら、容量上限と DLP の二段構えにできます。

## 共有の承認ワークフローには頼らない

Quick には、スペースやエージェントの共有に承認を必須にする承認ワークフローがあります。ただし、審査するのは共有した時点の「誰に共有するか」です。**承認された後にスペースへ足されたファイルは審査されません**（要検証：公式ドキュメントに、承認後の中身の変更についての記載はありません）。

承認時には無害だったスペースに、後から機密ファイルが足されると、承認済みの共有先全員に届きます。共有のたびに承認の手間がかかる割に、ファイルが誰に届くかは守れません。この記事では、承認ではなく、アップロードを絞る予防と、中身の変化を捉える検知に力を割きます。

## 検知①：vended logs を CloudWatch Logs で監視する

Quick はいくつかの種類のログ（vended logs）を CloudWatch Logs、S3、Firehose に送れます。初期状態では何も送られません。ファイルの持ち込みの監視に使うのは、次の 3 つです。

| logType | 中身 | 使い道 |
|---|---|---|
| `INDEX_USAGE_LOGS` | スペースとナレッジベースの使用量。中身が変わるたびに出る | **スペースへのアップロードの検知**（`source_type` が `SPACE`）。誰が（`user_arn`）、どのスペースに（`source_name`、`source_arn`）、文書数（`consumed_source_doc_count`） |
| `DLP_LOGS` | DLP の判定結果と設定変更 | ブロックや警告（`event_type`、`file_name`）、DLP の無効化の検知 |
| `CHAT_LOGS` | チャットのやりとり | チャットへの添付（`file_attachment`）と、添付先のエージェント（`agent_id`） |

`INDEX_USAGE_LOGS` は、スペースの中身が変わるたびにイベントが出るので、スペースへのアップロードをほぼ即時に捉えられます。ログの例は次のとおりです。

```json
{
  "log_type": "INDEX_USAGE_LOGS",
  "user_arn": "arn:aws:quicksight::111122223333:user/default/user",
  "source_type": "SPACE",
  "source_name": "my-space",
  "source_arn": "arn:aws:quicksight:us-west-2:111122223333:space/2744af89-...",
  "consumed_source_size": 244436,
  "consumed_source_doc_count": 2
}
```

ログの扱いで押さえておくことがあります。

- **キー名がログの種類で違う：** `CHAT_LOGS` は `logType` と `accountId`、それ以外は `log_type` と `account_id` です。フィルタを書くときに間違えやすい点です。
- **会話本文は既定で出力される：** `CHAT_LOGS` の `user_message` と `system_text_message` は既定の項目に含まれます。監視が目的なら本文はなくても足りるので、残したくなければ配信の項目リスト（`recordFields`）から外します。
- **`file_attachment` に中身は含まれない：** 記録されるのは `[{"fileAttachmentType": "html", "fileAttachmentName": "example-document.html"}]` のような種類と名前だけです。
- **リージョンごと、遡りなし：** 配信はリージョンごとに設定し、設定前の分は取れません。導入初日から、Quick を使う全リージョンで出しておきます。

### ログの送信設定

```bash
REGION=ap-northeast-1
ACCT=123456789012
QUICK_ARN=arn:aws:quicksight:${REGION}:${ACCT}:account/${ACCT}

aws logs create-log-group --log-group-name /quick/governance
aws logs put-retention-policy --log-group-name /quick/governance --retention-in-days 400

aws logs put-delivery-destination --name quick-governance-cwl \
  --delivery-destination-configuration \
  destinationResourceArn=arn:aws:logs:${REGION}:${ACCT}:log-group:/quick/governance

for t in INDEX_USAGE_LOGS DLP_LOGS CHAT_LOGS; do
  aws logs put-delivery-source --name quick-${t,,} \
    --resource-arn ${QUICK_ARN} --log-type ${t}
  aws logs create-delivery --delivery-source-name quick-${t,,} \
    --delivery-destination-arn arn:aws:logs:${REGION}:${ACCT}:delivery-destination:quick-governance-cwl
done
```

実行する人には `quicksight:AllowVendedLogDeliveryForResource` の権限が必要です。また、Quick のアカウントがカスタマーマネージドの KMS キーを使っている場合は、キーポリシーで `delivery.logs.amazonaws.com` を許可しないとログが捨てられます。

### 誰が何をしたかはサブスクリプションフィルタで通知する

スペースへのアップロードと、DLP のブロック・警告・設定変更を、1 件ずつ Lambda に流して通知します。

```bash
aws logs put-subscription-filter --log-group-name /quick/governance \
  --filter-name quick-notify \
  --filter-pattern '{ ($.log_type = "INDEX_USAGE_LOGS" && $.source_type = "SPACE") || $.log_type = "DLP_LOGS" || ($.logType = "CHAT_LOGS" && $.file_attachment[0].fileAttachmentName = *) }' \
  --destination-arn <LambdaのARN>
```

Lambda では、次のように通知を組み立てます。

- **スペースへのアップロード：** `user_arn`、`source_name`、`consumed_source_doc_count`。後述の共有先の一覧と突き合わせ、共有先が広いスペースなら優先度を上げる。`INDEX_USAGE_LOGS` は中身が減ったときにも出るので、前回の文書数と比べて増えたものだけを通知する。
- **DLP：** `event_type`（`DLP_FILE_BLOCKED`、`DLP_WARN_ACKNOWLEDGED`（警告を承知で続行）、`DLP_SETTING_UPDATED`、`DLP_SETTING_ENFORCEMENT_DISABLED` など）、`user_arn`、`file_name`。DLP の設定変更や無効化は、それ自体を重大なイベントとして扱う。
- **チャットへの添付：** `user_arn`、`file_attachment`、`agent_id`。添付先が個人のチャットか、共有エージェントかで危険度が違う。

### 件数の異常はメトリクスフィルタとアラームで

DLP のブロックが続く人がいる、といった粗い検知はアラームで十分です。

```bash
aws logs put-metric-filter --log-group-name /quick/governance \
  --filter-name dlp-block \
  --filter-pattern '{ $.log_type = "DLP_LOGS" && $.event_type = "DLP_FILE_BLOCKED" }' \
  --metric-transformations metricName=DlpBlock,metricNamespace=Quick/Governance,metricValue=1,defaultValue=0

aws cloudwatch put-metric-alarm --alarm-name quick-dlp-block \
  --namespace Quick/Governance --metric-name DlpBlock \
  --statistic Sum --period 3600 --evaluation-periods 1 --threshold 5 \
  --comparison-operator GreaterThanOrEqualToThreshold \
  --treat-missing-data notBreaching --alarm-actions <SNSトピックARN>
```

### 定期レポートは Logs Insights で

`INDEX_USAGE_LOGS` は変化があったときにしか出ないので、現在の状態はスペースごとの最新のイベントから組み立てます。

```
fields @timestamp, source_name, source_arn, consumed_source_doc_count, consumed_source_size, user_arn
| filter log_type = "INDEX_USAGE_LOGS" and source_type = "SPACE"
| stats latest(consumed_source_doc_count) as docs, latest(consumed_source_size) as bytes by source_arn, source_name
| sort bytes desc
```

## 検知②：スペースの共有先を毎日確認する

ログで分かるのは「どのスペースに入ったか」です。そのファイルが誰に届くかは、スペースの共有先で決まります。共有先は API で取れるので、1 日 1 回 Lambda で一覧を取り、前日分と比べます。

| API | 取れるもの |
|---|---|
| `ListSpaces` | スペースの一覧。文書数（`consumedSourceDocCount`）、容量（`consumedSourceSize`）、更新日時 |
| `DescribeSpace` | 投稿者ごとのユーザー名と投稿量（`Contributors`） |
| `DescribeSpacePermissions` | 共有先と権限 |

スペースにアップロードしたファイルの一覧を返す API はありません。`ListSpaceResources` が返すのは、紐付けた資産（ナレッジベース、ダッシュボード、データセットなど）だけです。ファイル名はスペースの画面で確認します。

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
            "contributors": {c["userName"]: c["rawFileSizeBytes"] for c in d.get("Contributors", [])},
            "principals": sorted(
                f'{x["Principal"]}:{",".join(sorted(x["Actions"]))}' for x in p.get("Permissions", [])
            ),
        }
    return result
```

前日分のスナップショットを S3 か DynamoDB に置いておき、次の場合に通知します。

- 共有先が増えた、または広がった（グループや名前空間全体への共有、閲覧者からオーナーへの変更など）。
- 中身のあるスペースの共有先が広がった。

リスクは「**共有範囲 × 中身**」で判定します。ログで捉えたアップロードと、この共有先の一覧を突き合わせれば、「広く共有されたスペースにファイルが入った」ことを優先的に拾えます。項目名は AWS SDK（botocore）の API 定義で確認していますが、実際の値の入り方は実機の応答で確かめてください。

## 全体像

| 層 | 対象 | 手段 |
|---|---|---|
| 方針 | 社内文書 | ACL 付きナレッジベース（作成は管理者のみ、IAM でバケットを制限） |
| 予防（本線） | スペースへのアップロード | limit profile で一般ユーザーの容量を 0（例外はユーザー単位） |
| 予防 | 例外ユーザーの機密ファイル | DLP（既定のアクションを Block、fail-closed） |
| 検知 | スペースへのアップロード | `INDEX_USAGE_LOGS` |
| 検知 | DLP の判定と設定変更、チャットへの添付 | `DLP_LOGS`、`CHAT_LOGS` |
| 検知 | スペースの共有先 | `DescribeSpacePermissions` の前日比較 |
| 検知 | ナレッジベースの元の S3 バケット | Macie の機密データ検出 |

## 運用で決めておくこと

- **検知した後の対応：** 通知を受けた担当者が本人に確認し、必要ならスペースの共有を外すかファイルを削除する。結論を記録する。
- **ログの扱い：** 会話本文を残すなら、ロググループの閲覧権限を絞り、データ保護ポリシーで個人情報をマスクする。
- **既存のスペースの棚卸し：** 容量上限は既存の中身を消さず、ログも遡れないので、導入時点のスペースの中身と共有先を一度確認する。

## 実機で確認すること

- ナレッジベースの使用量が、作成者の分として数えられるか（管理者の容量の見積もりに影響する）。
- 容量 0 のユーザーが、既存のナレッジベースやダッシュボードをスペースに紐付けられるか（インデックス容量を使わないので、できるはず）。
- DLP の適用範囲を、スペースとチャットだけに絞れるか。

## 参考

- [Organize, collaborate, and share resources with spaces in Amazon Quick](https://docs.aws.amazon.com/quick/latest/userguide/working-with-spaces.html)
- [Managing a space](https://docs.aws.amazon.com/quick/latest/userguide/managing-spaces.html)
- [Share and manage agents](https://docs.aws.amazon.com/quick/latest/userguide/share-manage-agents.html)
- [Best practices for managing ACLs in knowledge bases](https://docs.aws.amazon.com/quick/latest/userguide/acl-best-practices-kb.html)
- [Microsoft SharePoint Online document-level access controls](https://docs.aws.amazon.com/quick/latest/userguide/sharepoint-kb-acl.html)
- [Document-level ACLs (Amazon S3)](https://docs.aws.amazon.com/quick/latest/userguide/s3-acl.html)
- [Restrict access to sensitive documents in your Amazon Quick knowledge bases for Amazon S3](https://aws.amazon.com/blogs/machine-learning/restrict-access-to-sensitive-documents-in-your-amazon-quick-knowledge-bases-for-amazon-s3/)
- [Managing custom permissions](https://docs.aws.amazon.com/quick/latest/userguide/custom-permissions.html)
- [Managing limit profiles](https://docs.aws.amazon.com/quick/latest/userguide/limit-profiles.html)
- [Managing data loss prevention](https://docs.aws.amazon.com/quick/latest/userguide/data-loss-prevention.html)
- [Approval workflows](https://docs.aws.amazon.com/quick/latest/userguide/approval-workflows.html)
- [Monitoring with CloudWatch Logs](https://docs.aws.amazon.com/quick/latest/userguide/monitoring-cloudwatch-logs.html)
- [ListSpaceResources API](https://docs.aws.amazon.com/quicksight/latest/APIReference/API_ListSpaceResources.html)
- [Amazon Macie](https://aws.amazon.com/macie/)
- [aws-samples/sample-quick-ai-governance](https://github.com/aws-samples/sample-quick-ai-governance)（AWS 公式の参考実装。サポート対象外）
