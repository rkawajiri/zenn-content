---
title: "会社の ID 管理との連携（IdP）"
---

この章では、会社の ID 管理の仕組み（IdP）と Identity Center をつなぎ、社員が会社の ID で AWS にログインできるようにします。接続の仕組み、Entra ID とつなぐ手順、IdP のグループを使えない場合の選択肢、グループの命名、許可セットと割り当ての Terraform での管理、入社・異動・退職の流れを扱います。IdP や Identity Center が使えないときの緊急用のアクセスと、ルートユーザーの扱いは、次の第 13 章で扱います。

AWS 専用のユーザーとパスワードが残っていると、退職した人のアクセスを止め忘れたり、パスワードの使い回しから侵入されたりします。会社の ID に寄せておけば、IdP でアカウントを止めるだけで、AWS にもログインできなくなります。

Identity Center の構成要素（ID ソース、許可セット、割り当て）は第 6 章で説明しました。この章はその続きです。

## 接続の仕組み

外部の IdP と Identity Center は、2 つの仕組みでつながります。

| 仕組み | 役割 |
|---|---|
| SAML | ログイン。ユーザーは IdP で認証し、その結果を Identity Center が受け取る |
| SCIM | 同期。IdP のユーザーとグループを、Identity Center に自動で作成・更新・削除する |

```mermaid
flowchart LR
  I["IdP（Entra ID など）"] -- "SCIM：ユーザーとグループの同期" --> C["Identity Center"]
  I -- "SAML：ログイン" --> C
  C --> P["許可セット"]
  P --> A1["各アカウント"]
```

SAML だけでもログインはできますが、その場合はユーザーを Identity Center に手で作る必要があります。SCIM も設定し、ユーザーとグループの管理を IdP に任せます。

IdP ごとの違い（グループを同期できるかなど）は、第 6 章の表のとおりです。この章の手順は Entra ID を中心に書き、ほかの IdP は違う点だけを書きます。

## Entra ID とつなぐ手順

