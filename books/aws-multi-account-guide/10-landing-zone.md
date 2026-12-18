---
title: "ランディングゾーンの構築"
---

この章では、第 8 章で決めた事項と第 9 章の OU ツリーをもとに、組織の土台を作ります。管理アカウントの準備、Organization の作成、Control Tower のランディングゾーンの作成、委任管理者の設定、作った後の確認までを、作業の順に書きます。

ランディングゾーンの作成は、一度始めると完了するまで待つ必要があり、途中で設定を変えにくい作業です。ホームリージョンのように後から変えられない設定もあります。この章の手順は、作業を始める前に一度通して読み、決めた値を手元にそろえてから始めることを勧めます。

## 作業の流れ

```mermaid
flowchart TD
  A["管理アカウントの準備"] --> B["Organization の作成"]
  B --> C["ランディングゾーンの作成"]
  C --> L["Identity Center でのログインに切り替え"]
  L --> D["OU の作成と登録"]
  D --> E["委任管理者の設定"]
  E --> F["作った後の確認"]
```

既存の Organization がある場合は、「Organization の作成」を飛ばし、後半の「既存の Organization がある場合」を先に読んでください。

## 管理アカウントの準備

どのアカウントを管理アカウントにするか、ルートユーザーを誰がどう守るかは、第 8 章で決めてあります。ここでは決めたとおりに設定します。

1. 管理アカウントにする新しいアカウントを作る。ルートユーザーのメールアドレスは、第 8 章で決めたグループのアドレスにする
2. ルートユーザーに MFA を設定する（キーの数と保管は第 8 章で決めたとおり）
3. 代替の連絡先（請求、運用、セキュリティ）を設定する
4. 請求の設定をする。支払い方法と、請求書の送付先を確認する
5. IAM ユーザーは作らない。Organization とランディングゾーンの作成はルートユーザーで行い、ランディングゾーンができたら Identity Center でのログインに切り替える

ルートユーザーで作業するのは、ランディングゾーンができるまでの短い間だけです。第 2 章で書いたとおり、日常の作業にルートユーザーを使い続けることはしません。

## Organization の作成

組織は、管理アカウントの Organizations のコンソールで作ることを勧めます。2026 年 7 月 10 日以降にコンソールで作った組織には、組織からの離脱とアカウントの閉鎖を禁止する SCP が、Root に自動で付きます。CLI や Terraform、CloudFormation で作った組織や、それより前に作った組織には付きません。その場合は同じ SCP を自分で付けます（例は第 16 章）。

作ったら、次の 2 点を確かめます。

- 組織の機能セットが「すべての機能」になっている（第 4 章）
- Root に、離脱と閉鎖を禁止する SCP が付いている

## ランディングゾーンを作る

Control Tower のコンソールで、ランディングゾーンを作ります。ここで決める主な項目は、ホームリージョンと管理対象のリージョン、サービスの統合、統合で使うアカウント、ログの保管期間です。

### ホームリージョンと管理対象のリージョン

ホームリージョンは、Control Tower のコンソールを開いているリージョンになります。第 8 章で決めたリージョン（多くの場合は東京）でコンソールを開いてから作業を始めます。ホームリージョンは後から変えられません。Identity Center を先に有効にしている場合は、そのリージョンとホームリージョンを同じにする必要があります。

管理対象のリージョンは、後から足したり外したりできます。最初は実際に使うリージョンだけにします。使わないリージョンでの操作を禁止する設定は第 16 章で扱います。

### サービスの統合を選ぶ

