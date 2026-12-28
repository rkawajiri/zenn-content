---
title: "既存 BI を 1 年以内に AWS へ移す ― ETL から Quick までの構成と移行の順番"
emoji: "🚚"
type: "tech"
topics: ["aws", "quicksight", "dbt", "iceberg", "データ基盤"]
published: false
---

<!--
構成案（2026 年 12 月時点）。本文は未執筆。
- 移行元は「既存 BI」とだけ書く。製品名や、製品を特定できる画面名・機能名は出さない
- 期限、レポートの本数、業務領域、元システムの組み合わせは架空の例に置き換える
-->

## はじめに（400 字）

- 読者: DWH・ETL・レポートが一体になった BI 製品から、AWS へ移すことになった担当者
- 前提: 契約の期限まで 1 年未満、契約の終了で画面・ETL・DWH がすべて止まる、元データは ERP（SAP S/4HANA）と周辺の業務システム、東京リージョン、移行元は Tableau でも Power BI でもない
- この記事の結論
  - データとレポートを業務領域ごとに縦に切って移す
  - 既存 BI と AWS はつながない。元システムから直接取り込み、既存 BI からはファイルを受け取るだけにする
  - 最初に、元システムからの取り込みと過去データの退避を始める。契約が終わると取り戻せないため
  - 新しい機能は、期限に影響しない場所から使う

## 1. 移行の前に決めること（600 字）

- 契約に含まれる範囲を確かめる。この記事では ETL と DWH も含む場合を扱う
- DWH にしかないデータを洗い出す。元のシステムで消えた過去の明細、手で直した値、手入力のマスタ
- 部門の担当者が置いた Excel や CSV を、データの元として数える。一体型の BI では、ファイルの差し替えだけで集計が変わる運用が残りやすい
- 画面で作った ETL の定義を書き出せるか、DWH のデータをファイルに書き出せるかを確かめる
- レポートを、画面で見る分析と、罫線や位置まで決まった帳票に分ける。帳票は Quick のページ分割レポートか、別の帳票ツールかを早めに試して決める
- グループウェアや業務システムに埋め込んだ画面と、URL を直接配っているレポートを洗い出す
- 付属のテンプレートで作ったレポートは、計算の中身を書き出す。新しい側には同じテンプレートがない
- 期限で終わるのが、使用権か保守だけかを確かめる。分からない間は、使用権がなくなる前提で進める
- 契約の終了後にデータを取り出せるか、取り出しの形式と費用を確かめる
- 期限から逆算する。解約の通知の期限は、契約の終了日より前にあることが多い
- 作り直しになる前提で見積もる。Quick の BI 移行機能の対象は Tableau と Power BI
- 移さないものを決める。使われていないレポートの廃止、似たレポートの統合

**表**: 棚卸しの項目（レポート、利用者、閲覧回数、元データ、計算式、権限、配信、移行の判断）

## 2. 全体の構成（800 字）

**図**:

```mermaid
flowchart LR
  E["ERP（S/4HANA）"] -- "Glue（OData）" --> R["S3（Raw）"]
  A["周辺の業務システム"] -- "Glue / DMS" --> R
  B["既存 BI"] -. "ファイル（過去データは 1 回、照合用は月次）" .-> R
  R -- "dbt + Athena" --> I["Iceberg（Silver / Gold）"]
  I --> Q["Quick Sight（SPICE）"]
```

- 既存 BI と AWS をつながない理由: 元データは元システムにある。既存 BI から要るのは過去データと照合用の集計だけで、どちらもファイルで足りる
- つながないことで失うもの: 既存のマートの写しで先にレポートを作る方法と、日次の自動照合

- 各サービスの役割と、最初は入れないもの（Redshift、AWS Context）
- Gold の列の定義を、データとレポートの間の約束にする

## 3. 元システムから取り込む（1,200 字）

