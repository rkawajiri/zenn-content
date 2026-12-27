---
title: "Amazon Quick 導入時のデータガバナンス：スペースに入れたファイルをどう管理するか"
emoji: "🗂️"
type: "tech"
topics: ["aws", "amazonquick", "governance", "security", "cloudwatch"]
published: false
---

Amazon Quick を全社に展開するとき、いちばん悩ましいのが「スペースにアップロードされたファイル」の扱いです。スペースへのアップロードは、管理者の設定では止められません。この記事では、止められない前提で、ファイルが誰に届くかをできるだけ管理できる状態を保つ設計を整理します。

:::message
この記事は 2026 年 12 月時点の公式ドキュメントと API 定義をもとにしています。Quick は更新が速いので、設定項目や API の仕様は公式ドキュメントで確認してください。「要検証」と書いた箇所は、公式情報で裏が取れておらず、実機での確認が必要な点です。
:::

## 結論

- スペースにアップロードしたファイルは、元の場所の権限から切り離され、スペースの共有先全員がダウンロードできる。
- **スペースへのアップロードは止められない。** アップロードだけを禁止する設定はなく、容量上限（limit profile）を 0 にしても止まるのはインデックスへの取り込みだけで、ファイルは残り、閲覧者もダウンロードできた（実機で確認）。共有の承認ワークフローも、後から足される中身は審査しない。
- だから、社内文書は **ACL を持てるナレッジベース（S3、SharePoint）に寄せる**。ナレッジベースの作成は管理者に限る。
- スペースへの持ち込みは、**`INDEX_USAGE_LOGS` と、スペースの共有先の前日比較で検知し、人が対応する**。
- Purview の秘密度ラベルを運用している組織は、DLP で機密ファイルの持ち込みを止められる可能性がある（要検証）。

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

## スペースへのアップロードは止められない

ナレッジベースに寄せても、利用者は手元のファイルをスペースに入れられます。これを技術的に止める方法を順に検討しましたが、どれも決め手になりませんでした。

### スペース機能ごと止めるのは現実的ではない

カスタム権限で、アカウント全体のスペース機能を無効にすることはできます。ただ、スペースは Quick を使う理由の中心です。止めると利用者が個人の生成 AI ツールに流れ、かえってデータの行き先が見えなくなります。

一方で、カスタム権限のスペース関連の項目は「Spaces（全体）」「Create spaces」「Share spaces」の 3 つだけで、**ファイルのアップロードだけを禁止する項目はありません**。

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

## 検知①：スペースへのアップロードをログで捉える

止められない以上、持ち込みはすぐに気づけることが大切です。Quick はいくつかの種類のログ（vended logs）を CloudWatch Logs、S3、Firehose に送れます。初期状態では何も送られません。ファイルの持ち込みの監視に使うのは、次の 3 つです。

| logType | 中身 | 使い道 |
|---|---|---|
| `INDEX_USAGE_LOGS` | スペースとナレッジベースの使用量。中身が変わるたびに出る | **スペースへのアップロードの検知**（`source_type` が `SPACE`）。誰が（`user_arn`）、どのスペースに（`source_name`、`source_arn`）、文書数（`consumed_source_doc_count`） |
| `DLP_LOGS` | DLP の判定結果と設定変更（DLP を使う場合） | ブロックや警告（`event_type`、`file_name`）、DLP の無効化の検知 |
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

スペースへのアップロード、チャットへの添付、DLP のブロック・警告・設定変更を、1 件ずつ Lambda に流して通知します。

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

## 選択肢：DLP で機密ファイルの持ち込みを止める（Purview 利用組織向け）

Purview の秘密度ラベルを運用している組織には、検知の前に止める選択肢があります。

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

DLP の Block について、公式ドキュメントは「ファイルを拒否し、共有もアップロードもできない」と説明しています。容量上限と違ってファイル自体の受け入れを拒むのであれば、スペースへの持ち込みを技術的に止められる唯一の手段になります。ただし、公式ドキュメントは容量上限についても「アップロードがブロックされる」と書いていて、実際にはファイルが残りました。DLP でも「インデックスには入らないがファイルは残る」動きになっていないかは、実機で確かめる必要があります（要検証）。

## 全体像

| 層 | 対象 | 手段 |
|---|---|---|
| 方針 | 社内文書 | ACL 付きナレッジベース（作成は管理者のみ、IAM でバケットを制限） |
| 検知 | スペースへのアップロード | `INDEX_USAGE_LOGS` |
| 検知 | スペースの共有先 | `DescribeSpacePermissions` の前日比較 |
| 検知 | チャットへの添付 | `CHAT_LOGS` |
| 検知 | ナレッジベースの元の S3 バケット | Macie の機密データ検出 |
| 選択肢 | スペースへの機密ファイルの持ち込み | DLP（既定のアクションを Block、fail-closed。Purview 利用組織のみ）と `DLP_LOGS` |

使わないもの：スペース機能の停止（不便すぎる）、容量上限（ファイルが残る）、共有の承認ワークフロー（中身を審査しない）。

## 運用で決めておくこと

- **利用者への周知：** 「スペースに入れたファイルは、元の権限に関係なく、スペースの共有先全員がダウンロードできる」ことを伝える。社内文書を Quick で使いたいときは、ナレッジベースへの追加を管理者に依頼してもらう。止められない以上、ここがいちばんの予防になる。
- **検知した後の対応：** 通知を受けた担当者が本人に確認し、必要ならスペースの共有を外すかファイルを削除する。結論を記録する。
- **ログの扱い：** 会話本文を残すなら、ロググループの閲覧権限を絞り、データ保護ポリシーで個人情報をマスクする。
- **既存のスペースの棚卸し：** ログは遡れないので、導入時点のスペースの中身と共有先を一度確認する。

## 実機で確認すること

- DLP の Block で、ファイル自体がスペースに残らないか。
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