ランディングゾーンのバージョン 4.0 では、次の 5 つの統合を、それぞれ有効にするか選べます（[ランディングゾーンの設定](https://docs.aws.amazon.com/controltower/latest/userguide/lz-api-launch.html)、2026 年 12 月時点）。

| 統合 | 有効にすると | 無効にした場合に自分で用意するもの | この本の推奨 |
|---|---|---|---|
| Config | 登録したアカウントで Config の記録を有効にし、検出のコントロールを使えるようにする | 各アカウントの Config の記録 | 有効にする |
| CloudTrail（ログの集約） | 組織の証跡を作り、ログを Log Archive に集める | 組織の証跡と保管先のバケット | 有効にする |
| セキュリティ担当のロール | Security Tooling（Audit）から各アカウントに入るロールを作る | 調査用のロール | 有効にする |
| Identity Center | Identity Center を設定し、グループと許可セットを入れたディレクトリを作る | Identity Center の有効化 | 有効にする（作られるグループと許可セットは使わない） |
| Backup | 組織のバックアップの仕組みを用意する | バックアップの設定 | 必要になってから |

統合の間には依存関係があります。Config の統合を外すと、セキュリティ担当のロール、Identity Center、Backup の統合も外す必要があります。第 7 章で書いたとおり、Config の統合を外すと Account Factory や検出のコントロールも使えなくなるため、この本では Config の統合は有効にする前提で進めます。

Identity Center の統合を有効にすると、Control Tower が自分用のグループと許可セットを作ります。この本では、許可セットと割り当てを Terraform で自分で管理するので（第 12 章）、Control Tower が作ったグループには人を入れず、そのままにしておきます。Identity Center を最初から自分で管理したい場合は、この統合を外す方法もあります。外した場合、Control Tower は自分の管理に必要なロールとポリシーだけを作ります。後から外しても、それまでに Control Tower が作ったユーザー、グループ、許可セットは消えないので、使わないものは自分で消します（[Identity Center を自分で管理する場合](https://docs.aws.amazon.com/controltower/latest/userguide/sso-guidance.html)、2026 年 12 月時点）。

費用について、Control Tower 自体に料金はかかりません。かかるのは、Control Tower が有効にした各サービスの料金です（[Control Tower の料金](https://docs.aws.amazon.com/controltower/latest/userguide/pricing.html)、2026 年 12 月時点）。料金のページでは、次の 2 点が注意として挙げられています。

- 作っては消すような一時的なリソースが多いアカウントでは、Config の費用が増えることがある
- 自分で作った証跡と、Control Tower の証跡の両方があると、CloudTrail の料金が二重にかかることがある

Config の費用の抑え方は第 22 章で扱います。第 2 章でアカウントごとに作った証跡は、Control Tower の証跡ができてログが届いていることを確かめてから止めます。

### 統合で使うアカウント

CloudTrail の統合ではログを保管するアカウント（Log Archive）を、セキュリティ担当のロールの統合では監査用のアカウント（Security Tooling）を指定します。Control Tower に新しく作らせることも、既存のアカウントを指定することもできます。

統合で使うアカウントは、Root の直下にある同じ OU に置く必要があります。管理アカウントは除きます。この本では、第 9 章のとおり Security OU を作り、そこに Log Archive と Security Tooling を置きます。第 13 章で作る break-glass のアカウントも、同じ Security OU に置きます。

### ログの保管期間

Control Tower が作るログのバケットには、ログ本体とアクセスログのそれぞれに保管期間（日数）を設定できます。最小は 1 日で、ドキュメントの例では 365 日が使われています。何日にするかは、社内の規程や、取引先から求められる期間に合わせて決めます。決まっていなければ、まず 1 年にしておき、後で見直します。

ログを誰にも消せないようにしたい場合、S3 Object Lock のコンプライアンスモードを使うと、ルートユーザーでも保管期間中は削除できなくなります（[S3 Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html)、2026 年 12 月時点）。ただし、Control Tower が管理するバケットの設定を自分で変えるとドリフトの原因になります。Object Lock が必要な場合は、ランディングゾーン 4.0 で使えるようになった、自分で用意したバケットを保管先に指定する方法を検討します（[自分で用意したバケットの使用](https://docs.aws.amazon.com/controltower/latest/userguide/custom-logging-bucket.html)、2026 年 12 月時点）。この場合、そのバケットは Control Tower のコントロールの対象外になり、バケットはホームリージョンに置く必要があります。

## Identity Center でのログインに切り替える

ランディングゾーンができたら、Identity Center の組み込みのディレクトリに自分のユーザーを作り、MFA を登録します。次に、第 6 章の OrgAdmin の許可セットを作り、管理アカウントで自分のユーザーに直接割り当てます。アクセスポータルから管理アカウントとメンバーアカウントにログインできることを確かめたら、ルートユーザーからログアウトし、以降の作業は Identity Center のユーザーで行います。会社の IdP をつなぐのは第 12 章です。

## OU を作って登録する

ランディングゾーンができたら、第 9 章で「最初に作る」とした OU を作ります。Control Tower のコンソールから OU を作ると、作った OU は Control Tower に登録され、コントロールが適用されます。

| OU | 作成と登録 |
|---|---|
| Security | ランディングゾーンの作成時にできている（または作成時に指定した OU） |
| Infrastructure、その下の Prod と SDLC | Control Tower のコンソールで作る |
| Workloads、その下の Internal と、さらにその下の Prod と SDLC | Control Tower のコンソールで作る |
| Sandbox、Policy Staging | Control Tower のコンソールで作る |
| Suspended | Organizations で作り、Control Tower には登録しない。すべての操作を拒否する SCP を付ける（第 16 章） |

Organizations のコンソールで作った OU は、Control Tower に登録されません。後から登録することもできますが、最初から Control Tower のコンソールで作るほうが手間がかかりません。

続いて、Infrastructure の Prod に、共通の基盤用のアカウント（この本では shared-services と呼びます）を Account Factory で作ります。Terraform の実行環境（第 11 章）と、Identity Center の委任管理者をこのアカウントに置きます。

## 委任管理者を設定する

第 4 章で書いたとおり、委任できるサービスは管理アカウントで直接使わず、メンバーアカウントに委任します。次のサービスは、いずれも委任管理者に対応しています（[Organizations と連携するサービス](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_integrate_services_list.html)、2026 年 12 月時点）。

| サービス | 委任先 | 扱う章 |
|---|---|---|
| Security Hub CSPM | Security Tooling | 第 14 章 |
| GuardDuty | Security Tooling | 第 14 章 |
| Inspector | Security Tooling | 第 14 章 |
| IAM Access Analyzer | Security Tooling | 第 14 章、第 19 章 |
| Config（アグリゲーター） | Security Tooling | 第 14 章 |
| Firewall Manager | Security Tooling | 第 17 章 |
| IAM（ルートアクセスの管理） | Security Tooling | 第 13 章 |
| Identity Center | shared-services | 第 12 章 |
| CloudFormation StackSets | shared-services | 第 11 章 |
| Backup | shared-services | 第 23 章 |

この章では、委任の登録だけを行います。各サービスの有効化と設定は、表の右の章で行います。委任の登録は管理アカウントから行う必要があります。

GuardDuty の委任管理者はリージョンごとに設定します。使うリージョンのすべてで、同じアカウントを委任管理者にします。

## 既存の Organization がある場合

既存の Organization に Control Tower を入れる場合は、管理アカウントで Control Tower のランディングゾーンを作ります。新しい管理アカウントは必要ありません。始める前に、第 4 章の点検表で、既存の組織の状態を確かめておきます。

作った後は、既存の OU とアカウントを Control Tower に登録します。既存のアカウントを登録する前提条件と手順は、第 15 章で扱います。

すぐに登録できない OU があれば、登録せずに、OU に直接コントロールを有効にする方法（第 7 章）を先に使います。移行全体の進め方は第 15 章で扱います。

## 作った後の確認

| 確認すること | どこで見るか |
|---|---|
| ランディングゾーンの状態が正常で、ドリフトがない | Control Tower のダッシュボード |
| 作った OU が登録済みになっている | Control Tower の組織の画面 |
| Log Archive のバケットに、各アカウントの CloudTrail のログが届いている | Log Archive の S3 |
| Root に、離脱と閉鎖を禁止する SCP が付いている | Organizations のポリシーの画面 |
| 委任管理者が登録されている | 各サービスの設定画面、または `aws organizations list-delegated-administrators` |
| ルートユーザーで作業していない | 管理アカウントの CloudTrail で、ルートユーザーの操作がないこと |

## ランディングゾーンをコンソールで作る理由

AWS プロバイダには、ランディングゾーンを作るリソース `aws_controltower_landing_zone` があります。設定は、ランディングゾーンの設定を書いた JSON（マニフェスト）とバージョンで指定します。作成、変更、削除のそれぞれに最大 120 分かかる前提で作られています。

この本では、ランディングゾーンはコンソールで作ります。一度作れば頻繁に変えるものではなく、作成中の失敗をコンソールで確かめながら進めるほうが安全だからです。Terraform で管理したくなった場合は、作ったランディングゾーンを後から `import` で取り込めます。取り込みの手順は AWS プロバイダのドキュメントで確かめてください。

## Control Tower を使わない場合（コラム）

Control Tower を使わない場合は、この章で Control Tower に任せたものを自分で作ります。

| Control Tower が作るもの | 自分で作る方法 |
|---|---|
| 組織の証跡と、Log Archive のバケット | Organizations の組織の証跡と、S3 のバケット（Terraform） |
| 各アカウントの Config の記録 | StackSets で各アカウントに配る（第 11 章） |
| Security Tooling から各アカウントへのロール | StackSets で各アカウントに配る |
| OU ごとのコントロール | SCP（第 16 章）と、Config ルールや Security Hub CSPM の標準（第 14 章） |
| Account Factory | Organizations でのアカウント作成と、ベースラインの配布（第 18 章） |

## チェックリスト

### 作成前

- [ ] 第 8 章の決定事項（管理アカウント、ホームリージョン、使うリージョン）がそろっている
- [ ] 管理アカウントのルートユーザーに、セキュリティキーを 2 つ登録した
- [ ] 代替の連絡先と請求の設定をした
- [ ] 使う統合と、ログの保管期間を決めた

### 作成後

- [ ] Root に、離脱と閉鎖を禁止する SCP が付いている
- [ ] ランディングゾーンが正常で、ドリフトがない
- [ ] 第 9 章の最初に作る OU を作り、Suspended 以外を Control Tower に登録した
- [ ] shared-services のアカウントを作った
- [ ] 委任管理者を登録した
- [ ] Log Archive にログが届いていることを確かめた
- [ ] Identity Center でログインできることを確かめ、ランディングゾーンの作成後はルートユーザーで作業していない

次の第 11 章では、ここで作った組織の設定を Terraform で管理するための準備をします。
