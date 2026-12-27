---
title: "Amazon Quick 導入時のデータガバナンス：スペースやエージェントにアップロードされたファイルをどう扱うか"
emoji: "🗂️"
type: "tech"
topics: ["aws", "amazonquick", "governance", "security", "cloudwatch"]
published: false
---

Amazon Quick を全社に展開するとき、いちばん悩ましいのが、スペースやエージェントにアップロードされたファイルの扱いです。アップロードしたファイルは元の場所の権限から切り離され、スペースやエージェントの共有先に届きます。しかも、このアップロードは管理者の設定では止められません。

そこでこの記事では、止められない前提で次の 3 つを組み合わせる設計を整理します。

1. 社内文書は、元の権限がそのまま効くナレッジベース（SharePoint、S3）に寄せる。
2. スペースへのアップロードはログで検知し、作成者への通知と共有の解除を自動で行う。エージェントは、共有されたときに作成者へ確認を促す。
3. Purview の秘密度ラベルを運用している組織は、DLP で機密ファイルの持ち込みを止める。

:::message
この記事は 2026 年 12 月時点の公式ドキュメントと API 定義をもとにしています。Quick は更新が速いので、設定項目や API の仕様は公式ドキュメントで確認してください。「要検証」と書いた箇所は、公式情報で裏が取れておらず、実機での確認が必要な点です。
:::

## アップロードしたファイルは元の権限から切り離される

Quick にデータが入る入口は、大きく 4 つあります。

| 入口 | アクセス制御 |
|---|---|
| ナレッジベース（S3、SharePoint など） | 元の場所の ACL を取り込み、質問のたびにユーザーごとに照合できる |
| スペースへのアップロード | スペースの共有リスト（オーナー／閲覧者）で決まる |
| エージェントの参照ドキュメント | エージェントを使える全員の回答に使われる |
| チャットへの添付 | その会話の中だけで使われる |

問題はスペースとエージェントです。まずスペースについて、公式ドキュメントには次のように書かれています。公式ドキュメントには、次のように書かれています。

> Quick resources added to a space respect user access permissions. If a user can't access a resource outside a space, they won't be able to access it inside a space. Files uploaded to a space are always available to everyone with access to the space.
> （スペースに紐付けた Quick のリソースは、ユーザーのアクセス権限に従う。一方、スペースにアップロードしたファイルは、スペースにアクセスできる全員が常に使える）

つまり、スペースにアップロードしたファイルは、**元の場所（SharePoint など）の権限から切り離されたコピー**になります。以後、誰が読めるかはスペースの共有リストで決まります。

- 閲覧者（viewer）も、アップロードされたファイルをダウンロードできる。
- オーナーは別の人を共同オーナー（co-owner）にでき、共同オーナーも共有を広げられる。

元の SharePoint では限られた人しか見られなかったファイルでも、スペースに入れた瞬間に、スペースの共有リストという別の管理下に移ります。共有リストは各オーナーの判断で変わるので、放っておくと「このファイルは今、誰が読めるのか」に答えられなくなります。

エージェントにも同じ問題があります。エージェントには「参照ドキュメント（Reference documents）」として最大 10 ファイル（合計 50 MB まで）をアップロードでき、公式ドキュメントによれば、エージェントはそれを「書かれたとおりに、常に」使います。エージェントを共有すれば、共有先全員の回答に参照ドキュメントの中身が使われます。

一方、エージェントに紐付けたスペースは、エージェントを共有しても自動では共有されません。共有された人が使えるのは、その人自身に権限があるスペースだけです。権限から切り離されるのは、あくまで**アップロードしたファイル**です。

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

## アップロードは止められない

ナレッジベースに寄せても、利用者は手元のファイルをスペースやエージェントに入れられます。これを技術的に止める方法を順に検討しましたが、どれも決め手になりませんでした。

### スペース機能ごと止めるのは現実的ではない

