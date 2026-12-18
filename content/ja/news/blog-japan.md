---
hide:
  - toc
---
# AWS Japan ブログ — ネットワーキング

[AWS Japan ブログ](https://aws.amazon.com/jp/blogs/news/) のネットワーキング関連記事を毎週金曜日に、最近の投稿を中心に要約します。原文は各項目のリンクをご確認ください。最新の項目が上部に表示されます。

<!-- NEWS:INSERT -->

## 2026-12-18 · 週次まとめ

- **[AWS におけるセキュリティインシデント対応のためのログ記録戦略](https://aws.amazon.com/jp/blogs/news/logging-strategies-for-security-incident-response/)** — AWS 環境でセキュリティインシデントに効果的に対応するため、アカウント・OS・アプリケーション・データベース・ネットワーク・アクセス・サーバーレスの各レイヤーで収集すべきログと、AWS CloudTrail、AWS Config、VPC Flow Logs、Amazon CloudWatch Logs の有効化方法および保存オプションを解説しています。また、Amazon Athena を使ったログ分析の方法とサンプル SQL クエリも紹介しています。

## 2026-12-16 · 週次まとめ

- **[自動推論でネットワーク設定を数学的に検証](https://aws.amazon.com/jp/blogs/news/using-mathematics-to-validate-network-configurations/)** — AWS の自動推論ツール Tiros を使用して、AWS Cloud WAN で構築した大規模 WAN のネットワークセグメンテーションを静的に検証する手法を紹介します。ラウティングテーブル・アタッチメント・ポリシードキュメントの設定を論理命題に変換し、パケットサンプリングに頼らずすべてのパスを対象にセグメント間の意図しない経路がないことを数学的に確認できます。

## 2026-12-09 · 週次まとめ

- **[AWS Transit Gateway と AWS Cloud WAN の 1:1 NAT のご紹介](https://aws.amazon.com/jp/blogs/news/introducing-11-nat-on-aws-transit-gateway-and-aws-cloud-wan/)** — AWS Transit Gateway と AWS Cloud WAN が Regional Private NAT Gateway と統合し、マネージドな 1:1 NAT を提供するようになりました。重複した VPC CIDR やマルチクラウド接続、複数パートナー VPN からの重複 CIDR 広告といったシナリオで、ネットワークの再番号付けや独自の NAT ソリューション構築なしに、静的かつスタートレスなアドレス変換を実現できます。

## 2026-11-28 · 週次まとめ

- **[AWS Network Firewall の自動インターネットファイアウォールモード (プレビュー) の提供開始](https://aws.amazon.com/jp/blogs/news/aws-network-firewall-introduces-automated-internet-firewall-mode-preview/)** — AWS Network Firewall の自動インターネットファイアウォールモード (プレビュー) では、中央で定義したルールを各 VPC のインターネットゲートウェイに直接適用し、組み込みの NAT でアウトバウンド専用の IPv4 接続をサポートします。VPC ごとにファイアウォールエンドポイントや NAT ゲートウェイをデプロイする必要がなくなり、ネットワーク構成がシンプルになります。
- **[AWS Network Firewall のコンテキスト対応ルールのご紹介: IP アドレスではなく AWS リソースに基づくトラフィック照合](https://aws.amazon.com/jp/blogs/news/introducing-context-aware-rules-for-aws-network-firewall/)** — AWS Network Firewall がコンテキスト対応ルールをサポートし、IP アドレスではなく VPC・サブネット・セキュリティグループ・Transit Gateway アタッチメントなどの AWS リソースを基準にトラフィックを照合できるようになりました。VPC にアタッチされた Lambda 関数のように IP が頻繁に変わる短期ワークロードにも、ルールが自動的に追随します。
- **[AWS Network Firewall の Next Generation ポリシーのご紹介: アクセス制御と脅威防御を個別のエンジンで実現](https://aws.amazon.com/jp/blogs/news/introducing-aws-network-firewall-next-generation-policy/)** — AWS Network Firewall の Next Generation ポリシーでは、アクセス制御を担うファイアウォールエンジンと脅威防御を担う IPS エンジンが分離され、それぞれ独立したルール容量を持ちます。Classic ポリシーと比較して、ドメイン許可リストと脅威防御を独立して組み合わせられるため、ポリシー管理の柔軟性が向上します。

## 2026-11-27 · 週次まとめ

- **[新しい AWS WAF セキュリティ分析ダッシュボードのご紹介: すべての保護パックのトラフィックを単一ページで調査・対処](https://aws.amazon.com/jp/blogs/news/introducing-the-new-aws-waf-security-analytics-dashboard/)** — AWS WAF セキュリティ分析ダッシュボードを使うと、すべての Web ACL・リージョンリソース・Amazon CloudFront ディストリビューションにわたるトラフィックを単一のグローバルページで調査・対処できます。ホストやラベルなどのディメンションとフィルター・グループ化機能により、トラフィック急増の調査や誤検知を減らすためのルールチューニングが可能です。
- **[AWS WAF Bot Control のターゲットを絞った検査レベルでオンボーディングを簡素化](https://aws.amazon.com/jp/blogs/news/introducing-simplified-onboarding-for-aws-waf-bot-control-at-the-targeted-inspection-level/)** — AWS WAF Bot Control のターゲットを絞った検査レベルで、簡素化されたオンボーディングとボット信頼度レベル (High・Medium・Low) ごとのアクション設定が利用可能になりました。Amazon CloudFront では 1 つのトグルで Targeted bot control を有効にでき、自動 SDK 統合によりアプリケーションコードを変更せずに導入できるケースが多くあります。

## 2026-11-25 · 週次まとめ

- **[週刊生成 AI with AWS – 2026/11/16 週](https://aws.amazon.com/jp/blogs/news/weekly-genai-20261116/)** — 今週は、株式会社 BTM 様による Amazon Bedrock AgentCore を使ったログ分析エージェントの再構築事例や、既存コードから AI 向け仕様書を生成する Reverse Spec Flow、Kiro for VS Code の一般提供、クラウドセッションの VPC 接続など 12 本の記事を紹介しています。 サービスアップデートでは、Amazon Bedrock への OpenAI GPT-6.2 Astra/Sol 追加、AgentCore の Web 検索 5,000 件無料枠、Amazon S3 Vectors のハイブリッド検索、Amazon Polly の音声クローンなど 27 件と、Kiro の最新 changelog 9 件がまとめられています。

## 2026-11-22 · 週次まとめ

- **[Kiro のクラウドセッションからプライベートネットワークにアクセスできるようになりました](https://aws.amazon.com/jp/blogs/news/private-networks/)** — Kiro のクラウドセッションが管理者の設定した VPC に接続できるようになり、これまでアクセスできなかったプライベートネットワーク内のリソースへのアクセスが可能になりました。パブリックインターネットに加え、内部ネットワークリソースにもクラウドセッションから直接アクセスできます。

## 2026-11-17 · 週次まとめ

- **[週刊 AWS – 2026/11/09 週](https://aws.amazon.com/jp/blogs/news/aws-weekly-20261109/)** — 今週の AWS アップデートでは、AWS Network Firewall による次世代ファイアウォール (NGFW) ポリシーの発表や、AWS Network Security Manager が AWS European Sovereign Cloud を含む新たな 31 リージョンに対応したことが注目されます。その他にも、Amazon S3 Access Points for Amazon FSx の追加リージョン展開や AWS Secrets Manager のクロスアカウントレプリケーション対応など、幅広いサービスアップデートが含まれています。

## 2026-11-16 · 週次まとめ

- **[AWS でのマルウェア解析: 安全な環境の構築](https://aws.amazon.com/jp/blogs/news/malware-analysis-on-aws-setting-up-a-secure-environment/)** — Amazon VPC によるネットワーク分離と送信トラフィックの遮断、IAM のアクセス許可の境界や SCP による権限昇格の防止、Amazon GuardDuty および AWS CloudTrail によるモニタリングを組み合わせた多層防御アプローチで、AWS 上に安全なマルウェア解析環境を構築する方法を解説しています。ネットワーキングの観点では、Amazon VPC を活用したネットワーク セグメンテーションと送信トラフィックの制御が重要なセキュリティ要素として取り上げられています。

## 2026-11-13 · 週次まとめ

- **[AWS PrivateLink で企業ネットワークから AWS Quick へのアクセスを保護する](https://aws.amazon.com/jp/blogs/news/securing-quick-access-from-corporate-networks-with-aws-privatelink/)** — 社内ファイアウォールの内側やオンプレミスのデータソースに、パブリックインターネットを経由せず AWS Quick から接続する方法を解説します。AWS PrivateLink による VPC エンドポイント、VPC 接続、IAM Identity Center を組み合わせたアクセス制御の構成を紹介します。
- **[AWS Quick のチャットエージェントを企業アプリケーションに埋め込む](https://aws.amazon.com/jp/blogs/news/embed-amazon-quick-suite-chat-agents-in-enterprise-applications/)** — AWS Quick の埋め込みチャット機能を使うことで、既存のアプリケーション内で対話型 AI を利用できるようになります。Amazon CloudFront、Amazon Cognito、Amazon API Gateway、AWS Lambda を組み合わせ、AWS Quick チャットエージェントを企業ポータルにセキュアに埋め込むソリューションをワンクリックでデプロイする方法を紹介します。

## 2026-11-09 · 週次まとめ

- **[週刊 AWS – 2026/11/02 週](https://aws.amazon.com/jp/blogs/news/aws-weekly-20261102/)** — 今週は Amazon Textract の日本語対応と東京リージョンでの提供開始、Amazon Inspector による AMI 脆弱性スキャン対応、AWS Lambda のセルフマネージド Kafka キュー対応、Amazon DynamoDB の bulk put items GA など多数のアップデートが発表されました。ネットワーキング観点では、Amazon CloudFront が Service Quotas によるクォータ引き上げに対応した点が注目されます。
- **[Amazon Route 53 Resolver DNS Firewall によるハイブリッドワークロードの保護](https://aws.amazon.com/jp/blogs/news/securing-hybrid-workloads-using-amazon-route-53-resolver-dns-firewall/)** — Amazon Route 53 Resolver DNS Firewall の保護をオンプレミスワークロードまで拡張し、ハイブリッド AWS 環境全体で統一された DNS セキュリティポリシーを実現する方法を紹介します。AWS Direct Connect や AWS Site-to-Site VPN を使ったプライベート接続のフロー解説に加え、AWS Firewall Manager と AWS Security Hub を活用したマルチアカウント環境での中央集中管理手法も説明しています。
- **[AWS Network Firewall 向け Route 53 Resolved IP Validation の紹介: ドメイン名による非ウェブトラフィック制御と SNI スプーフィング防止](https://aws.amazon.com/jp/blogs/news/introducing-route-53-resolved-ip-validation-for-aws-network-firewall/)** — 2026 年 10 月 21 日に追加料金なしでリリースされた Route 53 Resolved IP Validation は、AWS Network Firewall のアウトバウンド接続先 IP を Amazon Route 53 Resolver の応答と照合して検証します。これにより、SFTP や SSH などの非ウェブトラフィックをドメイン名でフィルタリングし、TLS インスペクションなしで SNI スプーフィングを防止できます。
- **[Amazon Route 53 Resolver DNS Firewall で高度な DNS 脅威を防ぐ](https://aws.amazon.com/jp/blogs/news/protect-against-advanced-dns-threats-with-amazon-route-53-resolver-dns-firewall/)** — Amazon VPC 内の DNS クエリはセキュリティグループや AWS Network Firewall などの制御をバイパスする独自の経路をたどるため、DNS トンネリングやドメイン生成アルゴリズム (DGA) などの脅威に対して脆弱です。この記事では、Amazon Route 53 Resolver DNS Firewall Advanced によるリアルタイム検出の仕組み、AWS CloudFormation を使ったルールグループのデプロイ、AWS Security Hub との統合方法を解説しています。

## 2026-11-03 · 週次まとめ

- **[Amazon EVS と FSx for ONTAP 上で高可用性の Oracle Database を設計する](https://aws.amazon.com/jp/blogs/news/architect-highly-available-oracle-database-on-amazon-evs-and-fsx-for-ontap/)** — Amazon Elastic VMware Service (Amazon EVS) と Amazon FSx for NetApp ONTAP を組み合わせることで、既存の VMware 運用ワークフローを維持しながら Oracle Database を AWS へ移行する方法を紹介します。ストレージ・コンピューティング・ネットワーキング・ディザスタリカバリの各レイヤーが連携し、高可用性、リージョン間 DR、サブミリ秒のストレージレイテンシーを実現するアーキテクチャ設計について解説しています。

## 2026-10-29 · 週次まとめ

- **[Amazon CloudFront と AWS WAF によりエッジで MCP エンドポイントを保護する](https://aws.amazon.com/jp/blogs/news/protect-mcp-endpoints-at-the-edge-with-amazon-cloudfront-and-aws-waf/)** — MCP がステートレスな HTTP リクエスト/レスポンス型プロトコルとして再設計されたことで、Amazon CloudFront または ALB の背後にデプロイした MCP エンドポイントに対し、サーバーコードを変更せずに AWS WAF のレイヤー 7 検査・変換・最適化を適用できるようになりました。本記事では、新しい MCP 仕様を活用した 9 つのセキュリティおよび観測性のユースケースを紹介しています。

## 2026-10-27 · 週次まとめ

- **[AWS Direct Connect の定額料金で予測可能なコストを実現](https://aws.amazon.com/jp/blogs/news/powering-predictable-costs-with-aws-direct-connect-flat-rate-pricing/)** — AWS Direct Connect に定額料金オプションが導入され、データ転送量に関わらず固定コストで専用ネットワーク接続を利用できるようになりました。トラフィックの変動が大きいワークロードでも、ネットワーキングコストを予測可能な形で管理できます。

## 2026-10-20 · 週次まとめ

- **[脅威の手口を解説: サブドメイン乗っ取りの仕組みと対策](https://aws.amazon.com/jp/blogs/news/threat-tactic-spotlight-subdomain-takeover/)** — ダングリング DNS レコードを悪用したサブドメイン乗っ取り攻撃の仕組みを解説し、S3・CloudFront・Elastic Beanstalk など対象となり得るリソースを整理します。AWS Config カスタムルールによるプロアクティブな検出、DNS レコードを先に削除する標準手順、Security Hub および SNS を活用した通知・修復方法を紹介します。
- **[リアルタイムのマルウェア防御: AWS Network Firewall のアクティブ脅威防御の活用](https://aws.amazon.com/jp/blogs/news/real-time-malware-defense-leveraging-aws-network-firewall-active-threat-defense/)** — AWS Network Firewall のアクティブ脅威防御は、Amazon のハニーポットネットワーク MadPot の脅威インテリジェンスを活用し、30 分以内に保護ルールを自動デプロイします。DNS・HTTP・TLS SNI・IP の各レイヤーで多層防御を実現し、Amazon GuardDuty との連携や CVE-2025-48703 を悪用した実際の攻撃を阻止した事例も解説します。
- **[データ流出の防止: AWS で実現するクラウドワークロードのエグレス制御](https://aws.amazon.com/jp/blogs/news/prevent-data-exfiltration-aws-egress-controls-for-cloud-workloads/)** — アウトバウンドトラフィックを悪用したデータ流出を防ぐため、ハブアンドスポーク型アーキテクチャを基盤に AWS Network Firewall と Amazon Route 53 Resolver DNS Firewall を組み合わせた多層的なエグレス制御の実装方法を紹介します。SCP・RCP・VPC エンドポイントポリシーによるデータ境界と Amazon GuardDuty・AWS Security Hub による検出制御を組み合わせ、エージェンティック AI ワークロードへの適用についても解説します。
- **[AWS のサービスで構築する生成 AI アプリケーションのセキュアなネットワークアーキテクチャ](https://aws.amazon.com/jp/blogs/news/build-secure-network-architectures-for-generative-ai-applications-using-aws-services/)** — 生成 AI アプリケーションを DDoS 攻撃・SQL インジェクション・悪意のあるボットなどの外部脅威から守るため、AWS PrivateLink による Amazon Bedrock へのプライベート接続、AWS WAF と AWS Shield によるエッジ保護、AWS Network Firewall による境界防御、Amazon GuardDuty による監視を組み合わせた多層防御の参照アーキテクチャを解説します。

## 2026-10-19 · 週次まとめ

- **[Amazon Bedrock における最小権限アクセスの実装](https://aws.amazon.com/jp/blogs/news/implementing-least-privilege-access-for-amazon-bedrock/)** — 生成 AI アプリケーションにおいて、Amazon Bedrock のモデル選択・適応・テスト・運用の各フェーズに最小権限の原則を適用する方法を紹介します。SCP、VPC エンドポイントポリシー、KMS キーポリシー、Amazon Bedrock Guardrails、Amazon Bedrock Agents を活用したポリシー例と、IAM Access Analyzer による定期的な権限見直しについても解説しています。

## 2026-10-17 · 週次まとめ

- **[AWS でのマルチステージ攻撃の検出: サービス横断シグナル相関分析ガイド](https://aws.amazon.com/jp/blogs/news/detecting-multi-stage-attacks-on-aws-a-guide-to-cross-service-signal-correlation/)** — Amazon GuardDuty の拡張脅威検出に、データ分類やアクセスパターン、リソースの所有関係などのビジネスコンテキストを組み合わせ、多段階攻撃の全体像を把握する方法を解説します。CloudTrail・VPC Flow Logs・Route 53 Resolver クエリログを CloudWatch Logs Insights で相関分析する 4 つのパターンと、Lambda・Amazon SNS・EventBridge Scheduler を用いた自動化手順も紹介しています。
- **[SAP ネットワークのトラブルシューティングを数時間から数分へ: エージェント型 AI アプローチ](https://aws.amazon.com/jp/blogs/news/accelerate-sap-network-troubleshooting-from-hours-to-minutes-agentic-ai-approach/)** — Kiro-CLI と AWS MCP Servers を組み合わせたエージェント型 AI により、複雑な SAP ランドスケープのネットワークトラブルシューティングを数時間から数分に短縮する方法を解説します。VPC Flow Logs・セキュリティグループ・Transit Gateway などを自然言語プロンプトで診断し、AZ 間レイテンシー分析やセキュリティグループのドリフト検出など 5 つの実例を通じて運用効率化を紹介しています。

## 2026-10-16 · 週次まとめ

- **[プライベートアクセスで AWS Management Console までデータ境界を拡張する](https://aws.amazon.com/jp/blogs/news/extend-your-data-perimeter-to-the-aws-management-console-with-private-access/)** — AWS Management Console のプライベートアクセスが、インターネット接続のない VPC をサポートして一般提供を開始しました。VPC エンドポイントポリシーとリソースコントロールポリシー (RCP) を組み合わせることで、認証フローや静的アセットを含むコンソールトラフィックを AWS PrivateLink 経由でルーティングし、データ境界を強化できます。

## 2026-10-15 · 週次まとめ

- **[AWS STS のセッショントークンのサイズ制限を簡素化、サイズのモニタリングにも対応](https://aws.amazon.com/jp/blogs/news/aws-sts-simplifies-session-token-size-limits-and-adds-session-token-size-monitoring/)** — AWS STS のセッショントークンのサイズ制限が 4,096 バイトの単一制限に簡素化され、セッションポリシーおよびセッションタグに使用できる容量が拡大されました。トークンサイズは API レスポンス・Amazon CloudWatch メトリクス・AWS CloudTrail イベントで確認でき、ロードバランサーやデータベースなどトークンを扱うシステムでは MinimumSessionTokenSize パラメータによる最大サイズの検証が推奨されます。

## 2026-10-14 · 週次まとめ

- **[Amazon GuardDuty 拡張脅威検出に 5 つの新しいインジケーターを追加: 攻撃シーケンスの検出を強化](https://aws.amazon.com/jp/blogs/news/guardduty-extended-threat-detection-has-added-five-new-indicators-to-surface-attack-sequences/)** — Amazon GuardDuty の拡張脅威検出に、Amazon Inspector・Amazon VPC Reachability Analyzer・Amazon Macie・AWS Security Hub から得られる脆弱性・到達可能性・設定ミス・機密データの情報を含む 5 つの新しいインジケーターが追加されました。これにより、弱いランタイムシグナルを CRITICAL 重大度の対応可能な攻撃シーケンス検出結果に集約し、インシデント対応の効率を向上させます。

## 2026-10-06 · 週次まとめ

- **[週刊 AWS – 2026/9/28 週](https://aws.amazon.com/jp/blogs/news/aws-weekly-20260928/)** — Amazon Route 53 Resolver DNS Firewall での Palo Alto Networks Advanced DNS Security の GA や、AWS Backup の論理的エアギャップボールトによる Amazon FSx for NetApp ONTAP 対応、Aurora PostgreSQL からの Apache Iceberg/Parquet 直接クエリなど、幅広いアップデートが発表されました。ネットワーキング観点では、DNS セキュリティの強化と AWS IAM Identity Center のマルチリージョンサポート拡大が注目ポイントです。

## 2026-09-25 · 週次まとめ

- **[週刊 AWS – 2026/9/14 週](https://aws.amazon.com/jp/blogs/news/aws-weekly-20260914/)** — 今週は AWS Direct Connect 専用接続の定額料金導入、AWS PrivateLink Tunnel Endpoint のリリース、AWS Transfer Family における Network Load Balancer 配下での送信元 IP 保持サポートなど、ネットワーキング関連の重要なアップデートが複数発表されました。その他にも Amazon Bedrock AgentCore の新しい AgentCore Runtime、Amazon ECS の Amazon S3 Files サポート拡張、Amazon Connect の新機能など幅広いサービスアップデートが含まれています。

## 2026-09-24 · 週次まとめ

- **[Amazon CloudFront で SAP S/4HANA に mTLS 認証を実装する](https://aws.amazon.com/jp/blogs/news/implement-mtls-authentication-with-amazon-cloudfront-for-sap-s-4hana/)** — Amazon CloudFront の mTLS verify モードを使用してエッジでクライアント証明書を検証し、ALB パススルーと SAP ICM の X.509 認証を組み合わせることで、パスワードレスな SSO を実現するアーキテクチャを解説します。社内テストでは TLS ハンドシェイクの遅延時間を削減し、初回ログイン時間を約 40〜50% 短縮できることが確認されました。

## 2026-09-19 · 週次まとめ

- **[SAP Commerce Cloud と AWS 上の SAP Cloud ERP Private の統合 – 実践的で実証済みのアプローチ](https://aws.amazon.com/jp/blogs/news/integrating-sap-commerce-cloud-with-sap-cloud-erp-private-on-aws-a-practical-and-proven-approach/)** — SAP Commerce (SAP Hybris) 2205 のメインストリームメンテナンス終了を前に、SAP Commerce Cloud SaaS と AWS 上の SAP Cloud ERP Private を統合するモダナイゼーションアーキテクチャを紹介します。リージョン選択、Amazon CloudFront・AWS Global Accelerator・Amazon Route 53 を活用した遅延時間の最適化、セキュリティの 4 つの観点からベストプラクティスを解説し、Buy with Prime および Amazon MCF との連携による e コマース拡張についても説明しています。

## 2026-09-15 · 週次まとめ

- **[はじめての自動推論](https://aws.amazon.com/jp/blogs/news/a-gentle-introduction-to-automated-reasoning/)** — C と Python のコード例を用いて自動推論の概念をわかりやすく解説し、網羅的テストで 1,300 年以上かかる検証をミリ秒で行える理由や、停止性問題に起因する「Don't know」応答の必然性を説明しています。IAM Access Analyzer や VPC Reachability Analyzer など AWS サービスにおける活用事例も紹介しています。

## 2026-09-13 · 週次まとめ

- **[Amazon MWAA と Airflow 3.0 によるイベント駆動のパイプラインオーケストレーション](https://aws.amazon.com/jp/blogs/news/event-driven-pipeline-orchestration-with-amazon-mwaa-and-airflow-3-0/)** — Apache Airflow 3.0 の Asset Watcher と Amazon SQS を組み合わせることで、複数の Amazon MWAA 環境やアカウント間にまたがるイベント駆動のオーケストレーションを実現する方法を解説しています。ポーリングベースのセンサーをイベント駆動トリガーに置き換えることで環境間の遅延時間を数分から数秒に短縮でき、クロスアカウント IAM および Amazon VPC ネットワークの設定に関するモ범사례も紹介しています。

## 2026-08-29 · 週次まとめ

- **[Amazon CloudWatch Logs で Application Load Balancer のログを分析する](https://aws.amazon.com/jp/blogs/news/analyze-application-load-balancer-logs-with-amazon-cloudwatch-logs/)** — Amazon CloudWatch Logs が ALB のアクセスログ・接続ログ・ヘルスチェックログを Vended Logs として構造化 JSON で直接配信できるようになりました。これにより、リクエスト・接続・ターゲット単位の詳細な観測性が実現し、ダッシュボードや Log Analytics、Contributor Insights を活用した障害切り分けやアラーム設定が可能になります。

## 2026-08-25 · 週次まとめ

- **[週刊 AWS – 2026/8/17 週](https://aws.amazon.com/jp/blogs/news/aws-weekly-20260817/)** — AWS Direct Connect がインバウンドプレフィックス制御と VIF あたり最大 1,000 経路への拡張を発表するなど、ネットワーキング面での重要なアップデートが含まれています。その他にも AWS CloudShell へのビジュアルファイルエディタ追加、Amazon ECR のレプリケーションルール上限引き上げ、AWS Glue 6.0 の GA と 30% 値下げなど、幅広いサービス改善が行われました。

## 2026-08-21 · 週次まとめ

- **[Oracle Database 26ai での自然言語クエリ: Amazon Bedrock を使った Amazon RDS for Oracle での Select AI 入門](https://aws.amazon.com/jp/blogs/news/natural-language-queries-on-oracle-database-26ai-getting-started-with-select-ai-on-amazon-rds-for-oracle-with-amazon-bedrock/)** — Amazon RDS for Oracle で Oracle Database 26ai がサポートされ、Amazon Bedrock の基盤モデルを通じて自然言語でリレーショナルデータを照会できる Select AI が利用可能になりました。VPC インターフェイスエンドポイントや IAM 認証情報の設定から DBMS_CLOUD_AI プロファイルの作成・自然言語クエリの実行まで、一連の構成手順を解説しています。