- 既存 BI が元システムのどの表やビューを使っているかを一覧にし、取り込む対象の下書きにする
- 受け取ったデータは加工せず Raw に残す。変換に失敗しても、元システムから取り直さずに済む

**表**: S/4HANA（自社管理またはプライベートクラウド）からの取り込み方

| データの性質 | 方式 | 削除の検知 |
|---|---|---|
| 量が多く毎日変わる伝票 | ODP に対応した CDS ビューなどを OData で公開し、差分を取り込む | できる |
| 量が少ないマスタ | 毎日全件を取り込む | 前日との比較で分かる |
| ODP に対応しないもの | 更新日時で絞って取り込む | できない。定期的に全件と照合する |

- SAP の担当者に最初に頼むこと: OData V2 での公開、取り込み専用のユーザー、認証局が発行した証明書、ライセンスと SAP Note 3255746 の確認
- つまずく点
  1. 差分の位置を示すトークンは、自分で保存して次回に渡す
  2. 同じサービスとユーザーで初期化し直すと、以前のトークンが無効になる。開発と本番でユーザーを分ける
  3. 自己署名の証明書は使えない
- OData で公開できない場合の代わり: 元システムの定期ジョブで CSV を出力し、S3 に送る

## 4. テーブルの置き場所: S3 Tables か、通常の S3 上の Iceberg か（1,000 字）

**表**: 比較

| 観点 | S3 Tables | 通常の S3 + Iceberg |
|---|---|---|
| ファイルの保守 | 自動 | 自分で設定する |
| dbt の設定 | catalogs.yml v2（dbt 1.12 で実験的と警告が出る） | 従来の設定で書ける |
| 表の入れ替え | 削除してから作り直す | 名前の変更で切り替える |
| ビュー | 作れない | 作れる |

- 結論: 期限のある移行では通常の Iceberg から始め、S3 Tables は検証を通った表から使う
- 判断の条件: 第 5 章の検証項目をすべて通れば、最初から S3 Tables でもよい

## 5. dbt で S3 Tables を使うときの注意点（1,500 字）

- 必要なバージョン: dbt-athena 1.11.1 以降、dbt 1.12 以降と `use_catalogs_v2`

```yaml
# catalogs.yml
catalogs:
  - name: lake
    type: s3_tables
    table_format: iceberg
    config:
      athena:
        catalog_database: s3tablescatalog/my-table-bucket
```

- 使えるもの: table、incremental（append / merge）、snapshot
- つまずく点
  1. incremental の `--full-refresh` が失敗する（dbt-athena 1.11.3 の実装で原因を確認）。表を削除してから通常の実行で作り直す
  2. table は削除してから作り直すので、表が存在しない時間ができる。SPICE の更新は dbt の完了後に始める
  3. ビューを作れない。中間のモデルは ephemeral か table にするか、通常の Glue のデータベースに置く
  4. seed と Python モデルは使えない。名前空間は先に作っておく
  5. ワークグループで SSE-KMS / CSE-KMS の暗号化を有効にしていると、書き込みができない
  6. 表名と列名は小文字だけにする
- **検証項目**: 初回の作成、merge の再実行、列の追加、作り直し、SPICE への取り込み、Lake Formation の権限

## 6. 権限の設計（800 字）

- ETL と分析者は Lake Formation、レポートの閲覧者は Quick の行レベルセキュリティ
- 閲覧者の ID を Lake Formation まで渡す方式を選ばない理由: SPICE、カスタム SQL、メールレポート、ファイル出力が使えなくなる
- 部署と権限の対応表を 1 つにする
- 既存の権限を、機能・メニュー・レポート・テーブルの単位に分けて書き出し、新しい側のどの仕組みに置き換えるかを決める

## 7. 移行の順番（1,500 字）

**図**: 10 か月の例（残り月数で書く）

