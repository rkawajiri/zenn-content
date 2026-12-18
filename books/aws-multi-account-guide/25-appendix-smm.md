---
title: "付録 A: セキュリティ成熟度モデルと本の章の対応表"
---

この付録では、AWS が公開しているセキュリティ成熟度モデルの項目と、この本の章の対応をまとめます。自社の取り組みが成熟度モデルのどの段階まで進んでいるかを確かめたり、ある項目をこの本のどこで扱っているかを引いたりするときに使います。

## セキュリティ成熟度モデル

AWS のセキュリティ成熟度モデル（[AWS Security Maturity Model](https://cloud.smm.security.aws.dev/)）は、AWS でのセキュリティの取り組みを、段階ごとに並べたものです。2026 年 12 月時点の版は v3.3.0 で、次の 4 つの段階があります。

| 段階 | 中身 |
|---|---|
| Quick Wins | すぐに始められ、効果の大きい対策 |
| Foundational | 組織として守るための土台 |
| Efficient | 仕組みにして、効率よく回す |
| Optimized | さらに高い水準を目指す |

この本の 4 段階（はじめに）は、この段階を一人で進める規模に合わせて組み直したものです。

| この本の段階 | 主に対応する成熟度モデルの段階 |
|---|---|
| 1. 最初の対策（第 2 章） | Quick Wins |
| 2. 組織の土台（第 8〜14 章） | Quick Wins の残りと Foundational |
| 3. ルールで防ぐ（第 15 章） | Foundational |
| 4. 仕組み化と運用（第 17 章、第 22〜24 章） | Foundational の残りと Efficient の一部 |

成熟度モデルでは、マルチアカウントの構成（Adopt a multi-account structure）と、SCP と RCP による制限（Set guardrails with SCPs and RCPs）は、どちらも Foundational の項目です。一方、脅威の検出（Detect active threats）とセキュリティの態勢の評価（Evaluate cloud security posture）は Quick Wins に入っています。この本が「検出から始め、予防で塞ぐ」順番で進めるのは、この並びに沿っています。

## 対応表の見方

表の項目名は、成熟度モデルの英語の項目名です。項目の詳しい説明は、公式サイトで確かめてください。区分は次の 3 つです。

| 区分 | 意味 |
|---|---|
| 扱う | この本の章で、手順や判断の基準まで扱っている |
| 一部 | 関係する内容に触れているが、項目の全体は扱っていない |
| 範囲外 | この本では扱っていない |

## Quick Wins

| 項目 | 章 | 区分 |
|---|---|---|
| Assign account security contacts | 第 2 章、第 10 章 | 扱う |
| Select Regions and block the rest | 第 2 章、第 15 章 | 扱う |
| Evaluate cloud security posture | 第 2 章、第 13 章 | 扱う |
| Enforce multi-factor authentication | 第 2 章、第 12 章 | 扱う |
| Protect the root account | 第 2 章、第 8 章、第 12 章 | 扱う |
| Centralize identity and federate access | 第 6 章、第 12 章 | 扱う |
| Clean up unintended and unused access | 第 2 章、第 14 章、第 22 章 | 扱う |
| Detect active threats | 第 2 章、第 13 章 | 扱う |
| Audit account activity | 第 2 章、第 10 章 | 扱う |
| Set billing and cost-anomaly alarms | 第 2 章、第 21 章 | 扱う |
| Close risky open administration ports | 第 2 章 | 扱う |
| Block public access to storage | 第 2 章、第 15 章 | 扱う |
| Analyze data security posture | 第 2 章 | 一部 |
| Act on critical security findings | 第 13 章 | 扱う |
| Protect web applications | 第 2 章 | 一部 |

## Foundational

| 項目 | 章 | 区分 |
|---|---|---|
| Identify security and regulatory requirements | 第 8 章 | 一部 |
| Build a cloud security training plan | なし | 範囲外 |
| Establish AI security governance and a model inventory | 第 20 章 | 一部 |
| Inventory assets and monitor configuration changes | 第 10 章、第 13 章、第 17 章 | 扱う |
| Set guardrails with SCPs and RCPs | 第 5 章、第 15 章 | 扱う |
| Use temporary credentials instead of access keys | 第 11 章、第 12 章、第 14 章 | 扱う |
| Enforce IMDSv2 on EC2 instances | 第 15 章 | 一部 |
| Triage GuardDuty findings and enable protection plans | 第 13 章 | 扱う |
| Manage infrastructure vulnerabilities | 第 13 章 | 一部 |
| Manage application vulnerabilities | なし | 範囲外 |
| Limit network access with least-privilege security groups | 第 16 章 | 一部 |
| Deploy anti-malware / EDR where you own the OS | なし | 範囲外 |
| Protect data in generative-AI workloads | 第 20 章 | 扱う |
| Segment networks with VPCs | 第 16 章 | 扱う |
| Adopt a multi-account structure | 第 3 章、第 9 章、第 10 章 | 扱う |
| Encrypt data at rest | 第 19 章 | 一部 |
| Back up data and make it immutable | 第 15 章、第 22 章 | 扱う |
| Discover sensitive data | 第 2 章 | 一部 |
| Involve security teams early in development | なし | 範囲外 |
| Keep secrets out of code | なし | 範囲外 |
| Define incident response playbooks | 第 13 章 | 扱う |
| Design for Multi-AZ redundancy | なし | 範囲外 |

## Efficient

| 項目 | 章 | 区分 |
|---|---|---|
| Design a secure architecture | なし | 範囲外 |
| Use infrastructure as code | 第 11 章 | 扱う |
| Define a tagging strategy | 第 17 章、第 21 章 | 扱う |
| Produce compliance reports | なし | 範囲外 |
| Review IAM for least privilege | 第 6 章、第 22 章 | 一部 |
| Secure customer identity | なし | 範囲外 |
| Add custom threat detection | なし | 範囲外 |
| Detect threats against your AI runtime | なし | 範囲外 |
| Run a Security Champions program | なし | 範囲外 |
| Build a DevSecOps pipeline | なし | 範囲外 |
| Adopt agentic penetration testing | なし | 範囲外 |
| Build a golden-image pipeline | なし | 範囲外 |
| Control outbound traffic | 第 16 章 | 一部 |
| Encrypt data in transit | なし | 範囲外 |
| Perform threat modeling | なし | 範囲外 |
| Add custom AWS WAF rules | なし | 範囲外 |
| Add agentic security review to delivery | なし | 範囲外 |
| Mitigate DDoS attacks | なし | 範囲外 |
| Run tabletop exercises | 第 22 章 | 扱う |
| Automate critical playbooks | なし | 範囲外 |
| Investigate security incidents | 第 13 章 | 一部 |
| Arrange managed incident response | 第 8 章、第 23 章 | 一部 |
| Plan for disaster recovery | 第 22 章 | 一部 |

## Optimized

| 項目 | 章 | 区分 |
|---|---|---|
| Share security work and responsibility | 第 23 章 | 一部 |
| Automate evidence gathering for audits | なし | 範囲外 |
| Enforce IAM data perimeters | 第 15 章、第 18 章 | 一部 |
| Build an IAM policy generation pipeline | 第 24 章 | 一部 |
| Grant temporary elevated access | 第 19 章 | 一部 |
| Build threat intelligence | なし | 範囲外 |
| Analyze network flows | なし | 範囲外 |
| Build a vulnerability management team | なし | 範囲外 |
| Enforce zero trust access | なし | 範囲外 |
| Prefer abstract (serverless) services | なし | 範囲外 |
| Establish a red team | なし | 範囲外 |
| Establish a blue team | なし | 範囲外 |
| Add security orchestration and ticketing | なし | 範囲外 |
| Automate correction of configuration drift | 第 11 章、第 22 章 | 一部 |
| Automate multi-Region disaster recovery | なし | 範囲外 |

## 範囲外にした項目

範囲外にした項目の多くは、次の 3 つのどれかに当たります。

- アプリケーションの開発のセキュリティ（脆弱性の管理、DevSecOps、脅威のモデリングなど）。アカウントの構成ではなく、開発の進め方の話になるため
- 監査や認証のための証跡づくり（コンプライアンスのレポート、監査の証跡の自動化）。この本では扱わないことにした（はじめに）
- 専門のチームを前提にしたもの（レッドチーム、ブルーチーム、脅威インテリジェンス）。一人で担当する規模を超えるため

これらの項目を進めるときは、成熟度モデルの公式サイトの各項目の説明と、そこからリンクされている AWS の資料を参照してください。