カスタム権限で、アカウント全体のスペース機能を無効にすることはできます。ただ、スペースは Quick を使う理由の中心です。止めると利用者が個人の生成 AI ツールに流れ、かえってデータの行き先が見えなくなります。

一方で、カスタム権限のスペース関連の項目は「Spaces（全体）」「Create spaces」「Share spaces」の 3 つだけで、**ファイルのアップロードだけを禁止する項目はありません**。エージェントも同じで、項目は「Chat agents（全体）」「Create chat agents」「Share chat agents」だけです。参照ドキュメントだけを禁止することはできません。

### 容量上限（limit profile）では止まらない

容量で止められないかも試しました。limit profile では、ユーザーごとのインデックス容量の上限を決め、ユーザー・IdP のグループ・ロール・アカウント既定値に割り当てられます。公式ドキュメントでは、上限に達すると「新しいアップロードとナレッジベースの取り込みがブロックされる」と説明されています。インデックス容量を使うのは、スペースにアップロードしたファイルと、ナレッジベースが取り込んだデータの 2 つだけです。

#### 実機で試した結果

自分のユーザーにだけ、上限 0 MB の limit profile を割り当てて試しました（**Quick Admin → Limit profiles** でプロファイルを作り、**Manage assignment** でユーザーに割り当て）。

| 操作 | 結果 |
|---|---|
| スペースへのファイルのアップロード | 「処理中」から「エラー」になる。エラーの内容は「Your storage is full. Delete files you don't need, or ask your admin for more storage.」 |
| エラーになったファイル | **スペースの一覧に残る**（数時間経っても消えない） |
| エラーになったファイルのダウンロード（所有者） | **できる** |
| エラーになったファイルのダウンロード（閲覧者として共有された別のユーザー） | **できる** |
| チャットへのファイルの添付 | できる |

スペースへのアップロードは、「Uploading（ファイルの送信）」→「Processing（中身の処理）」→「Ready（質問に使える）」の順に進みます。容量上限で止まるのは Processing、つまり**インデックスへの取り込み**で、ファイルの保存自体は終わっています。

結果として、容量 0 にしても次のようになります。

- そのファイルは AI の回答には使われない。
- しかしファイルはスペースに残り、閲覧者を含む共有先全員がダウンロードできる。

ファイルが誰に届くかを守るという目的には、容量上限は効きません。

さらに、後述の `INDEX_USAGE_LOGS` や `ListSpaces` の文書数はインデックスの側の数字なので、インデックスに入らなかったファイルはこれらに出てこない可能性があります（要検証）。容量を 0 にすると、ファイルは届くのにログでは見えなくなるおそれがあります。**容量上限は、スペースへの持ち込み対策としては使いません。**

### 共有の承認ワークフローも中身は守らない

Quick には、スペースやエージェントの共有に承認を必須にする承認ワークフローがあります。ただし、審査するのは共有した時点の「誰に共有するか」です。**承認された後にスペースへ足されたファイルは審査されません**（公式ドキュメントに、承認後の中身の変更についての記載はありません）。

承認時には無害だったスペースに、後から機密ファイルが足されると、承認済みの共有先全員に届きます。共有のたびに承認の手間がかかる割に、ファイルが誰に届くかは守れません。

## アップロードを検知して自動で対応する

止められない以上、持ち込みにすぐ気づき、放置されないようにすることが大切です。ただ、検知のたびに担当者が本人に連絡して対応を確認する運用は、利用者が増えると回りません。そこで、次のルールを決めて、対応まで自動化します。

> アップロードしたファイルを含むスペースは、作成者以外に共有しない。

紐付けたナレッジベースやダッシュボードしか入っていないスペースは、共有して構いません。中身は元の権限で守られるからです。

### ログを送る

Quick はいくつかの種類のログ（vended logs）を CloudWatch Logs、S3、Firehose に送れます。初期状態では何も送られません。持ち込みの監視に使うのは、次の 4 つです。