Entra ID の場合、手順は次のとおりです（[Microsoft のチュートリアル](https://learn.microsoft.com/en-us/entra/identity/saas-apps/aws-single-sign-on-provisioning-tutorial)、2026 年 12 月時点）。作業には、Identity Center を管理できる権限と、Entra ID でエンタープライズアプリケーションを設定できる権限の両方が必要です。

1. Entra ID のギャラリーから、AWS IAM Identity Center のエンタープライズアプリケーションを追加する
2. SAML のシングルサインオンを設定する。Entra ID のフェデレーションのメタデータを Identity Center に、Identity Center のメタデータを Entra ID に登録する
3. Identity Center の ID ソースを「外部 ID プロバイダー」に変更する
4. Identity Center の設定で自動プロビジョニングを有効にし、SCIM のエンドポイントとアクセストークンを控える
5. Entra ID のアプリケーションの「プロビジョニング」の画面に、エンドポイントとトークンを入力し、接続をテストする
6. 同期の範囲を「割り当てたユーザーとグループだけ」にし、AWS を使うグループをアプリケーションに割り当てる
7. プロビジョニングを開始し、ログでユーザーとグループが同期されたことを確かめる
8. Entra ID の条件付きアクセスで、このアプリケーションへのログインに MFA を必須にする。条件付きアクセスには Entra ID P1 のライセンスが必要です。ない場合は、無料の「セキュリティの既定値群」を有効にして、すべてのユーザーに MFA を求めます（[セキュリティの既定値群](https://learn.microsoft.com/en-us/entra/fundamentals/security-defaults)、2026 年 12 月時点）

同期について、次の点に注意します。

- 同期はおよそ 40 分ごとに行われる。IdP でグループに人を足しても、すぐには AWS に反映されない
- 入れ子になったグループの中のユーザーは同期されない。同期されるのは、アプリケーションに割り当てたグループの直接のメンバーだけ（[Entra ID のプロビジョニングの仕組み](https://learn.microsoft.com/en-us/entra/identity/app-provisioning/how-provisioning-works)、2026 年 12 月時点）
- SCIM のアクセストークンの有効期限は 1 年。期限の 90 日前から、Identity Center のコンソールと AWS Health で通知が出る。期限が切れると同期が止まる（[自動プロビジョニング](https://docs.aws.amazon.com/singlesignon/latest/userguide/provision-automatically.html)、2026 年 12 月時点）

トークンの更新は忘れやすい作業です。第 23 章の定期作業の一覧に入れておきます。

ほかの IdP の場合、Okta はグループの同期に Group Push を使います。Google Workspace はユーザーは同期できますが、グループは同期できないため、次の節の選択肢を使います。

### Identity Center のディレクトリから切り替える場合

第 10 章で Identity Center のディレクトリにユーザーを作って始めた場合も、後から外部の IdP に切り替えられます。外部の IdP から SCIM で自動同期するようにした後は、Identity Center のコンソールでユーザーを追加したり編集したりできなくなり、ユーザーは IdP の側で作ります（[自動プロビジョニング](https://docs.aws.amazon.com/singlesignon/latest/userguide/provision-automatically.html)、2026 年 12 月時点）。切り替えても、Identity Center にあるユーザー、グループ、メンバーシップ、割り当ては残ります（[ID ソースを変更するときの注意](https://docs.aws.amazon.com/singlesignon/latest/userguide/manage-your-identity-source-considerations.html)、2026 年 12 月時点）。

ただし、切り替えた後の割り当てが効くのは、IdP から届くユーザー名が、Identity Center にあるユーザー名と一致する場合だけです。切り替えの前に、両方のユーザー名の形式（メールアドレスかどうかなど）をそろえておきます。切り替えた時点でログインしているセッションは、自動では切れず、セッションの長さの上限まで続きます。

## IdP のグループを使えない場合

IdP のグループを AWS の権限に使えない状況は、主に 2 つあります。

- IdP は別の部署が管理していて、AWS 用のグループを自由に作れない
- Google Workspace のように、グループを同期できない IdP を使っている

どちらの場合も、次の選択肢があります。

| 選択肢 | やり方 | 向いている場合 |
|---|---|---|
| 管理権限の一部を委任してもらう | Entra ID なら、AWS 用のグループだけを入れた管理単位を作り、その範囲のグループ管理者にしてもらう | IdP の管理者と相談できる |
| Identity Center の側でグループを持つ | IdP からはユーザーだけを同期し、グループとそのメンバーは Identity Center で管理する | Google Workspace の場合、委任が難しい場合 |
| 依頼の手順を決めて、都度作ってもらう | グループの作成とメンバーの変更を、IdP の管理者に依頼する | 変更がめったにない場合 |

Entra ID の管理単位の範囲でグループ管理者を割り当てるには、Entra ID P1 または P2 のライセンスが必要です（[Entra ID のロールの割り当て](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/manage-roles-portal)、2026 年 12 月時点）。

この本では、まず委任を依頼し、難しければ Identity Center の側でグループを持つことを勧めます。Identity Center の側でグループを持つ場合、ユーザーの削除は IdP から同期されるため、退職した人がログインできなくなる点は変わりません。ただし、異動のときのグループの付け替えは、自分で行う必要があります。

IdP の管理者に委任を依頼するときは、次のような説明を添えます。

```text
AWS のアクセス管理のため、Entra ID に「AWS_」で始まるグループを作り、
そのメンバーの管理を情報システム担当に任せていただけないでしょうか。

- 対象は、AWS 用のグループを入れた管理単位の中だけです
- ユーザーの作成・削除は、これまでどおり貴部署で行っていただきます
- 退職者は、Entra ID でアカウントを止めれば AWS にもログインできなくなります
```

## グループの設計と命名

グループの名前から、どのアカウントにどの権限で入れるかが分かるようにします。この本では、次の形式を使います。

```text
AWS_<アカウントのまとまり>_<許可セット>
```

| グループ | 許可セット | 割り当てるアカウント |
|---|---|---|
| AWS_Workloads-Prod_ReadOnly | ReadOnly | Workloads の Prod のすべて |
| AWS_Workloads-SDLC_PowerUser | PowerUser | Workloads の SDLC のすべて |
| AWS_Security_ReadOnly | ReadOnly | すべてのアカウント |
| AWS_Platform_Admin | Admin | Infrastructure と Security のアカウント |
| （グループではなく個人） | OrgAdmin | 管理アカウントだけ |

許可セットの分け方は第 6 章で決めました。管理アカウントの OrgAdmin は、第 6 章のとおりグループではなく個人に割り当て、割り当てる人を最小限にします。一人で管理している場合でも、日常の作業には AWS_Platform_Admin のグループを使い、管理アカウントに入るのは組織の設定を変えるときだけにします。

## 許可セットと割り当てを Terraform で管理する

第 6 章では、1 つのグループを 1 つのアカウントに割り当てる例を書きました。アカウントが増えると、割り当ての数は「グループ × アカウント」で増えていきます。Terraform では、上の表をそのままデータとして書き、そこから割り当てを作ります。`local.instance_arn` と `local.identity_store_id` は第 6 章の例と同じものです。許可セットは、第 6 章の例と違い、`for_each` で名前（ReadOnly、PowerUser など）をキーにして `aws_ssoadmin_permission_set.this` として作っている前提です。

```hcl
locals {
  # グループ名 => 許可セットと、割り当てるアカウントの一覧
  assignments = {
    "AWS_Workloads-Prod_ReadOnly" = {
      permission_set = "ReadOnly"
      accounts       = ["666666666666", "777777777777"]
    }
    "AWS_Workloads-SDLC_PowerUser" = {
      permission_set = "PowerUser"
      accounts       = ["888888888888"]
    }
  }

  # グループとアカウントの組み合わせを 1 件ずつに展開する
  assignment_pairs = merge([
    for group, a in local.assignments : {
      for account in a.accounts :
      "${group}/${account}" => {
        group          = group
        permission_set = a.permission_set
        account        = account
      }
    }
  ]...)
}

data "aws_identitystore_group" "this" {
  for_each          = local.assignments
  identity_store_id = local.identity_store_id

  alternate_identifier {
    unique_attribute {
      attribute_path  = "DisplayName"
      attribute_value = each.key
    }
  }
}

resource "aws_ssoadmin_account_assignment" "this" {
  for_each = local.assignment_pairs

  instance_arn       = local.instance_arn
  permission_set_arn = aws_ssoadmin_permission_set.this[each.value.permission_set].arn
  principal_id       = data.aws_identitystore_group.this[each.value.group].group_id
  principal_type     = "GROUP"
  target_id          = each.value.account
  target_type        = "AWS_ACCOUNT"
}
```

`local.instance_arn` と `local.identity_store_id` の取得、`aws_ssoadmin_permission_set.this` の定義は、第 6 章の例と同じです。この例では、グループは IdP から同期されたものを名前で参照しています。Identity Center の側でグループを持つ場合は、`aws_identitystore_group` のリソースでグループそのものも Terraform で作れます。

割り当てる先のアカウントを ID で並べる代わりに、OU の中のアカウントを Organizations のデータソースで取得することもできます。その場合、アカウントを OU に足すと、次の apply で割り当ても増えます。

## 入社・異動・退職の流れ

IdP とつないだ後は、AWS へのアクセスは IdP のグループで決まります。

| 出来事 | IdP でやること | AWS で起きること |
|---|---|---|
| 入社 | ユーザーを作り、職務に合うグループに入れる | 同期の後、割り当てられたアカウントに入れるようになる |
| 異動 | グループを付け替える | 同期の後、権限が変わる |
| 退職 | ユーザーを止める | 同期の後、Identity Center のユーザーも無効になる。止めた後は新しくログインできない |

退職のときに AWS の側でやることがない状態にするには、IAM ユーザーとアクセスキーを残さないことが前提になります。IAM ユーザーから Identity Center に移る手順は第 15 章で扱います。

同期には時間がかかり、ログイン中のセッションはセッションの長さの上限まで続きます。すぐにアクセスを止める必要がある場合（懲戒解雇など）は、IdP でユーザーを止めたうえで、Identity Center のコンソールでそのユーザーのセッションを取り消します。

誰がどのグループに入っているかは、四半期に 1 回などの間隔で見直します。手順は第 23 章で扱います。

## チェックリスト

### 接続の前

- [ ] IdP の管理者と、Identity Center の管理者（自分）の作業範囲を決めた
- [ ] IdP のグループを使えるか確かめ、使えない場合の選択肢を決めた
- [ ] グループの命名と、グループ・許可セット・アカウントの対応表を作った
- [ ] Identity Center のディレクトリから切り替える場合、ユーザー名の形式をそろえた

### 接続の後

- [ ] SAML でログインでき、SCIM でユーザーとグループが同期された
- [ ] SCIM のトークンの期限を、定期作業の一覧に入れた
- [ ] 許可セットと割り当てを Terraform で管理し始めた
- [ ] 退職者を IdP で止めると、AWS にもログインできなくなることを確かめた

次の第 13 章では、IdP や Identity Center が使えないときの緊急用のアクセスと、ルートユーザーの扱いを決めます。
