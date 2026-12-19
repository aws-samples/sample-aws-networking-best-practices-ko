---
hide:
  - toc
---
# AWS Networking & Content Delivery ブログ

[AWS Networking & Content Delivery Blog](https://aws.amazon.com/blogs/networking-and-content-delivery/)（英語）の記事を毎週金曜日に、最近の投稿を中心に要約します。原文は各項目のリンクをご確認ください。最新の項目が上部に表示されます。

<!-- NEWS:INSERT -->

## 2026-12-19 · 週次まとめ

- **[Peco Foods が Amazon VPC SSE Connect と Cisco を使って AWS に Zero Trust を拡張](https://aws.amazon.com/blogs/networking-and-content-delivery/peco-foods-extends-zero-trust-to-aws-with-amazon-vpc-sse-connect-and-cisco/)** — 23 拠点以上の SD-WAN サイトを運営する食品メーカー Peco Foods が、Amazon VPC SSE Connect と Cisco Secure Access を組み合わせ、ユーザー・支社・AWS ワークロードに単一の Zero Trust ポリシーを適用する方法を紹介しています。既存の SD-WAN 環境を維持しながら AWS ワークロードまで Zero Trust を一貫して拡張できる点が示されています。

## 2026-12-16 · 週次まとめ

- **[AWS Cloud WAN Dry Run の紹介](https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-aws-cloud-wan-dry-run/)** — AWS Cloud WAN Dry Run は、コアネットワークポリシーの変更が実際に適用される前に、ルーティングへの影響をプレビューできる機能です。AWS Transit Gateway ネットワーク接続時の経路リーク検出と、リージョン間トラフィックのサービス挿入制御という 2 つのシナリオを通じて、その活用方法を解説しています。

## 2026-12-15 · 週次まとめ

- **[Amazon VPC SSE Connect for AWS Transit Gateway および AWS Cloud WAN の発表](https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-amazon-vpc-sse-connect-for-aws-transit-gateway-and-aws-cloud-wan/)** — Amazon VPC SSE Connect は、お好みの Security Service Edge (SSE) プロバイダーを AWS Transit Gateway または AWS Cloud WAN への単一のアタッチメントで統合します。これにより、支社、リモートアクセスユーザー、VPC ワークロードのトラフィックを 1 つのセキュリティポリシーで一元管理できます。

## 2026-12-09 · 週次まとめ

- **[Showpad が Amazon VPC Lattice でマルチアカウントネットワーキングを簡素化した方法](https://aws.amazon.com/blogs/networking-and-content-delivery/how-showpad-simplified-multi-account-networking-with-amazon-vpc-lattice/)** — Showpad は、AWS Transit Gateway・Network Load Balancer・VPC エンドポイントで構成された複雑なマルチアカウントネットワーキング構成を Amazon VPC Lattice に置き換えました。AWS SigV4 によるサービス間認証を標準化してインフラコストを削減し、100 以上の AWS アカウントにまたがる隔離されたプレビュー環境を実現しています。

## 2026-12-08 · 週次まとめ

- **[AWS Ops Agent for Networking によるネットワーク運用の簡素化](https://aws.amazon.com/blogs/networking-and-content-delivery/simplifying-network-operations-with-aws-ops-agent-for-networking/)** — AWS Ops Agent for Networking がプレビューとして公開され、複数のアカウントとリージョンにまたがるネットワークの接続状況把握、セキュリティ維持、障害原因の分析を 1 つのエージェントで実行できるようになりました。本記事では、ネットワーキング専門家機能の仕組みと開始方法を説明しています。
- **[Amazon Route 53 プライベートホストゾーンのパブリック DNS フォールバック機能の紹介](https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-public-dns-fallback-for-amazon-route-53-private-hosted-zones/)** — Amazon Route 53 のプライベートホスティング領域にパブリック DNS フォールバック機能が追加され、ゾーンに存在しないドメイン名を NXDOMAIN ではなくパブリック DNS で解決できるようになりました。本記事では VPC Resolver および Resolver DNS Firewall との連携方法と、スプリットホライズン DNS のテストシナリオを解説しています。
- **[Amazon EC2 at the Edge の紹介: パケット集約型ワークロード向け高性能ネットワーキング (Gated Preview)](https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-amazon-ec2-at-the-edge-high-performance-networking-for-packet-intensive-workloads-gated-preview/)** — Amazon EC2 at the Edge が Gated Preview として公開され、AWS エッジロケーションでインターネットトランジットプロバイダーからわずか 1 ホップの距離で EC2 インスタンスを実行できるようになりました。専用の M8iden-edge インスタンスは、1 インスタンスあたり最大 1 億パケット/秒、100 Gbps のスループットを提供します。

## 2026-11-24 · 週次まとめ

- **[Amazon CloudFront が Grand Theft Auto VI の配信を支えた方法](https://aws.amazon.com/blogs/networking-and-content-delivery/how-amazon-cloudfront-helped-deliver-grand-theft-auto-vi-to-players/)** — 2026 年 11 月 19 日深夜、13 年ぶりにリリースされた Grand Theft Auto VI のグローバル配信を Amazon CloudFront が支えました。リリース後 18 時間にわたる大規模なトラフィックを安定して処理し、世界中のプレイヤーにゲームを届けた事例を紹介します。

## 2026-11-21 · 週次まとめ

- **[AWS Agent Registry に登録された WebBotAuth ボット向け AWS WAF ポリシーの作成](https://aws.amazon.com/blogs/networking-and-content-delivery/writing-aws-waf-policy-for-webbotauth-bots-registered-with-aws-agent-registry/)** — AWS WAF Bot Control は AWS Agent Registry に登録された WebBotAuth ボットにラベルを付与し、検証済みの結果と登録済み ID に基づいてボットを許可・ブロック・レート制限する Web ACL ルールを作成できます。

## 2026-11-20 · 週次まとめ

- **[Network Load Balancer への mTLS サポートの導入](https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-mtls-for-network-load-balancer/)** — Network Load Balancer が相互 TLS (mTLS) のオフロードをネイティブにサポートし、トラストストアのアタッチ、証明書失効リストの検証、CN・OU・SPIFFE ID によるクライアント証明書フィルタリングが可能になりました。アクセスログと Amazon CloudWatch メトリクスで接続状況を監視できます。
- **[AWS Transit Gateway へのポリシーベースルーティングの導入](https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-policy-based-routing-for-aws-transit-gateway/)** — AWS Transit Gateway のポリシーベースルーティング (PBR) は、送信元・宛先 IP、ポート、プロトコルからなる 5 タプルでトラフィックを分類し、それぞれ異なるルーティングテーブルへ転送します。参照アーキテクチャと 3 つのユースケースを通じて、きめ細かなルーティング制御の実現方法を解説しています。
- **[AWS Network Firewall プロキシとネイティブ NAT Gateway 統合](https://aws.amazon.com/blogs/networking-and-content-delivery/aws-network-firewall-proxy-and-native-nat-gateway-integration/)** — AWS Network Firewall が明示的プロキシとして HTTP/HTTPS トラフィックをフィルタリングしつつ、その他のトラフィックはルーティングファイアウォールとして検査できるようになりました。また、重複・非重複の送信元 VPC からのアウトバウンドトラフィックを、Network Firewall が管理する NAT Gateway で一元的に処理できます。
- **[Amazon Route 53 プライベートエンドポイントヘルスチェックによる高速フェイルオーバー](https://aws.amazon.com/blogs/networking-and-content-delivery/fast-failover-with-amazon-route-53-private-endpoint-health-checks/)** — Amazon Route 53 プライベートエンドポイントヘルスチェックにより、VPC 内のプライベートエンドポイントに対して、CloudWatch や Lambda のカスタムループなしにネイティブな高速 DNS フェイルオーバーが実現できます。プライベート環境向けの復元力パターンの設定手順も詳しく解説されています。
- **[AWS Transit Gateway ファイアウォールポリシーへのリソースコンテキストの導入](https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-resource-context-for-firewall-policies-with-aws-transit-gateway/)** — AWS Transit Gateway が VPC、サブネット、セキュリティグループ、アタッチメントなどの AWS リソースコンテキストをサードパーティファイアウォールと共有できるようになり、IP アドレスではなくリソースの構成に基づいたポリシー作成が可能になりました。Gateway Load Balancer ネットワーク関数アタッチメントの作成とコンテキスト共有の有効化手順も紹介されています。
- **[AWS Cloud WAN と Amazon VPC Lattice による事業部門間の接続](https://aws.amazon.com/blogs/networking-and-content-delivery/connect-business-units-with-aws-cloud-wan-and-amazon-vpc-lattice/)** — 重複する IP レンジ、ファイアウォールルールの乱立、密結合なルーティングといった課題を抱える企業向けに、AWS Cloud WAN と Amazon VPC Lattice を組み合わせて子会社・事業部・買収組織間のワークロードを効率的に接続する方法を解説しています。異なる運用モデルに対応した 3 つの設計パターンが紹介されています。

## 2026-11-19 · 週次まとめ

- **[新しい Site-to-Site VPN 接続のデフォルト暗号化アルゴリズムが推奨設定に変更されます](https://aws.amazon.com/blogs/networking-and-content-delivery/new-site-to-site-vpn-connections-will-default-to-recommended-cryptography/)** — 2027 年 3 月 1 日以降、新規に作成される AWS Site-to-Site VPN 接続は IKEv2、AES256-GCM-16、SHA2-384、Diffie-Hellman グループ 20 のみをデフォルトの暗号化アルゴリズムとして使用します。既存の接続への影響はなく、変更前に既存トンネルを監査・移行する方法も解説されています。
- **[Amazon CloudFront Functions でネットワーク呼び出し機能が導入されました](https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-network-calls-in-amazon-cloudfront-functions/)** — Amazon CloudFront Functions でネットワーク呼び出しがサポートされ、リダイレクトやオリジンルーティング、ヘッダー変更に加えて、外部データを参照するビジネスロジックを低レイテンシーでエッジ実行できるようになりました。これにより、CloudFront エッジで処理できるロジックの範囲が大幅に拡張されます。
- **[Amazon Bedrock AgentCore に適したネットワークアーキテクチャの選択](https://aws.amazon.com/blogs/networking-and-content-delivery/choosing-the-right-network-architecture-for-amazon-bedrock-agentcore/)** — このポストでは、Amazon VPC 内のプライベートリソースへアクセスするための Amazon Bedrock AgentCore の 2 つのオプション、AgentCore ランタイム VPC サポートと VPC Lattice を活用した AgentCore Gateway を比較しています。アクセスパターンとアカウント構成に応じた適切なアーキテクチャ選択の指針を提供しています。
- **[AWS Cloud WAN のプライベート接続向け Amazon Route 53 Global Resolver によるハイブリッド DNS](https://aws.amazon.com/blogs/networking-and-content-delivery/hybrid-dns-with-amazon-route-53-global-resolver-for-private-connections-on-aws-cloud-wan/)** — Amazon Route 53 Global Resolver が AWS Cloud WAN を通じてオンプレミスおよび支社クライアントにプライベートな Anycast DNS 解決を提供し、自動マルチリージョンフェイルオーバー、セグメントごとの DNS ビュー、中央集中式クエリロギングをサイトごとの設定なしでサポートします。これにより、ハイブリッド環境における復元力のある DNS アーキテクチャを簡素化できます。

## 2026-11-17 · 週次まとめ

- **[AWS Transit Gateway および AWS Cloud WAN における 1:1 NAT の紹介](https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-11-nat-on-aws-transit-gateway-and-aws-cloud-wan/)** — AWS Transit Gateway と AWS Cloud WAN に 1:1 NAT 機能が追加され、重複する IP アドレスを持つネットワーク間の接続問題を解決できるようになりました。リージョン内の Private NAT Gateway とのネイティブ統合により、ネットワークの再採番や別途 NAT ソリューションの導入なしに、各ネットワークへ一意の IP 範囲を割り当てられます。
- **[Amazon VPC Lattice を使用した AWS 上のサードパーティ接続のための単方向エッジレイヤーの構築](https://aws.amazon.com/blogs/networking-and-content-delivery/building-a-unidirectional-edge-layer-for-third-party-connectivity-on-aws-with-amazon-vpc-lattice/)** — Amazon VPC Lattice と AWS PrivateLink を組み合わせることで、ルーティングされたネットワークパスを作成せずに、パートナーやベンダーなどの外部プラットフォームとインgressおよびイグレスの双方向サービス交換が可能になります。これにより、双方向ネットワーク接続による露出範囲の拡大を避けながら、安全なサードパーティ接続を実現できます。

## 2026-11-14 · 週次まとめ

- **[AWS Cloud WAN Flow Logs によるグローバルトラフィックの監視](https://aws.amazon.com/blogs/networking-and-content-delivery/monitoring-global-traffic-with-aws-cloud-wan-flow-logs/)** — AWS Cloud WAN Flow Logs は、コアネットワーク・エッジ・アタッチメントの各スコープでグローバルネットワーク全体のフローレベルのトラフィックをキャプチャし、Amazon CloudWatch Logs・Amazon S3・Amazon Data Firehose へ発行できます。Amazon Athena と CloudWatch Logs Insights を使ってセグメント間・リージョン間のトラフィックやドロップを分析する方法を紹介しています。

## 2026-11-10 · 週次まとめ

- **[Amazon VPC Lattice で外部 gRPC クライアントを認証する](https://aws.amazon.com/blogs/networking-and-content-delivery/authenticate-external-grpc-clients-with-amazon-vpc-lattice/)** — 外部 gRPC クライアントが JWT を使用する一方、Amazon VPC Lattice は SigV4 署名を信頼するという構造的な差異を解消するため、Application Load Balancer が JWT を検証し Amazon ECS プロキシがその ID を SigV4 に変換するイングレス層の構成方法を紹介しています。これにより HTTP/2 ベースの gRPC 通信を維持しながら、VPC Lattice 認証ポリシーでサービスごとのきめ細かいアクセス制御を適用できます。

## 2026-11-06 · 週次まとめ

- **[AWS Client VPN にデバイスポスチャ評価機能を導入](https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-device-posture-assessment-for-aws-client-vpn/)** — AWS Client VPN がデバイスポスチャ評価をサポートし、CrowdStrike・Jamf・JumpCloud などのデバイス信頼プロバイダーを登録して Cedar ポリシーを記述することで、トンネル接続時およびセッション中にデバイスの健全性をアクセス条件として評価できるようになりました。シャドウモードと接続ログを活用することで、ポリシーを適用前に安全にテストすることが可能です。
- **[ネットワークセグメントへのプライベートアクセスのためのトンネルエンドポイントを導入](https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-tunnel-endpoints-for-private-access-to-network-segments/)** — AWS PrivateLink を基盤とする新しい VPC エンドポイントタイプであるトンネルエンドポイントが登場し、ある VPC 内のアプリケーションが別の VPC の CIDR ブロック全体にプライベートアクセスできるようになりました。ネットワーク所有者が CIDR ブロックを一度共有するだけで、その範囲内の既存および将来作成されるリソースすべてに到達可能となり、管理の手間が大幅に削減されます。

## 2026-11-04 · 週次まとめ

- **[Amazon Route 53 API への変更ベーススロットリングの導入](https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-change-based-throttling-for-amazon-route-53-apis/)** — Amazon Route 53 が変更ベーススロットリングを採用し、デフォルトの API リクエストレートを毎秒 5 件から 10 件に倍増しました。アカウントごとにリクエストレート上限と変更スループット上限を分離する新モデルと、大規模 DNS 自動化の모범 사례を紹介します。
- **[Bring Your Own ASN (BYOASN) を使用した AWS Direct Connect パブリック VIF でのデータ主権の適用](https://aws.amazon.com/blogs/networking-and-content-delivery/use-bring-your-own-asn-byoasn-to-enforce-data-sovereignty-on-aws-direct-connect-public-vifs/)** — SaaS プロバイダーが AWS Direct Connect パブリック VIF に BYOASN を適用してリージョンごとに固有の ASN を割り当てることで、エンドカスタマーは標準の BGP AS_PATH シグナルだけでデータ主権を適用でき、脆弱なリージョン別プレフィックスリストへの依存を排除できます。
- **[Network Load Balancer パススルーを使用した QUIC 上の mTLS による自律型フリート通信の大規模セキュリティ確保](https://aws.amazon.com/blogs/networking-and-content-delivery/securing-autonomous-fleet-communications-at-scale-with-mtls-over-quic-using-network-load-balancer-passthrough/)** — AWS Network Load Balancer のパススルーモードと QUIC プロトコルを組み合わせ、エンドツーエンドの相互 TLS (mTLS) 認証アーキテクチャを構成する方法を紹介します。AWS Load Balancer Controller を通じて Amazon EKS 上の quic-go サーバー Pod へ QUIC トラフィックをルーティングし、自律型ドローンなど遅延時間に敏感なフリートワークロードにデバイスごとの証明書認証を適用する手順を解説します。

## 2026-10-30 · 週次まとめ

- **[サービス挿入を活用した地域セグメント化 AWS Cloud WAN の設計](https://aws.amazon.com/blogs/networking-and-content-delivery/designing-geo-segmented-aws-cloud-wan-with-service-insertion/)** — データレジデンシー要件を満たすためにリージョン内トラフィックをリージョン内に保ちつつ、地域をまたいだ中央集中式セキュリティ検査を実現する AWS Cloud WAN の参照アーキテクチャを紹介します。4 セグメント・マルチリージョン構成で Network Function Groups を組み合わせた地域制限セグメントの設計と、デュアルホップ対シングルホップのトレードオフおよび NFG の主要な制約事項を解説しています。

## 2026-10-27 · 週次まとめ

- **[re:Invent 2026 AWS ネットワーキングおよびコンテンツ配信ガイド](https://aws.amazon.com/blogs/networking-and-content-delivery/your-aws-networking-and-content-delivery-guide-to-reinvent-2026/)** — AWS ネットワーキングおよびコンテンツ配信 (CDN) チームが、2026 年 11 月 30 日から 12 月 4 日にラスベガスで開催される re:Invent の参加ガイドを公開しました。5 日間にわたるセッションを通じて、クラウドネットワーキングの今後の方向性を学ぶことができます。

## 2026-10-21 · 週次まとめ

- **[Amazon VPC Lattice でプライベートドメイン名ターゲットを使用する](https://aws.amazon.com/blogs/networking-and-content-delivery/use-private-domain-name-targets-with-amazon-vpc-lattice/)** — VPC Lattice がプライベートドメイン名ターゲットをサポートし、Route 53 プライベートホスティングゾーンまたはオンプレミス DNS サーバーでのみ解決される名前をリソース設定のターゲットとして指定できるようになりました。本記事では DNS 解決タイプとソースの選択方法を解説し、アカウント間でプライベートサービスを共有するための 2 つのデプロイパターンを紹介しています。

## 2026-10-20 · 週次まとめ

- **[Amazon CloudFront が AWS MCP Server を保護・高速化する方法](https://aws.amazon.com/blogs/networking-and-content-delivery/how-amazon-cloudfront-secures-and-accelerates-the-aws-mcp-server/)** — AWS MCP Server は Amazon CloudFront の 750 以上の PoP（Points of Presence）を活用し、数十万の AWS アカウントから月間数百万件のツール呼び出しを処理しています。CloudFront がエッジでセキュリティと高速化を同時に提供するアーキテクチャを解説しています。

## 2026-10-08 · 週次まとめ

- **[Amazon VPC Lattice と Amazon API Gateway を使ったアカウント間カナリアルーティング](https://aws.amazon.com/blogs/networking-and-content-delivery/cross-account-canary-routing-with-amazon-vpc-lattice-and-amazon-api-gateway/)** — モノリスをマイクロサービスへ移行する際に各サービスを別々の AWS アカウントに配置するケースで、Amazon VPC Lattice と Amazon API Gateway を組み合わせて異なるアカウントの新サービスへ少量の本番トラフィックを精密に切り替えるカナリアルーティングの方法を紹介しています。アカウント間の分離を維持しながら、安全かつ段階的なマイグレーションを実現できます。

## 2026-10-07 · 週次まとめ

- **[Kiro エージェンティック IDE を使った AWS インターコネクトのプロビジョニング – マルチクラウド接続](https://aws.amazon.com/blogs/networking-and-content-delivery/provisioning-aws-interconnect-multicloud-with-the-kiro-agentic-ide/)** — Kiro エージェンティック IDE を活用して、AWS と Google Cloud・Microsoft Azure・Oracle Cloud Infrastructure 間のプライベートなマルチクラウドインターコネクトをプロビジョニングする方法を紹介します。買収や既存インフラなどによりマルチクラウド環境が一般化する中、ネットワークエンジニアが二つの環境を安全に接続する作業をエージェンティック IDE で自動化する実践的なアプローチを解説しています。

## 2026-10-06 · 週次まとめ

- **[AWS Direct Connect のフラットレート料金で予測可能なコストを実現する](https://aws.amazon.com/blogs/networking-and-content-delivery/powering-predictable-costs-with-aws-direct-connect-flat-rate-pricing/)** — AWS Direct Connect がフラットレート料金オプションを提供し、従来の専用線や MPLS と同様にデータ転送量に関わらず一定のネットワークコストを維持できるようになりました。クラウド移行後もオンプレミスと同水準のコスト予測性を求める組織に適した選択肢です。
- **[Amazon CloudFront と AWS WAF でエッジの MCP エンドポイントを保護する](https://aws.amazon.com/blogs/networking-and-content-delivery/protect-mcp-endpoints-at-the-edge-with-amazon-cloudfront-and-aws-waf/)** — AWS WAF を Amazon CloudFront と組み合わせることで、AI エージェント間通信の標準となった MCP (Model Context Protocol) エンドポイントをエッジで保護し、観測性を確保できます。2026-07-28 の MCP 改訂でプロトコルがステートレス構造に再設計され、CloudFront と WAF によるエッジ保護の適用がより容易になりました。

## 2026-10-01 · 週次まとめ

- **[EC2 リソースタグとネクストホップメタデータで VPC Flow Logs を簡素化する](https://aws.amazon.com/blogs/networking-and-content-delivery/simplify-vpc-flow-logs-with-ec2-resource-tags-and-next-hop-metadata/)** — Amazon VPC Flow Logs のバージョン 11 に新たに追加された EC2 リソースタグおよびネクストホップメタデータフィールドを活用することで、カスタムのエンリッチメントパイプラインを構築せずにネットワークトラフィック分析を簡素化できます。

## 2026-09-29 · 週次まとめ

- **[UDP トラフィックをオンプレミスの Network Load Balancer ターゲットにルーティングする](https://aws.amazon.com/blogs/networking-and-content-delivery/routing-udp-to-on-premises-network-load-balancer-targets/)** — 仮想デスクトップゲートウェイや IPsec VPN ヘッドエンドなど、オンプレミスに残るワークロードを AWS グローバルネットワーク経由で接続する方法を紹介しています。Network Load Balancer の UDP サポートを活用し、オンプレミスターゲットへトラフィックをルーティングするアーキテクチャを解説しています。

## 2026-09-26 · 週次まとめ

- **[AI エージェントと MCP を活用した AWS ネットワーク運用の AI ベストプラクティス](https://aws.amazon.com/blogs/networking-and-content-delivery/ai-best-practices-for-aws-network-operations-with-ai-agents-and-mcp/)** — AI エージェントと MCP (Model Context Protocol) を活用して AWS ネットワーク運用をインテリジェントに自動化するモデルプラクティスを紹介しています。24 時間 365 日の運用チーム向けに AWS DevOps Agent や Amazon Bedrock AgentCore の活用方法を解説するとともに、開発・トリアージ時に個々のエンジニアが利用できるエージェンティック診断についても説明しています。

## 2026-09-17 · 週次まとめ

- **[AWS Network Firewall に適したインスペクションアーキテクチャの選び方](https://aws.amazon.com/blogs/networking-and-content-delivery/choosing-the-right-inspection-architecture-for-aws-network-firewall/)** — マルチ VPC・マルチアカウント環境で AWS Network Firewall を展開する際に選択できる 3 つのパターン（従来の検査 VPC、2025 年 5 月リリースの Multiple VPC Endpoints、2025 年 7 月リリースの Transit Gateway Native Attachment）を比較し、コンプライアンスや脅威検出に適したアーキテクチャの選び方を解説しています。

## 2026-09-09 · 週次まとめ

- **[AWS がルーティングコントロールプレーンを統合してネットワークの可用性とパフォーマンスを向上させた方法](https://aws.amazon.com/blogs/networking-and-content-delivery/how-aws-unified-its-routing-control-plane-to-improve-network-availability-and-performance/)** — AWS は 39 のリージョン、123 のアベイラビリティーゾーン、750 以上の PoP にまたがるボーダーネットワークのルーティングコントロールプレーンを統合し、可用性とパフォーマンスを向上させました。この記事では、API コール・Amazon CloudFront ストリーミング・Amazon Route 53 の名前解決など、すべてのトラフィック経路に影響するコントロールプレーン統合の背景とネットワーキング上の意義を解説しています。

## 2026-09-05 · 週次まとめ

- **[Amazon VPC Lattice を活用した AWS PrivateLink インターフェイスエンドポイントの集中管理のタイミングと方法](https://aws.amazon.com/blogs/networking-and-content-delivery/when-and-how-to-centralize-aws-privatelink-interface-endpoints-with-amazon-vpc-lattice/)** — 大規模なマルチアカウント AWS 環境では、各 Amazon VPC に同じ AWS PrivateLink インターフェイスエンドポイントを個別にプロビジョニングすると、コスト増加やポリシーの不整合、運用負荷が生じます。 Amazon VPC Lattice を活用してエンドポイントを中央集中式に管理することで、これらの課題を解消し、一貫したポリシー管理とコスト効率を実現できます。

## 2026-09-03 · 週次まとめ

- **[Gateway Load Balancer TCP Reset でトラフィック中断を最小化する](https://aws.amazon.com/blogs/networking-and-content-delivery/reduce-traffic-interruptions-with-gateway-load-balancer-tcp-reset/)** — Gateway Load Balancer (GWLB) 配下のファイアウォールやセキュリティアプライアンスに障害が発生した際、従来は TCP リトライと指数バックオフの完了まで数分間接続が中断される可能性がありました。新しい TCP Reset 機能により、障害発生時に即座に TCP RST パケットを送信し、トラフィック中断時間を大幅に短縮できます。

## 2026-09-01 · 週次まとめ

- **[VPC Encryption Controls を使った接続パターン全体での転送中暗号化の実装](https://aws.amazon.com/blogs/networking-and-content-delivery/implementing-encryption-in-transit-across-connectivity-patterns-with-vpc-encryption-controls/)** — VPC Encryption Controls を活用して、Amazon EC2 インスタンスを含む多様なネットワークパスで転送中の暗号化を一貫して適用する方法を紹介します。セキュリティおよびコンプライアンスチームは、任意の 2 ノード間で暗号化されていないトラフィックをポリシーでブロックでき、ネットワークセキュリティガバナンスを強化できます。
- **[AWS と Microsoft Azure がマルチクラウドネットワーキングの拡張に向けて協力](https://aws.amazon.com/blogs/networking-and-content-delivery/aws-and-microsoft-azure-collaborate-to-expand-multicloud-networking/)** — AWS と Microsoft Azure が協力し、両クラウド間の高パフォーマンスなプライベート接続を簡素化するマルチクラウドネットワーキングソリューションの提供を開始しました。これにより、複数の接続プロバイダーや物理インフラを経由して数週間から数か月かかっていたプロビジョニング作業を大幅に短縮できます。

## 2026-08-27 · 週次まとめ

- **[CloudFront VPC Origins と高度なルーティングを活用したマルチリージョン アクティブ-アクティブ アーキテクチャの構築](https://aws.amazon.com/blogs/networking-and-content-delivery/building-multi-region-active-active-architectures-with-cloudfront-vpc-origins-and-advanced-routing/)** — 2024 年 11 月にリリースされた Amazon CloudFront VPC Origins を活用し、マルチリージョン アクティブ-アクティブ アーキテクチャを構築する方法を紹介しています。トラフィック ルーティング、セッション一貫性、自動フェイルオーバーによる可用性維持の手法を解説しています。

## 2026-08-25 · 週次まとめ

- **[CloudFront Functions の統合ロギング](https://aws.amazon.com/blogs/networking-and-content-delivery/cloudfront-functions-unified-logging/)** — CloudFront Functions のログを Amazon CloudWatch Logs に統合して送信できるようになり、トークン検証結果やヘッダー情報などの関数実行履歴を一か所で確認できるようになりました。これまで CloudFront Realtime Logs など複数の経路から分散収集する必要があった観測性の課題が改善されます。
- **[Amazon Route 53 Global Resolver を使ったマルチアカウント環境向け共有 DNS ビュー](https://aws.amazon.com/blogs/networking-and-content-delivery/shared-dns-views-for-multi-account-environments-with-amazon-route-53-global-resolver/)** — Amazon Route 53 Global Resolver の DNS ビュー機能により、ネットワーキングチームは共有名前解決を中央集中式で制御しながら、アプリケーションチームはマルチアカウント構成でも独自の DNS レコードを自律的に管理できるようになります。これにより、複雑な DNS 環境における中央ガバナンスとチームの自律性のバランスを保つことが可能です。

## 2026-08-22 · 週次まとめ

- **[NEL でクライアント側のネットワーク障害を可視化する](https://aws.amazon.com/blogs/networking-and-content-delivery/gain-visibility-into-client-side-network-failures-with-nel/)** — NEL (Network Error Logging) を活用することで、サーバーログには残らない DNS 解決失敗や TCP タイムアウトなどのクライアント側ネットワーク障害を収集・分析できます。CDN などの共有インフラ上で特定のオリジンに起因する接続問題を把握するうえで、ネットワーク観測性の観点から実践的な手段となります。

## 2026-06-30 · 週次サマリー

- **[AWS Cloud WAN Routing Policy: Real-World Global Network Scenarios – Part 2](https://aws.amazon.com/blogs/networking-and-content-delivery/aws-cloud-wan-routing-policy-real-world-global-network-scenarios-part-2/)** — Part 1 で紹介した AWS Cloud WAN ルーティングポリシーの基礎を踏まえ、マッチ条件・アクション・ルート集約という 3 つのコアコンポーネントを活用して、ルート伝播とパス選択を細かく制御する実際のグローバルネットワークシナリオを探求する第 2 弾です。複数リージョンにまたがる複雑なネットワーク環境でルーティングポリシーを適用するための実践的なガイダンスを提供します。
- **[Extending NLB Health Checks for RADIUS Using an Amazon ECS Witness](https://aws.amazon.com/blogs/networking-and-content-delivery/extending-nlb-health-checks-for-radius-using-an-amazon-ecs-witness/)** — 標準的な Network Load Balancer のヘルスチェックは RADIUS サーバーへの到達性のみを確認するため、実際の認証機能は検証されません。そのため、ID ストアに障害が発生したサーバーにもトラフィックが送られ続けるという問題があります。本記事では、単一の Amazon ECS ウィットネスを使用してアプリケーション層の RADIUS プローブを実行し、NLB ターゲットグループのメンバーシップを直接調整するオープンソースのリファレンスソリューションを紹介します。

## 2026-06-23 · 週次サマリー

- **[VPC Resource Gateways: Implementation Patterns and Use Cases](https://aws.amazon.com/blogs/networking-and-content-delivery/vpc-resource-gateways-implementation-patterns-and-use-cases/)** — AWS PrivateLink のプロバイダー/コンシューマーモデルに適合しない環境や、IP アドレス空間が重複している環境で VPC 間のサービス接続が必要な場合に向けた、VPC リソースゲートウェイの実装パターンとユースケースを紹介します。VPC ピアリングや AWS Transit Gateway 単独では解決できない複雑なネットワーク課題への対処方法を解説します。
- **[Extending SD-WAN segmentation into AWS Cloud WAN – Part 2](https://aws.amazon.com/blogs/networking-and-content-delivery/extending-sd-wan-segmentation-into-aws-cloud-wan-part-2/)** — SD-WAN セグメンテーションを AWS Cloud WAN に拡張する 2 部構成シリーズの第 2 部です。Part 1 で構築した GRE ベースの Connect アタッチメントを基盤として、マルチテナントおよび規制対象環境における厳格なネットワークセグメンテーションの維持方法を解説します。セキュリティおよびコンプライアンス要件を満たしながら SD-WAN を AWS クラウドネットワークと統合することに焦点を当てています。
- **[Extending SD-WAN segmentation into AWS Cloud WAN – Part 1](https://aws.amazon.com/blogs/networking-and-content-delivery/extending-sd-wan-segmentation-into-aws-cloud-wan-part-1/)** — マルチテナントや規制対象の環境、または複数のビジネスユニットを運営する組織が、SD-WAN 仮想アプライアンスをデプロイして AWS Cloud WAN を通じてネットワークセグメンテーションを拡張する方法を示す 2 部構成シリーズの第 1 部です。セグメント化された環境を単一のスケーラブルなグローバルネットワークに統合するアーキテクチャを解説します。
- **[Best practices for securing your IPv6 infrastructure on AWS using VPC Block Public Access](https://aws.amazon.com/blogs/networking-and-content-delivery/best-practices-for-securing-your-ipv6-infrastructure-on-aws-using-vpc-block-public-access/)** — 接続モデルの柔軟性を維持しながら、AWS 上のプライベート IPv6 リソースを保護するためのベストプラクティスと考慮事項を解説します。VPC Block Public Access を使用して IPv6 ネットワークおよびアプリケーションインフラストラクチャを安全に構成する方法を説明します。
- **[Securing zero trust access with AWS Verified Access and AWS Network Firewall](https://aws.amazon.com/blogs/networking-and-content-delivery/securing-zero-trust-access-with-aws-verified-access-and-aws-network-firewall/)** — 従来の VPN が付与する過剰なネットワークアクセスという課題に対処するため、AWS Verified Access と AWS Network Firewall を組み合わせて ID ベースのアクセス制御ときめ細かなトラフィックインスペクションを実現するゼロトラストソリューションを紹介します。内部アプリケーションへのアクセスを意図したスコープに限定し、セキュリティを強化する方法を解説します。
- **[Deploying internal DNS zones for internet-facing load balancers](https://aws.amazon.com/blogs/networking-and-content-delivery/deploying-internal-dns-zones-for-internet-facing-load-balancers/)** — インターネット向け Elastic Load Balancing に対してプライベートホストゾーンを使用した内部 DNS を構成する方法を解説します。Network Load Balancer、Application Load Balancer、Gateway Load Balancer など、さまざまな ELB タイプに適した DNS デプロイパターンを説明します。
- **[Extending AWS DevOps Agent network investigations with S3 logs and custom MCP on Amazon Bedrock AgentCore](https://aws.amazon.com/blogs/networking-and-content-delivery/extending-aws-devops-agent-network-investigations-with-s3-logs-and-custom-mcp-on-amazon-bedrock-agentcore/)** — AWS Application Load Balancer で 502 エラーが発生した際に、Amazon S3 に保存されたログとカスタム MCP を Amazon Bedrock AgentCore に接続することで、API レベルの調査を超えて根本原因を分析する方法を示します。ネットワークインシデント対応において AI ベースのエージェントを活用して調査範囲を拡張する実践的なアプローチを紹介します。