| logType | 中身 | 使い道 |
|---|---|---|
| `INDEX_USAGE_LOGS` | スペースとナレッジベースの使用量。中身が変わるたびに出る | **スペースへのアップロードの検知**（`source_type` が `SPACE`）。誰が（`user_arn`）、どのスペースに（`source_name`、`source_arn`）、文書数（`consumed_source_doc_count`） |
| `DLP_LOGS` | DLP の判定結果と設定変更（DLP を使う場合） | ブロックや警告（`event_type`、`file_name`）、DLP の無効化の検知 |
| `AGENT_METADATA_LOGS` | エージェントの作成・更新・共有・削除 | エージェントの共有の検知（`event_name` が `UpdateAgentPermissions`、`permissions_granted`） |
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

#### ログの送信設定

```bash
REGION=ap-northeast-1
ACCT=123456789012
QUICK_ARN=arn:aws:quicksight:${REGION}:${ACCT}:account/${ACCT}

aws logs create-log-group --log-group-name /quick/governance
aws logs put-retention-policy --log-group-name /quick/governance --retention-in-days 400

aws logs put-delivery-destination --name quick-governance-cwl \
  --delivery-destination-configuration \
  destinationResourceArn=arn:aws:logs:${REGION}:${ACCT}:log-group:/quick/governance

for t in INDEX_USAGE_LOGS AGENT_METADATA_LOGS DLP_LOGS CHAT_LOGS; do
  aws logs put-delivery-source --name quick-${t,,} \
    --resource-arn ${QUICK_ARN} --log-type ${t}
  aws logs create-delivery --delivery-source-name quick-${t,,} \
    --delivery-destination-arn arn:aws:logs:${REGION}:${ACCT}:delivery-destination:quick-governance-cwl
done
```

実行する人には `quicksight:AllowVendedLogDeliveryForResource` の権限が必要です。また、Quick のアカウントがカスタマーマネージドの KMS キーを使っている場合は、キーポリシーで `delivery.logs.amazonaws.com` を許可しないとログが捨てられます。

### スペース：作成者に通知し、期限を過ぎたら共有を外す

スペースへのアップロードを捉えたら、次の流れで自動対応します。

```mermaid
flowchart LR
  A[INDEX_USAGE_LOGS<br>SPACE の文書数が増えた] --> B{作成者以外に<br>共有されている?}
  B -- いいえ --> C[記録のみ]
  B -- はい --> D[作成者に通知<br>期限 N 日]
  D --> E[N 日後に再確認]
  E -- ファイルが残っている --> F[作成者以外の<br>共有を解除]
  E -- 削除済み --> C
```

1. サブスクリプションフィルタで、`INDEX_USAGE_LOGS` のスペースのイベントを Lambda に流します。`INDEX_USAGE_LOGS` は中身が減ったときにも出るので、前回の文書数と比べて増えたものだけを扱います。
2. Lambda で `DescribeSpacePermissions` を呼び、作成者以外に共有されているかを見ます。
3. 共有されていれば、作成者に通知します。メールアドレスは `DescribeUser` で取れます。通知には「N 日以内にファイルを削除するか、SharePoint に置いてナレッジベース経由で使ってください。期限を過ぎると、作成者以外への共有を解除します」と書きます。
4. EventBridge Scheduler で N 日後に 1 回だけ Lambda を動かし、まだファイルが残っていれば（`ListSpaces` の文書数が 0 より大きければ）、作成者以外の共有を `UpdateSpacePermissions` で外します。

```bash
aws logs put-subscription-filter --log-group-name /quick/governance \
  --filter-name quick-space-upload \
  --filter-pattern '{ $.log_type = "INDEX_USAGE_LOGS" && $.source_type = "SPACE" }' \
  --destination-arn <LambdaのARN>
```

共有を外す処理は次のようになります。