| 残り | やること | 終わりの条件 |
|---|---|---|
| 10〜9 か月 | 棚卸し、新規作成の凍結、土台、難所の検証 | 移すレポートと ETL の一覧、テーブルの置き場所が決まった。量の多い 1 項目を、元システムから差分で取り込めた |
| 9〜8 か月 | 元システムからの取り込みを全領域で始める。DWH にしかない過去データをファイルで S3 に退避する。最初の 1 領域を ETL からレポートまで通す | 退避したデータの件数と合計が DWH と一致した。1 領域が新しい ETL で動いている |
| 8〜4 か月 | 領域ごとに ETL とレポートを作り直す | 全領域の Gold が新しい ETL から作られている |
| 4〜2 か月 | 並行稼働と照合。月次の締めを 2 回通す | 差異の理由をすべて説明できる |
| 2〜0 か月 | 既存の ETL を試しに止める。閲覧の停止、最後の差分の退避、解約 | 既存の ETL を止めても、新しい側がすべて動く |

- 最初の領域は、ERP と周辺の業務システムの両方を使うものを選ぶ。ただし、締めに直結する帳票は後に回す
- 残り 4 か月の時点で ETL が終わっていない領域は、期限に間に合わない危険がある。移す範囲を減らすか、契約の短期延長を判断する
- 契約の延長の可否と費用は、最初の月に確かめておく
- 遅れたときに削る順番: 使用頻度の低いレポート → 見た目の再現 → S3 Tables。照合は削らない

## 8. 新旧の数字を照合する（800 字）

- 既存 BI の集計結果を CSV で出力して S3 に置き、件数、合計、主要な切り口ごとの合計を dbt のテストで比べる。頻度は月次と、締めの直後
- 両方の抽出の時点をそろえる。元システムの更新中に取ると、正しくても一致しない
- 差異の分類: 元データの時点の違い、丸め、計算式の違い、既存 BI 側の誤り
- 誤りが見つかったときに、どちらを正とするかを業務の責任者と先に決める

## 9. 移行が終わってからやること（400 字）

- S3 Tables への切り替え、Redshift の要否の判断
- AWS Context: 2026 年 12 月時点で東京は未対応。移行中に書いた指標の定義が、そのまま材料になる

## まとめ（200 字）

## 参考資料

- [AWS Glue の SAP OData への対応](https://docs.aws.amazon.com/glue/latest/dg/sap-odata-support.html)
- [SAP OData の差分の取り込み](https://docs.aws.amazon.com/glue/latest/dg/sap-odata-incremental-transfers.html)
- [SAP OData の ODP 以外の取り込み](https://docs.aws.amazon.com/glue/latest/dg/sap-odata-non-odp-services.html)
- [SAP OData の接続と証明書](https://docs.aws.amazon.com/glue/latest/dg/sap-odata-connectivity-vpc-connection.html)
- [Amazon S3 Tables のデータセットの作成（Quick）](https://docs.aws.amazon.com/quick/latest/userguide/create-a-data-set-s3-tables.html)
- [Athena への接続と ID の引き継ぎ（Quick）](https://docs.aws.amazon.com/quick/latest/userguide/athena.html)
- [Athena から S3 Tables を使うときの制限](https://docs.aws.amazon.com/athena/latest/ug/gdc-register-s3-table-bucket-cat.html)
- [Athena から S3 Tables を参照する（小文字の制限）](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-integrating-athena.html)
- [dbt の Athena の設定](https://docs.getdbt.com/reference/resource-configs/athena-configs)
- [dbt-adapters の Issue #2368（full refresh の失敗）](https://github.com/dbt-labs/dbt-adapters/issues/2368)
- [dbt-adapters の Issue #2388（seed の失敗）](https://github.com/dbt-labs/dbt-adapters/issues/2388)
- [Quick の BI 移行機能](https://aws.amazon.com/about-aws/whats-new/2026/12/quick-bi-migration-skill/)
- [AWS Context の対応リージョン](https://aws.amazon.com/data/context/features/)