```python
def revoke_non_creator(space_id):
    space = qs.describe_space(AwsAccountId=ACCOUNT_ID, SpaceId=space_id)["Space"]
    creator = space["createdByArn"]
    perms = qs.describe_space_permissions(AwsAccountId=ACCOUNT_ID, SpaceId=space_id)
    revoke = [x for x in perms.get("Permissions", []) if x["Principal"] != creator]
    if revoke:
        qs.update_space_permissions(
            AwsAccountId=ACCOUNT_ID, SpaceId=space_id, RevokePermissions=revoke
        )
    return revoke
```

ファイルを消すのではなく、共有を外すのがポイントです。スペースのファイルを個別に削除する API はなく、`DeleteSpace` はスペースごと消えてしまいます。共有の解除なら、作成者の作業は残り、必要なら共有し直せます。

:::message alert
**要検証：** `ListSpaces` の文書数（`consumedSourceDocCount`）や `INDEX_USAGE_LOGS` のスペースの文書数に、紐付けたナレッジベースの文書が含まれないこと（含まれると、ナレッジベースだけのスペースも共有を外してしまう）。`createdByArn` と `Principal` の書式が一致すること。
:::

### エージェント：共有されたら作成者に確認を促す

エージェントの参照ドキュメントは、`DescribeAgent` にも `AGENT_METADATA_LOGS` にも項目がなく、API やログからは見えません。何がアップロードされたかを自動では判断できないので、共有を外すまでは自動化しません。

代わりに、`AGENT_METADATA_LOGS` で `UpdateAgentPermissions`（共有の変更）を捉え、作成者に「参照ドキュメントに、共有先に見せてはいけないファイルが入っていないか」を確認する通知を送ります。共有先が広い（グループや名前空間全体）場合は、管理者にも通知します。

### 後から共有されたスペースを毎日拾う

ログはアップロードの時点でしか出ません。ファイルを入れた後でスペースを共有された場合は、ログでは拾えません。そこで 1 日 1 回、全スペースの文書数と共有先を API で取り、ルールに反するスペースを同じ流れ（通知 → 期限後に共有の解除）に乗せます。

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

文書数が 0 より大きく、作成者以外の共有先があるスペースが対象です。前日分のスナップショットを S3 か DynamoDB に置いておけば、新しく対象になったスペースだけに通知できます。項目名は AWS SDK（botocore）の API 定義で確認していますが、実際の値の入り方は実機の応答で確かめてください。

### その他の通知

DLP を使う場合は `DLP_LOGS` の `event_type`（`DLP_FILE_BLOCKED`、`DLP_WARN_ACKNOWLEDGED`（警告を承知で続行）、`DLP_SETTING_UPDATED`、`DLP_SETTING_ENFORCEMENT_DISABLED` など）も通知します。DLP の設定変更や無効化は、それ自体を重大なイベントとして扱います。チャットへの添付（`CHAT_LOGS` の `file_attachment`）は会話の中だけで使われるので、記録しておけば十分です。

### 件数の異常はアラームで

DLP のブロックが続く人がいる、といった粗い検知はアラームで十分です（DLP を使う場合）。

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

## Purview を使っている組織は DLP で止められる

Purview の秘密度ラベルを運用している組織には、検知の前に止める手段があります。Microsoft Purview と連携した DLP では、秘密度ラベルごとに、ブロック・警告・許可を割り当てます。

公式ドキュメントによれば、スペースとチャットでは「アップロードの時点で、利用者が待っている間に」判定し、Block なら「ファイルを拒否してエラーを出す」とされています。インデックスへの取り込みの段階で止まる容量上限とは、判定のタイミングが違います。

ここで効いてくるのが**既定のアクション**です。次のファイルには、ラベルごとの設定ではなく既定のアクションが適用されます。

- ラベルが付いていないファイル
- Purview がラベル付けに対応していない形式のファイル
- 500 MB を超えるファイル、空のファイル
- 保護（暗号化）付きのラベルが付いたファイル
- 設定後に新しく作られたラベルのファイル

既定のアクションを Block にし、明示的に Allow するのは「公開」などのラベルだけにすれば、**許可したラベルのファイルしかスペースに入れられない**状態になります。Purview に接続できないときのアクション（provider outage action）も Block（fail-closed）にしておきます。

適用範囲（capabilities）は設定で選べます。スペースとチャットに絞れば、ナレッジベースの同期でラベルのない文書が取り込まれなくなる、といった巻き添えを避けられます。

前提と制約もあります。

- Purview（または Microsoft 365）のテナントで秘密度ラベルが公開済みであることと、Quick がラベルを読むための Entra ID アプリの登録が必要です。
- 有効にできる DLP 設定は、1 アカウントに 1 つだけです。
- 適用範囲の一覧（スペース、チャット、ナレッジベース、コネクタのアクション、Flows、拡張機能）に、エージェントの参照ドキュメントは入っていません。

容量上限は、ドキュメントの「ブロックされる」という書き方に反してファイルが残りました。DLP も、導入時に一度、Block したファイルがスペースに残らないことを確かめておくと安心です。

## 全体像

| 層 | 対象 | 手段 |
|---|---|---|
| 方針 | 社内文書 | ACL 付きナレッジベース（作成は管理者のみ、IAM でバケットを制限） |
| 予防 | スペースへの機密ファイルの持ち込み | DLP（既定のアクションを Block、fail-closed。Purview 利用組織のみ） |
| 検知と自動対応 | スペースへのアップロード | `INDEX_USAGE_LOGS` → 作成者に通知 → 期限後に共有を解除 |
| 検知と自動対応 | ファイルを入れた後で共有されたスペース | 毎日の API スキャン → 同じ流れ |
| 検知と通知 | エージェントの共有 | `AGENT_METADATA_LOGS` → 作成者に確認を促す |

使わないもの：スペース機能の停止（不便すぎる）、容量上限（ファイルが残る）、共有の承認ワークフロー（中身を審査しない）。

## 運用で決めておくこと

- **利用者への周知：** 「スペースやエージェントにアップロードしたファイルは、元の権限に関係なく共有先に届く」「ファイルを含むスペースは、期限を過ぎると共有が外れる」ことを伝える。社内文書は SharePoint の適切な場所に置けば、ナレッジベース経由で元の権限どおりに Quick から使える。そのため、管理者はナレッジベースの対象を、社内文書を置くサイトを広くカバーするように設定しておく。
- **期限の日数：** 通知から共有の解除までの日数（たとえば 3〜7 日）を決め、周知に含める。
- **例外の扱い：** 業務上どうしてもファイル入りのスペースを共有したい場合の申請先と、対象から外す方法（スペースの ID を除外リストに入れるなど）を決める。
- **ログの扱い：** 会話本文を残すなら、ロググループの閲覧権限を絞り、データ保護ポリシーで個人情報をマスクする。
- **既存のスペースの棚卸し：** ログは遡れないので、導入時点のスペースの中身と共有先を一度確認する。

## 実機で確認すること

- スペースの文書数に、紐付けたナレッジベースの文書が含まれないこと。
- `DescribeSpace` の `createdByArn` と、`DescribeSpacePermissions` の `Principal` の書式が一致すること。
- DLP の Block で、ファイルがスペースに残らないこと。

## 参考

- [Organize, collaborate, and share resources with spaces in Amazon Quick](https://docs.aws.amazon.com/quick/latest/userguide/working-with-spaces.html)
- [Managing a space](https://docs.aws.amazon.com/quick/latest/userguide/managing-spaces.html)
- [Create and configure agents](https://docs.aws.amazon.com/quick/latest/userguide/custom-agents.html)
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
- [aws-samples/sample-quick-ai-governance](https://github.com/aws-samples/sample-quick-ai-governance)（AWS 公式の参考実装。サポート対象外）
