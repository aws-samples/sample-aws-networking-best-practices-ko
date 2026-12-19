---
hide:
  - toc
---
# AWS Networking & Content Delivery 블로그 (한국어 요약)

[AWS Networking & Content Delivery Blog](https://aws.amazon.com/blogs/networking-and-content-delivery/)(영문)의 글을 **매주 금요일** 최근 올라온 신규 글 위주로 한국어 요약합니다. 원문은 각 항목의 링크에서 확인하세요. 최신 항목이 맨 위에 표시됩니다.

<!-- NEWS:INSERT -->

## 2026-12-19 · 주간 요약

- **[Peco Foods, Amazon VPC SSE Connect과 Cisco로 AWS에 Zero Trust 확장](https://aws.amazon.com/blogs/networking-and-content-delivery/peco-foods-extends-zero-trust-to-aws-with-amazon-vpc-sse-connect-and-cisco/)** — 23개 이상의 SD-WAN 사이트를 운영하는 식품 생산업체 Peco Foods가 Amazon VPC SSE Connect와 Cisco Secure Access를 활용해 사용자, 지사, AWS 워크로드 전반에 단일 Zero Trust 정책을 적용하는 방법을 소개합니다. 이 사례는 기존 SD-WAN 환경을 유지하면서 AWS 워크로드까지 Zero Trust를 일관되게 확장할 수 있음을 보여줍니다.

## 2026-12-16 · 주간 요약

- **[AWS Cloud WAN Dry Run 소개](https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-aws-cloud-wan-dry-run/)** — AWS Cloud WAN Dry Run은 코어 네트워크 정책 변경 사항이 실제 적용되기 전에 라우팅에 미치는 영향을 미리 확인할 수 있는 기능입니다. AWS Transit Gateway 네트워크 연결 시 경로 누출 감지, 리전 간 트래픽 검사 위치 제어 등 두 가지 시나리오를 통해 활용 방법을 설명합니다.

## 2026-12-15 · 주간 요약

- **[Amazon VPC SSE Connect for AWS Transit Gateway 및 AWS Cloud WAN 출시](https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-amazon-vpc-sse-connect-for-aws-transit-gateway-and-aws-cloud-wan/)** — Amazon VPC SSE Connect는 선호하는 Security Service Edge(SSE) 공급자를 AWS Transit Gateway 또는 AWS Cloud WAN의 단일 어태치먼트로 통합합니다. 이를 통해 지사, 원격 액세스 사용자, VPC 워크로드 트래픽을 하나의 보안 정책으로 일관되게 제어할 수 있습니다.

## 2026-12-09 · 주간 요약

- **[Showpad가 Amazon VPC Lattice로 멀티 계정 네트워킹을 단순화한 방법](https://aws.amazon.com/blogs/networking-and-content-delivery/how-showpad-simplified-multi-account-networking-with-amazon-vpc-lattice/)** — Showpad는 AWS Transit Gateway, Network Load Balancer, VPC 엔드포인트로 구성된 복잡한 멀티 계정 네트워킹 구조를 Amazon VPC Lattice로 대체했습니다. AWS SigV4 기반 서비스 간 인증을 표준화하고 인프라 비용을 절감하며, 100개 이상의 AWS 계정에 걸쳐 격리된 프리뷰 환경을 구축한 사례입니다.

## 2026-12-08 · 주간 요약

- **[AWS Ops Agent for Networking으로 네트워크 운영 간소화](https://aws.amazon.com/blogs/networking-and-content-delivery/simplifying-network-operations-with-aws-ops-agent-for-networking/)** — AWS Ops Agent for Networking이 프리뷰로 출시되어, 여러 계정과 리전에 걸친 네트워크 연결 상태 파악, 보안 유지, 장애 원인 분석을 하나의 에이전트에서 수행할 수 있습니다. 네트워킹 전문가 역할을 AWS Ops Agent에 추가하는 방식으로 동작하며, 이 게시물은 작동 원리와 시작 방법을 설명합니다.
- **[Amazon Route 53 프라이빗 호스팅 영역의 퍼블릭 DNS 폴백 기능 소개](https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-public-dns-fallback-for-amazon-route-53-private-hosted-zones/)** — Amazon Route 53 프라이빗 호스팅 영역에 퍼블릭 DNS 폴백 기능이 추가되어, 영역에 없는 도메인 이름을 NXDOMAIN 대신 퍼블릭 DNS에서 조회할 수 있게 되었습니다. 이 게시물은 VPC Resolver 및 Resolver DNS Firewall과의 연동 방식을 설명하고 스플릿-호라이즌 DNS 테스트 시나리오를 안내합니다.
- **[Amazon EC2 at the Edge 소개: 패킷 집약적 워크로드를 위한 고성능 네트워킹 (Gated Preview)](https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-amazon-ec2-at-the-edge-high-performance-networking-for-packet-intensive-workloads-gated-preview/)** — Amazon EC2 at the Edge가 Gated Preview로 공개되어, AWS 엣지 로케이션에서 EC2 인스턴스를 실행하고 인터넷 트랜짓 공급자와 단 한 홉 거리에서 패킷 집약적 워크로드를 처리할 수 있습니다. 전용 M8iden-edge 인스턴스는 인스턴스당 최대 1억 패킷/초, 100 Gbps 처리량을 제공합니다.

## 2026-11-24 · 주간 요약

- **[Amazon CloudFront가 Grand Theft Auto VI 출시를 지원한 방법](https://aws.amazon.com/blogs/networking-and-content-delivery/how-amazon-cloudfront-helped-deliver-grand-theft-auto-vi-to-players/)** — 2026년 11월 19일 자정, 13년 만에 출시된 Grand Theft Auto VI의 글로벌 배포를 Amazon CloudFront가 지원했습니다. 출시 후 18시간에 걸친 대규모 트래픽을 안정적으로 처리하며 전 세계 플레이어에게 게임을 전달한 사례를 소개합니다.

## 2026-11-21 · 주간 요약

- **[AWS Agent Registry에 등록된 WebBotAuth 봇을 위한 AWS WAF 정책 작성](https://aws.amazon.com/blogs/networking-and-content-delivery/writing-aws-waf-policy-for-webbotauth-bots-registered-with-aws-agent-registry/)** — AWS WAF Bot Control은 AWS Agent Registry에 등록된 WebBotAuth 봇에 레이블을 부여하며, 이를 통해 검증된 신원과 등록된 ID를 기반으로 봇을 허용·차단·속도 제한하는 Web ACL 규칙을 작성할 수 있습니다.

## 2026-11-20 · 주간 요약

- **[Network Load Balancer에 mTLS 지원 도입](https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-mtls-for-network-load-balancer/)** — Network Load Balancer가 상호 TLS(mTLS) 오프로드를 지원하여 트러스트 스토어 연결, 인증서 폐기 목록 검증, CN·OU·SPIFFE ID 기반 클라이언트 인증서 필터링이 가능해졌습니다. 액세스 로그와 Amazon CloudWatch 지표를 통해 mTLS 연결 상태를 모니터링할 수 있습니다.
- **[AWS Transit Gateway에 정책 기반 라우팅 도입](https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-policy-based-routing-for-aws-transit-gateway/)** — AWS Transit Gateway의 정책 기반 라우팅(PBR)은 소스·목적지 IP, 포트, 프로토콜로 구성된 5-튜플을 기준으로 트래픽을 분류하여 서로 다른 라우팅 테이블로 전달합니다. 이를 통해 트래픽 유형별로 세분화된 라우팅 제어가 가능해지며, 참조 아키텍처와 세 가지 활용 사례가 함께 소개됩니다.
- **[AWS Network Firewall 프록시 및 네이티브 NAT Gateway 통합](https://aws.amazon.com/blogs/networking-and-content-delivery/aws-network-firewall-proxy-and-native-nat-gateway-integration/)** — AWS Network Firewall이 명시적 프록시 모드로 HTTP/HTTPS 트래픽을 필터링하는 동시에, 나머지 트래픽은 라우팅 방화벽으로 검사하며, 중복·비중복 소스 VPC의 아웃바운드 트래픽을 Network Firewall이 관리하는 NAT Gateway를 통해 중앙 집중식으로 처리할 수 있게 되었습니다. 이 통합으로 아웃바운드 보안 아키텍처가 단순화됩니다.
- **[Amazon Route 53 프라이빗 엔드포인트 헬스 체크를 통한 빠른 장애 조치](https://aws.amazon.com/blogs/networking-and-content-delivery/fast-failover-with-amazon-route-53-private-endpoint-health-checks/)** — Amazon Route 53 프라이빗 엔드포인트 헬스 체크는 VPC 내부의 프라이빗 엔드포인트에 대해 CloudWatch와 Lambda 커스텀 루프 없이 네이티브 DNS 장애 조치를 제공합니다. 이를 통해 프라이빗 환경에서도 빠르고 간결한 복원력 패턴을 구현할 수 있습니다.
- **[AWS Transit Gateway 방화벽 정책에 리소스 컨텍스트 도입](https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-resource-context-for-firewall-policies-with-aws-transit-gateway/)** — AWS Transit Gateway가 VPC, 서브넷, 보안 그룹, 어태치먼트 등 AWS 리소스 컨텍스트를 서드파티 방화벽과 공유하여, IP 주소 대신 리소스 구성 방식을 기반으로 방화벽 정책을 작성할 수 있게 되었습니다. Gateway Load Balancer 네트워크 함수 어태치먼트 생성 및 컨텍스트 공유 활성화 방법도 함께 소개됩니다.
- **[AWS Cloud WAN과 Amazon VPC Lattice로 사업 부문 간 연결 구현](https://aws.amazon.com/blogs/networking-and-content-delivery/connect-business-units-with-aws-cloud-wan-and-amazon-vpc-lattice/)** — 중복 IP 대역, 방화벽 규칙 난립, 강하게 결합된 라우팅 문제를 안고 있는 기업이 AWS Cloud WAN과 Amazon VPC Lattice를 함께 활용하면 자회사·사업부·인수 조직 간 워크로드를 효율적으로 연결할 수 있습니다. 서로 다른 운영 모델에 맞는 세 가지 설계 패턴이 제시됩니다.

## 2026-11-19 · 주간 요약

- **[새 Site-to-Site VPN 연결의 기본 암호화 알고리즘이 권장 설정으로 변경됩니다](https://aws.amazon.com/blogs/networking-and-content-delivery/new-site-to-site-vpn-connections-will-default-to-recommended-cryptography/)** — 2027년 3월 1일부터 새로 생성되는 AWS Site-to-Site VPN 연결은 IKEv2, AES256-GCM-16, SHA2-384, Diffie-Hellman 그룹 20 등 권장 암호화 알고리즘만 기본값으로 사용합니다. 기존 연결은 영향을 받지 않으며, 변경 전에 기존 터널을 감사하고 마이그레이션하는 방법을 안내합니다.
- **[Amazon CloudFront Functions에서 네트워크 호출 기능 도입](https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-network-calls-in-amazon-cloudfront-functions/)** — Amazon CloudFront Functions에서 외부 네트워크 호출이 가능해져, 엣지 위치에서 리디렉션·오리진 라우팅·헤더 수정 외에도 외부 데이터를 참조하는 비즈니스 로직을 낮은 지연 시간으로 실행할 수 있습니다. 이를 통해 CloudFront 엣지에서 처리할 수 있는 로직의 범위가 크게 확장됩니다.
- **[Amazon Bedrock AgentCore를 위한 올바른 네트워크 아키텍처 선택](https://aws.amazon.com/blogs/networking-and-content-delivery/choosing-the-right-network-architecture-for-amazon-bedrock-agentcore/)** — 이 포스트는 Amazon Bedrock AgentCore에서 Amazon VPC 내 프라이빗 리소스에 접근하는 두 가지 옵션인 AgentCore 런타임 VPC 지원과 VPC Lattice를 활용한 AgentCore Gateway를 비교합니다. 액세스 패턴과 계정 구조에 따라 적합한 아키텍처를 선택하는 기준을 제시합니다.
- **[AWS Cloud WAN 프라이빗 연결을 위한 Amazon Route 53 Global Resolver 하이브리드 DNS](https://aws.amazon.com/blogs/networking-and-content-delivery/hybrid-dns-with-amazon-route-53-global-resolver-for-private-connections-on-aws-cloud-wan/)** — Amazon Route 53 Global Resolver가 AWS Cloud WAN을 통해 온프레미스 및 지사 클라이언트에 프라이빗 애니캐스트 DNS 확인을 제공하며, 자동 멀티 리전 장애 조치, 세그먼트별 DNS 뷰, 중앙 집중식 쿼리 로깅을 사이트별 별도 구성 없이 지원합니다. 이를 통해 하이브리드 환경에서 복원력 있는 DNS 아키텍처를 간소화할 수 있습니다.

## 2026-11-17 · 주간 요약

- **[AWS Transit Gateway 및 AWS Cloud WAN의 1:1 NAT 소개](https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-11-nat-on-aws-transit-gateway-and-aws-cloud-wan/)** — AWS Transit Gateway와 AWS Cloud WAN에 1:1 NAT 기능이 추가되어, 중복 IP 주소를 가진 네트워크 간 연결 문제를 해결할 수 있습니다. 리전 내 Private NAT Gateway와의 네이티브 통합을 통해 네트워크 재번호 부여나 별도 NAT 솔루션 없이 각 네트워크에 고유한 IP 범위를 할당할 수 있습니다.
- **[Amazon VPC Lattice를 활용한 AWS 상의 서드파티 연결을 위한 단방향 엣지 계층 구축](https://aws.amazon.com/blogs/networking-and-content-delivery/building-a-unidirectional-edge-layer-for-third-party-connectivity-on-aws-with-amazon-vpc-lattice/)** — Amazon VPC Lattice와 AWS PrivateLink를 결합하면, 라우팅된 네트워크 경로를 생성하지 않고도 파트너·벤더 등 외부 플랫폼과 인그레스·이그레스 양방향 서비스 교환이 가능합니다. 이를 통해 양방향 네트워크 연결로 인한 노출 범위 확대 없이 서드파티 연결을 안전하게 구현할 수 있습니다.

## 2026-11-14 · 주간 요약

- **[AWS Cloud WAN Flow Logs로 글로벌 트래픽 모니터링하기](https://aws.amazon.com/blogs/networking-and-content-delivery/monitoring-global-traffic-with-aws-cloud-wan-flow-logs/)** — AWS Cloud WAN Flow Logs는 글로벌 네트워크 전반의 플로우 수준 트래픽을 캡처하며, 코어 네트워크·엣지·어태치먼트 범위에서 생성한 로그를 Amazon CloudWatch Logs, Amazon S3, Amazon Data Firehose로 게시할 수 있습니다. Amazon Athena와 CloudWatch Logs Insights를 활용해 세그먼트 간·리전 간 트래픽 및 드롭을 분석하는 방법을 소개합니다.

## 2026-11-10 · 주간 요약

- **[Amazon VPC Lattice에서 외부 gRPC 클라이언트 인증하기](https://aws.amazon.com/blogs/networking-and-content-delivery/authenticate-external-grpc-clients-with-amazon-vpc-lattice/)** — 외부 gRPC 클라이언트가 JWT를 사용하는 반면 Amazon VPC Lattice는 SigV4 서명을 신뢰하는 구조적 차이를 해소하기 위해, Application Load Balancer가 JWT를 검증하고 Amazon ECS 프록시가 해당 ID를 SigV4로 변환하는 인그레스 계층 구성 방법을 소개합니다. 이를 통해 HTTP/2 기반 gRPC 통신을 유지하면서 VPC Lattice 인증 정책으로 서비스별 세밀한 액세스 제어를 적용할 수 있습니다.

## 2026-11-06 · 주간 요약

- **[AWS Client VPN에 디바이스 상태 평가 기능 도입](https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-device-posture-assessment-for-aws-client-vpn/)** — AWS Client VPN이 디바이스 상태 평가 기능을 제공하여, CrowdStrike·Jamf·JumpCloud 등 디바이스 신뢰 공급자를 등록하고 Cedar 정책을 작성하면 터널 연결 시 및 세션 중 지속적으로 디바이스 건강 상태를 조건으로 액세스를 제어할 수 있습니다. 섀도 모드와 연결 로그를 활용해 정책을 실제 적용 전에 테스트할 수 있어 운영 안전성이 높아집니다.
- **[네트워크 세그먼트에 대한 프라이빗 액세스를 위한 터널 엔드포인트 도입](https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-tunnel-endpoints-for-private-access-to-network-segments/)** — AWS PrivateLink 기반의 새로운 VPC 엔드포인트 유형인 터널 엔드포인트가 출시되어, 한 VPC의 애플리케이션이 다른 VPC의 전체 CIDR 블록 범위에 프라이빗으로 액세스할 수 있습니다. 네트워크 소유자가 CIDR 블록을 한 번만 공유하면 이후 생성되는 리소스를 포함한 해당 범위 내 모든 리소스에 접근할 수 있어 관리 부담이 줄어듭니다.

## 2026-11-04 · 주간 요약

- **[Amazon Route 53 API에 변경 기반 스로틀링 도입](https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-change-based-throttling-for-amazon-route-53-apis/)** — Amazon Route 53이 변경 기반 스로틀링 방식을 도입하고 기본 API 요청 속도를 초당 5건에서 10건으로 두 배 늘렸습니다. 계정별로 요청 속도 한도와 변경 처리량 한도를 분리 관리하는 새 모델과 대규모 DNS 자동화 모범 사례를 소개합니다.
- **[Bring Your Own ASN(BYOASN)을 활용한 AWS Direct Connect 퍼블릭 VIF의 데이터 주권 적용](https://aws.amazon.com/blogs/networking-and-content-delivery/use-bring-your-own-asn-byoasn-to-enforce-data-sovereignty-on-aws-direct-connect-public-vifs/)** — SaaS 공급자가 AWS Direct Connect 퍼블릭 VIF에 BYOASN을 적용해 리전별로 고유한 ASN을 할당하면, 최종 고객이 표준 BGP AS_PATH 신호만으로 데이터 주권을 적용할 수 있어 취약한 리전별 프리픽스 목록에 의존할 필요가 없어집니다.
- **[Network Load Balancer 패스스루를 활용한 QUIC 기반 mTLS로 자율 주행 플릿 통신 보안 확보](https://aws.amazon.com/blogs/networking-and-content-delivery/securing-autonomous-fleet-communications-at-scale-with-mtls-over-quic-using-network-load-balancer-passthrough/)** — AWS Network Load Balancer 패스스루 모드와 QUIC 프로토콜을 결합해 엔드투엔드 상호 TLS(mTLS) 인증 아키텍처를 구성하는 방법을 소개합니다. AWS Load Balancer Controller를 통해 Amazon EKS의 quic-go 서버 파드로 QUIC 트래픽을 라우팅하고, 자율 드론 같은 지연 시간에 민감한 플릿 워크로드에 디바이스별 인증서 인증을 적용하는 방법을 설명합니다.

## 2026-10-30 · 주간 요약

- **[서비스 삽입을 활용한 지역 세분화 AWS Cloud WAN 설계](https://aws.amazon.com/blogs/networking-and-content-delivery/designing-geo-segmented-aws-cloud-wan-with-service-insertion/)** — 데이터 레지던시 요건을 충족하기 위해 리전 내 트래픽을 리전 안에 유지하면서 중앙 집중식 보안 검사를 수행하는 AWS Cloud WAN 참조 아키텍처를 소개합니다. 4개 세그먼트·멀티 리전 구성에서 Network Function Groups를 활용한 지역 제한 세그먼트 설계와 듀얼 홉 대 싱글 홉 트레이드오프, NFG 주요 제약 사항을 다룹니다.

## 2026-10-27 · 주간 요약

- **[re:Invent 2026 AWS 네트워킹 및 콘텐츠 전송 가이드](https://aws.amazon.com/blogs/networking-and-content-delivery/your-aws-networking-and-content-delivery-guide-to-reinvent-2026/)** — AWS 네트워킹 및 콘텐츠 전송(CDN) 팀이 2026년 11월 30일부터 12월 4일까지 라스베이거스에서 열리는 re:Invent 참가 가이드를 공개했습니다. 5일간의 세션을 통해 클라우드 네트워킹의 미래 방향을 살펴볼 수 있는 기회를 제공합니다.

## 2026-10-21 · 주간 요약

- **[Amazon VPC Lattice에서 프라이빗 도메인 이름 대상 사용하기](https://aws.amazon.com/blogs/networking-and-content-delivery/use-private-domain-name-targets-with-amazon-vpc-lattice/)** — VPC Lattice가 프라이빗 도메인 이름 대상을 지원하게 되어, Route 53 프라이빗 호스팅 영역이나 온프레미스 DNS 서버에서만 확인되는 이름을 리소스 구성의 대상으로 지정할 수 있습니다. 이 게시물은 DNS 확인 유형과 소스 선택 방법을 설명하고, 계정 간 프라이빗 서비스 공유를 위한 두 가지 배포 패턴을 안내합니다.

## 2026-10-20 · 주간 요약

- **[Amazon CloudFront가 AWS MCP Server를 보호하고 가속화하는 방법](https://aws.amazon.com/blogs/networking-and-content-delivery/how-amazon-cloudfront-secures-and-accelerates-the-aws-mcp-server/)** — AWS MCP Server는 Amazon CloudFront의 750개 이상의 PoP(Points of Presence)를 통해 수십만 개의 AWS 계정에서 발생하는 월 수백만 건의 도구 호출을 처리하며, CloudFront가 엣지에서 보안과 성능 가속을 동시에 제공한다.

## 2026-10-08 · 주간 요약

- **[Amazon VPC Lattice와 Amazon API Gateway를 활용한 계정 간 카나리 라우팅](https://aws.amazon.com/blogs/networking-and-content-delivery/cross-account-canary-routing-with-amazon-vpc-lattice-and-amazon-api-gateway/)** — 모놀리스를 마이크로서비스로 전환할 때 서비스별로 별도 AWS 계정을 사용하는 경우, Amazon VPC Lattice와 Amazon API Gateway를 결합해 다른 계정의 신규 서비스로 소량의 실제 트래픽을 정밀하게 전환하는 계정 간 카나리 라우팅 방법을 소개합니다. 이를 통해 격리된 계정 구조를 유지하면서도 안전하고 점진적인 마이그레이션이 가능합니다.

## 2026-10-07 · 주간 요약

- **[Kiro 에이전틱 IDE로 AWS 인터커넥트 프로비저닝 – 멀티클라우드 연결](https://aws.amazon.com/blogs/networking-and-content-delivery/provisioning-aws-interconnect-multicloud-with-the-kiro-agentic-ide/)** — Kiro 에이전틱 IDE를 활용해 AWS와 Google Cloud, Microsoft Azure, Oracle Cloud Infrastructure 간 프라이빗 멀티클라우드 인터커넥트를 프로비저닝하는 방법을 소개합니다. 인수합병이나 기존 인프라 등으로 멀티클라우드 환경이 일반화된 상황에서, 네트워크 엔지니어가 두 환경을 안전하게 연결하는 작업을 에이전틱 IDE로 자동화하는 실용적 접근법을 다룹니다.

## 2026-10-06 · 주간 요약

- **[AWS Direct Connect 정액제 요금으로 예측 가능한 비용 실현](https://aws.amazon.com/blogs/networking-and-content-delivery/powering-predictable-costs-with-aws-direct-connect-flat-rate-pricing/)** — AWS Direct Connect가 정액제(flat-rate) 요금 옵션을 제공하여, 기존 전용선·MPLS 방식처럼 데이터 전송량에 관계없이 일정한 네트워킹 비용을 유지할 수 있게 되었습니다. 클라우드 전환 후에도 온프레미스 수준의 예측 가능한 비용 구조를 원하는 조직에 적합한 선택지입니다.
- **[Amazon CloudFront와 AWS WAF로 엣지에서 MCP 엔드포인트 보호하기](https://aws.amazon.com/blogs/networking-and-content-delivery/protect-mcp-endpoints-at-the-edge-with-amazon-cloudfront-and-aws-waf/)** — AWS WAF를 Amazon CloudFront와 함께 사용하면 AI 에이전트 간 통신 표준으로 자리잡은 MCP(Model Context Protocol) 엔드포인트를 엣지에서 보안하고 관측성을 확보할 수 있습니다. 2026-07-28 MCP 개정으로 프로토콜이 스테이트리스 구조로 재설계되면서 CloudFront·WAF 기반의 엣지 보호 적용이 더욱 용이해졌습니다.

## 2026-10-01 · 주간 요약

- **[EC2 리소스 태그와 넥스트홉 메타데이터로 VPC Flow Logs 간소화하기](https://aws.amazon.com/blogs/networking-and-content-delivery/simplify-vpc-flow-logs-with-ec2-resource-tags-and-next-hop-metadata/)** — Amazon VPC Flow Logs 버전 11에 새롭게 추가된 EC2 리소스 태그 및 넥스트홉 메타데이터 필드를 활용하면, 별도의 커스텀 보강 파이프라인 없이도 네트워크 트래픽 분석을 간소화할 수 있습니다.

## 2026-09-29 · 주간 요약

- **[UDP 트래픽을 온프레미스 Network Load Balancer 대상으로 라우팅하기](https://aws.amazon.com/blogs/networking-and-content-delivery/routing-udp-to-on-premises-network-load-balancer-targets/)** — 온프레미스에 남아 있는 워크로드(가상 데스크톱 게이트웨이, IPsec VPN 헤드엔드 등)를 AWS 글로벌 네트워크를 통해 연결하는 방법을 소개하며, Network Load Balancer의 UDP 지원을 활용해 온프레미스 대상으로 트래픽을 라우팅하는 아키텍처를 설명합니다.

## 2026-09-26 · 주간 요약

- **[AI 에이전트와 MCP를 활용한 AWS 네트워크 운영 AI 모범 사례](https://aws.amazon.com/blogs/networking-and-content-delivery/ai-best-practices-for-aws-network-operations-with-ai-agents-and-mcp/)** — AI 에이전트와 MCP(Model Context Protocol)를 활용해 AWS 네트워크 운영을 자동화하는 모범 사례를 소개하며, 24/7 운영 팀을 위한 AWS DevOps Agent·Amazon Bedrock AgentCore 활용법과 개발·트리아지 단계에서 엔지니어가 활용할 수 있는 에이전틱 진단 방법을 다룹니다.

## 2026-09-17 · 주간 요약

- **[AWS Network Firewall에 적합한 검사 아키텍처 선택하기](https://aws.amazon.com/blogs/networking-and-content-delivery/choosing-the-right-inspection-architecture-for-aws-network-firewall/)** — 다중 VPC·다중 계정 환경에서 AWS Network Firewall을 배포할 때 선택할 수 있는 세 가지 패턴(전통적 검사 VPC, 2025년 5월 출시된 Multiple VPC Endpoints, 2025년 7월 출시된 Transit Gateway Native Attachment)을 비교하고, 각 패턴의 적합한 사용 사례를 안내합니다.

## 2026-09-09 · 주간 요약

- **[AWS가 라우팅 컨트롤 플레인을 통합하여 네트워크 가용성과 성능을 개선한 방법](https://aws.amazon.com/blogs/networking-and-content-delivery/how-aws-unified-its-routing-control-plane-to-improve-network-availability-and-performance/)** — AWS는 39개 리전, 123개 가용 영역, 750개 이상의 PoP에 걸친 보더 네트워크의 라우팅 컨트롤 플레인을 통합하여 가용성과 성능을 향상시켰습니다. 이 글은 API 호출, Amazon CloudFront 스트리밍, Amazon Route 53 도메인 해석 등 모든 트래픽 경로에 영향을 미치는 컨트롤 플레인 통합의 배경과 네트워킹 관점의 의미를 설명합니다.

## 2026-09-05 · 주간 요약

- **[Amazon VPC Lattice를 활용한 AWS PrivateLink 인터페이스 엔드포인트 중앙 집중화 시기와 방법](https://aws.amazon.com/blogs/networking-and-content-delivery/when-and-how-to-centralize-aws-privatelink-interface-endpoints-with-amazon-vpc-lattice/)** — 대규모 멀티 계정 AWS 환경에서 VPC와 계정 수가 늘어날수록 각 VPC에 동일한 AWS PrivateLink 인터페이스 엔드포인트를 개별 프로비저닝하면 비용 증가, 정책 불일치, 운영 부담이 발생한다. Amazon VPC Lattice를 활용해 엔드포인트를 중앙 집중식으로 관리하면 이러한 문제를 해소하고 일관된 엔드포인트 정책과 비용 효율성을 확보할 수 있다.

## 2026-09-03 · 주간 요약

- **[Gateway Load Balancer TCP Reset으로 트래픽 중단 최소화](https://aws.amazon.com/blogs/networking-and-content-delivery/reduce-traffic-interruptions-with-gateway-load-balancer-tcp-reset/)** — Gateway Load Balancer(GWLB) 뒤의 방화벽 또는 보안 어플라이언스가 장애를 일으킬 때, 기존에는 TCP 재시도 및 지수 백오프 메커니즘이 완료될 때까지 수 분간 연결이 중단될 수 있었습니다. 이제 GWLB의 TCP Reset 기능을 통해 장애 발생 시 즉시 TCP RST 패킷을 전송하여 연결 중단 시간을 대폭 줄일 수 있습니다.

## 2026-09-01 · 주간 요약

- **[VPC Encryption Controls로 연결 패턴 전반에 전송 중 암호화 구현하기](https://aws.amazon.com/blogs/networking-and-content-delivery/implementing-encryption-in-transit-across-connectivity-patterns-with-vpc-encryption-controls/)** — VPC Encryption Controls를 활용해 Amazon EC2 인스턴스를 포함한 다양한 네트워크 경로에서 전송 중 암호화를 일관되게 적용하는 방법을 소개합니다. 보안 및 컴플라이언스 팀이 암호화되지 않은 트래픽을 정책으로 차단할 수 있어 네트워킹 보안 거버넌스를 강화할 수 있습니다.
- **[AWS와 Microsoft Azure, 멀티클라우드 네트워킹 확장을 위해 협력](https://aws.amazon.com/blogs/networking-and-content-delivery/aws-and-microsoft-azure-collaborate-to-expand-multicloud-networking/)** — AWS와 Microsoft Azure가 협력하여 두 클라우드 간 고성능 프라이빗 연결을 간소화하는 멀티클라우드 네트워킹 솔루션을 제공하기 시작했습니다. 기존에 복잡한 물리 인프라와 다수의 연결 공급자를 통해 수 주~수 개월이 걸리던 프로비저닝 과정을 대폭 단축할 수 있게 됩니다.

## 2026-08-27 · 주간 요약

- **[CloudFront VPC Origins와 고급 라우팅을 활용한 멀티 리전 액티브-액티브 아키텍처 구축](https://aws.amazon.com/blogs/networking-and-content-delivery/building-multi-region-active-active-architectures-with-cloudfront-vpc-origins-and-advanced-routing/)** — Amazon CloudFront VPC Origins(2024년 11월 출시)를 활용해 멀티 리전 액티브-액티브 아키텍처를 구성하는 방법을 소개하며, 트래픽 라우팅·세션 일관성·자동 장애 조치를 통한 가용성 유지 방안을 다룹니다.

## 2026-08-25 · 주간 요약

- **[CloudFront Functions 통합 로깅](https://aws.amazon.com/blogs/networking-and-content-delivery/cloudfront-functions-unified-logging/)** — CloudFront Functions의 로그를 Amazon CloudWatch Logs로 통합 전송하는 기능이 추가되어, 토큰 검증 결과나 헤더 정보 등 함수 실행 내역을 단일 위치에서 확인할 수 있게 되었습니다. 기존에는 CloudFront Realtime Logs 등 여러 경로를 통해 분산 수집해야 했던 관측성 문제가 개선됩니다.
- **[Amazon Route 53 Global Resolver를 활용한 다중 계정 환경의 공유 DNS 뷰](https://aws.amazon.com/blogs/networking-and-content-delivery/shared-dns-views-for-multi-account-environments-with-amazon-route-53-global-resolver/)** — Amazon Route 53 Global Resolver의 DNS 뷰 기능을 통해 네트워킹 팀은 중앙 집중식으로 공유 이름 확인을 제어하면서, 애플리케이션 팀은 계정 간 아키텍처에서도 자체 DNS 레코드를 독립적으로 관리할 수 있습니다. 이를 통해 다중 계정 환경에서 중앙 제어와 팀 자율성 간의 균형을 유지하는 DNS 운영이 가능해집니다.

## 2026-08-22 · 주간 요약

- **[NEL로 클라이언트 측 네트워크 장애에 대한 관측성 확보하기](https://aws.amazon.com/blogs/networking-and-content-delivery/gain-visibility-into-client-side-network-failures-with-nel/)** — NEL(Network Error Logging)을 활용하면 DNS 해석 실패, TCP 타임아웃 등 서버 로그에 남지 않는 클라이언트 측 네트워크 장애를 수집·분석할 수 있습니다. CDN 환경에서 특정 오리진에 귀속하기 어려운 연결 문제를 파악하는 데 네트워킹 관측성 측면에서 실질적인 도움이 됩니다.

## 2026-08-15 · 주간 요약

- **[Amazon VPC Lattice를 활용한 에이전트 AI의 제로 트러스트 네트워킹](https://aws.amazon.com/blogs/networking-and-content-delivery/zero-trust-networking-for-agentic-ai-with-amazon-vpc-lattice/)** — 민감한 데이터가 저장된 프라이빗 Amazon VPC 환경에서 AI 에이전트가 안전하게 데이터에 접근할 수 있도록, Amazon VPC Lattice를 기반으로 한 제로 트러스트 네트워킹 아키텍처 적용 방법을 소개합니다. 기존 네트워킹 방식의 한계를 극복하고 에이전트 AI 워크로드에 적합한 ID 인식 액세스 제어를 구현할 수 있습니다.

## 2026-08-14 · 주간 요약

- **[CLI 지원 및 관리자 제어 기능을 갖춘 차세대 AWS VPN Client 출시](https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-the-next-generation-aws-vpn-client-with-cli-support-and-admin-controls/)** — AWS가 OpenVPN3 기반으로 완전히 재설계한 차세대 AWS VPN Client를 발표했습니다. 완전한 CLI 인터페이스, 엔터프라이즈 관리자 제어 기능을 새롭게 제공하면서 기존 AWS Client VPN 엔드포인트와의 하위 호환성도 유지합니다.

## 2026-08-12 · 주간 요약

- **[AWS Network Firewall 배포 모델: Transit Gateway 어태치먼트와 다중 VPC 엔드포인트](https://aws.amazon.com/blogs/networking-and-content-delivery/deployment-models-for-aws-network-firewall-transit-gateway-attachment-and-multiple-vpc-endpoints/)** — AWS Network Firewall의 두 가지 주요 배포 모델—Transit Gateway 어태치먼트를 활용한 중앙 집중식 검사와 다중 VPC 엔드포인트를 활용한 분산형 배포—의 아키텍처 패턴을 소개합니다. 중앙 집중식 모델의 운영 복잡성과 분산형 모델의 비용·관리 부담을 각각 어떻게 완화할 수 있는지 실질적인 참조 아키텍처를 제시합니다.

## 2026-08-11 · 주간 요약

- **[Amazon VPC Lattice를 활용한 WebSocket 기반 실시간 애플리케이션 구축](https://aws.amazon.com/blogs/networking-and-content-delivery/building-real-time-applications-with-websocket-using-amazon-vpc-lattice/)** — TLS 리스너와 리소스를 갖춘 Amazon VPC Lattice 서비스를 통해 WebSocket 연결을 구현하는 아키텍처 패턴과 트래픽 흐름을 소개합니다. East-West(AWS 내부) 및 North-South(인터넷-AWS 간) 연결 시나리오를 비교하여 워크로드에 적합한 방식을 선택할 수 있도록 트레이드오프를 분석합니다.

## 2026-08-05 · 주간 요약

- **[보안 아웃바운드 연결을 위한 Network Firewall 프록시 재소개](https://aws.amazon.com/blogs/networking-and-content-delivery/reintroducing-network-firewall-proxy-for-secure-egress-connectivity/)** — AWS Network Firewall이 명시적 프록시로 동작할 수 있는 기능이 re:Invent 2025 프리뷰를 거쳐 정식 출시됩니다. 별도의 프록시 제품 없이 기존 Network Firewall의 모든 보안 정책을 그대로 활용해 아웃바운드 트래픽을 제어할 수 있어 운영 복잡성이 줄어듭니다.
- **[배포 전 AWS 리전 네트워크 지연 시간 측정하기](https://aws.amazon.com/blogs/networking-and-content-delivery/measuring-network-latency-to-aws-region-before-deployment/)** — AWS 리전 선택 시 단순한 지리적 근접성 대신 실제 네트워크 지연 시간을 측정하는 방법을 소개합니다. 복잡한 실제 환경에서는 지리적 가정만으로는 최적 리전을 판단하기 어렵기 때문에, 배포 전 실측 기반의 의사결정이 중요합니다.

## 2026-07-25 · 주간 요약

- **[Amazon CloudFront의 FIFA 월드컵 2026 트래픽 처리 사례](https://aws.amazon.com/blogs/networking-and-content-delivery/how-amazon-cloudfront-delivered-traffic-for-the-fifa-world-cup-2026/)** — 스페인이 연장전에서 결승골을 넣은 순간 수천만 개의 스트림이 동시에 급증했으며, Amazon CloudFront는 해당 시점에 117 Tbps 이상의 트래픽을 처리했습니다. 이 사례는 대규모 글로벌 이벤트에서 CloudFront의 엣지 네트워크가 어떻게 급격한 트래픽 폭증을 감당하는지를 보여줍니다.
- **[Amazon VPC Route Server와 AWS Transit Gateway를 활용한 중앙 집중식 VPC 트래픽 검사](https://aws.amazon.com/blogs/networking-and-content-delivery/centralized-vpc-inspection-with-amazon-vpc-route-server-and-aws-transit-gateway/)** — 여러 스포크 VPC의 트래픽을 AWS Transit Gateway를 통해 전용 검사 VPC로 전달하고, 방화벽 어플라이언스가 이를 검사한 뒤 전달하는 중앙 집중식 보안 아키텍처를 소개합니다. Amazon VPC Route Server를 활용하면 검사 VPC 내 라우팅 구성의 복잡성을 줄이고 동적 경로 관리를 단순화할 수 있습니다.

## 2026-07-23 · 주간 요약

- **[계정 수명 주기 이벤트 중 Amazon Route 53 도메인 보호: 멀티 계정 조직의 도메인 거버넌스 모범 사례](https://aws.amazon.com/blogs/networking-and-content-delivery/protect-amazon-route-53-domains-during-account-lifecycle-events-best-practices-for-domain-governance-in-multi-account-organizations/)** — AWS 계정 폐쇄 시 Amazon Route 53에 등록된 도메인을 적절히 관리하지 않으면 웹사이트 중단, 이메일 장애, SSL 인증서 검증 실패 등 심각한 장애로 이어질 수 있습니다. 이 글은 멀티 계정 조직 환경에서 계정 수명 주기 전반에 걸쳐 도메인을 안전하게 보호하기 위한 거버넌스 모범 사례를 제시합니다.
- **[올바른 AWS 프라이빗 연결 옵션 선택: 의사결정 프레임워크](https://aws.amazon.com/blogs/networking-and-content-delivery/selecting-the-right-aws-private-connectivity-options-a-decision-framework/)** — AWS Direct Connect, AWS Direct Connect SiteLink, AWS Interconnect(라스트 마일 및 멀티클라우드) 등 프라이빗 연결 옵션이 다양해지면서 잘못된 선택은 과잉 프로비저닝이나 출시 지연으로 이어질 수 있습니다. 이 글은 각 옵션의 특성과 적합한 사용 사례를 기반으로 최적의 프라이빗 연결을 선택할 수 있는 의사결정 프레임워크를 제공합니다.
- **[Network Load Balancer 리스너 규칙으로 듀얼 스택 아키텍처 통합](https://aws.amazon.com/blogs/networking-and-content-delivery/consolidate-dual-stack-architectures-with-listener-rules-for-network-load-balancer/)** — AWS가 Network Load Balancer(NLB)에 리스너 규칙 기능을 출시하여, 단일 듀얼 스택 NLB가 소스 IP 주소 유형에 따라 IPv6 클라이언트 트래픽은 IPv6 대상으로, IPv4 클라이언트 트래픽은 IPv4 대상으로 각각 라우팅할 수 있게 되었습니다. 프로토콜 변환 없이 양쪽 주소 체계 모두에서 소스 IP가 완전히 보존되어 듀얼 스택 아키텍처를 단순화할 수 있습니다.

## 2026-07-22 · 주간 요약

- **[Magnite가 Amazon VPC Route Server와 BGP를 활용해 동적 하이브리드 클라우드 라우팅을 구축하는 방법](https://aws.amazon.com/blogs/networking-and-content-delivery/how-magnite-uses-amazon-vpc-route-server-and-border-gateway-protocol-bgp-to-build-dynamic-hybrid-cloud-routing/)** — 최대 독립 셀사이드 광고 기업인 Magnite는 하루 1조 건 이상의 광고 요청을 처리하기 위해 Amazon VPC Route Server와 BGP를 결합해 AWS와 자체 데이터센터 간 동적 라우팅을 구현했습니다. 이를 통해 결정론적 트래픽 스티어링과 빠른 장애 조치를 실현하며 네트워크 동작을 애플리케이션 수준에서 제어합니다.

## 2026-07-21 · 주간 요약

- **[LBC Ingress에서 Gateway API로 마이그레이션하는 툴킷 소개](https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-the-lbc-ingress-to-gateway-api-migration-toolkit/)** — AWS Load Balancer Controller(LBC)의 Ingress 리소스를 Gateway API로 수동 전환할 때 발생하는 어노테이션·경로 규칙·TLS 설정 재작성 오류를 방지하기 위해, 검증된 가이드 방식의 마이그레이션 툴킷이 출시되었습니다. 이 툴킷은 프로덕션 트래픽 중단 위험을 줄이면서 안전하게 Gateway API로 전환할 수 있는 경로를 제공합니다.

## 2026-07-18 · 주간 요약

- **[AWS에서 엑스트라넷 구축: 안전하고 확장 가능한 파트너 연결](https://aws.amazon.com/blogs/networking-and-content-delivery/building-extranet-on-aws-secure-scalable-partner-connectivity/)** — 외부 파트너와 AWS 인프라 간 엑스트라넷 연결 시 발생하는 IP 주소 중복, 비용 증가, 커뮤니케이션 불일치 문제를 해결하는 안전하고 확장 가능한 복원력 있는 아키텍처 패턴을 소개합니다. 이 참조 아키텍처는 일반적인 설계에서 흔히 나타나는 문제를 최소화하는 데 초점을 맞춥니다.

## 2026-07-17 · 주간 요약

- **[AWS Client VPN의 Client VPN Route Enforcement로 VPN 트래픽 누출 방지](https://aws.amazon.com/blogs/networking-and-content-delivery/prevent-vpn-traffic-leaks-with-client-vpn-route-enforcement-in-aws-client-vpn/)** — AWS Client VPN에 Client VPN Route Enforcement 기능이 추가되어, 관리자가 정의한 라우팅 규칙이 클라이언트 디바이스에서 임의로 변경되는 것을 방지할 수 있게 되었습니다. 이를 통해 원격 액세스 환경에서 의도치 않은 트래픽 누출 위험을 줄이고 VPN 터널의 라우팅 무결성을 유지할 수 있습니다.

## 2026-07-16 · 주간 요약

- **[Amazon EC2에서 Layer 2 네트워킹 설정하기](https://aws.amazon.com/blogs/networking-and-content-delivery/setting-up-layer-2-networking-on-amazon-ec2/)** — Amazon VPC가 기본적으로 지원하지 않는 Layer 2 네트워크 통신이 필요한 워크로드(산업 제어 시스템 등)를 Amazon EC2에서 실행하는 방법을 소개합니다. 적절한 접근 방식을 통해 L2 의존성을 가진 워크로드를 AWS 환경으로 마이그레이션할 수 있습니다.
- **[IAM 조건 키를 활용한 세분화된 Amazon Route 53 액세스 제어 (3부)](https://aws.amazon.com/blogs/networking-and-content-delivery/fine-grained-amazon-route-53-access-with-iam-condition-keys-part-3/)** — 공유 환경에서 페더레이션 사용자에게 DNS 레코드 액세스를 부여할 때 발생하는 과도한 권한 문제를 해결하기 위해, IAM 조건 키를 활용한 세분화된 Amazon Route 53 액세스 제어 방법을 시리즈 3부에서 이어서 설명합니다. 이를 통해 운영 부담을 줄이고 최소 권한 원칙을 유지할 수 있습니다.
- **[CloudFront VPC Origins와 차세대 OpenSearch Serverless를 활용한 WebSocket 스트리밍 프라이빗 AI 에이전트](https://aws.amazon.com/blogs/networking-and-content-delivery/private-ai-agent-with-websocket-streaming-over-cloudfront-vpc-origins-and-the-next-generation-of-opensearch-serverless-for-knowledge-retrieval/)** — 파트너 계약서 검토를 자동화하기 위해 CloudFront VPC Origins를 통한 WebSocket 스트리밍과 차세대 OpenSearch Serverless 기반 지식 검색을 결합한 프라이빗 AI 에이전트 구축 방법을 소개합니다. 이 아키텍처는 민감한 문서를 외부에 노출하지 않고 안전하게 AI 추론을 수행할 수 있는 네트워킹 설계를 제시합니다.

## 2026-07-14 · 주간 요약

- **[CIDR 자동 확장: IP 고갈로 인한 다운타임 줄이기](https://aws.amazon.com/blogs/networking-and-content-delivery/automating-cidr-expansion-reducing-ip-exhaustion-downtime/)** — Amazon VPC의 IP 사용률을 모니터링하고 고갈 위험 감지 시 보조 CIDR과 새 서브넷을 자동으로 추가하는 서버리스 자동화 솔루션을 소개합니다. AWS Lambda, Step Functions, IPAM을 활용하며 IPAM 완전 관리·서브넷 전용·미사용 등 세 가지 운영 모드를 지원하고, SAM 명령 하나로 배포할 수 있습니다.

## 2026-07-09 · 주간 요약

- **[United Airlines가 Private NAT Gateway로 IP 고갈 문제를 해결한 방법](https://aws.amazon.com/blogs/networking-and-content-delivery/how-united-airlines-solved-ip-exhaustion-with-private-nat-gateway/)** — United Airlines는 수백 개의 AWS VPC 운영 중 IP 주소 고갈 문제에 직면했으며, Private NAT Gateway를 도입해 중복 CIDR 환경에서도 VPC 간 통신을 가능하게 하고 확장성을 확보했습니다.

## 2026-07-08 · 주간 요약

- **[AWS Lambda@Edge와 Amazon DynamoDB를 활용한 지능형 페일오버](https://aws.amazon.com/blogs/networking-and-content-delivery/intelligent-failover-using-aws-lambdaedge-and-amazon-dynamodb/)** — 리전 장애 발생 시 사용자를 동적으로 다른 엔드포인트로 전환하는 지능형 페일오버 솔루션을 소개합니다. Lambda@Edge와 DynamoDB를 결합해 사용자-엔드포인트 간 지속적 관계를 유지하면서 고가용성을 확보하는 참조 아키텍처를 제시합니다.

## 2026-07-07 · 주간 요약

- **[IAG가 Amazon VPC Lattice로 서비스 간 통신을 가속화한 방법](https://aws.amazon.com/blogs/networking-and-content-delivery/how-iag-accelerated-service-to-service-communication-with-amazon-vpc-lattice/)** — 호주·뉴질랜드 최대 손해보험사인 IAG가 서버리스 기반 디지털 엔지니어링 플랫폼에서 마이크로서비스 간 통신을 개선하기 위해 Amazon VPC Lattice를 도입한 사례를 소개합니다. VPC Lattice를 활용해 통합된 패턴과 일관된 거버넌스를 유지하면서 서비스 간 연결을 단순화하고 가속화했습니다.

## 2026-07-01 · 주간 요약

- **[Terraform과 Network MCP Server를 활용한 AWS Transit Gateway에서 AWS Cloud WAN으로의 단계적 마이그레이션](https://aws.amazon.com/blogs/networking-and-content-delivery/phased-aws-transit-gateway-to-aws-cloud-wan-migration-with-terraform-and-network-mcp-server/)** — 6단계 Terraform 접근 방식과 AWS Network MCP Server 검증을 통해 여러 리전에 걸쳐 AWS Transit Gateway에서 AWS Cloud WAN으로 단계적으로 마이그레이션하는 방법을 소개합니다. 이를 통해 복잡한 멀티 리전 네트워크 전환 작업을 체계적으로 수행하고 운영 위험을 줄일 수 있습니다.
- **[지능형 VPN 관측성: AWS Site-to-Site VPN 로그 분석](https://aws.amazon.com/blogs/networking-and-content-delivery/intelligent-vpn-observability-decoding-aws-site-to-site-vpn-logs/)** — AWS Site-to-Site VPN 연결 장애 시 수백 개의 로그 항목을 수동으로 분석하던 작업을 개선하기 위해, BGP 상태 전환과 IKE 단계 변경을 자동으로 연관 분석하여 프리픽스 할당량 위반, AS 경로 루프, 홀드 타이머 만료 등의 원인을 신속하게 파악하는 방법을 다룹니다. 이를 통해 반복적인 수동 작업을 줄이고 복구 시간을 단축할 수 있습니다.

## 2026-06-30 · 주간 요약

- **[AWS Cloud WAN 라우팅 정책: 실제 글로벌 네트워크 시나리오 – 2부](https://aws.amazon.com/blogs/networking-and-content-delivery/aws-cloud-wan-routing-policy-real-world-global-network-scenarios-part-2/)** — AWS Cloud WAN 라우팅 정책의 세 가지 핵심 구성 요소(매칭 조건, 액션, 경로 요약)를 활용해 글로벌 네트워크에서 경로 전파와 경로 선택을 세밀하게 제어하는 실제 시나리오를 다룬 2부 시리즈입니다. 1부에서 소개한 개념을 바탕으로 복잡한 멀티 리전 네트워크 환경에서의 라우팅 정책 적용 방법을 구체적으로 설명합니다.
- **[Amazon ECS 위트니스를 활용한 RADIUS용 NLB 헬스 체크 확장](https://aws.amazon.com/blogs/networking-and-content-delivery/extending-nlb-health-checks-for-radius-using-an-amazon-ecs-witness/)** — Network Load Balancer의 기본 헬스 체크는 RADIUS 서버의 도달 가능성만 확인할 뿐 실제 인증 가능 여부는 검증하지 못하는 한계가 있습니다. 이 게시물은 단일 Amazon ECS 위트니스가 애플리케이션 계층 RADIUS 프로브를 실행하고 NLB 대상 그룹 멤버십을 직접 조정하는 오픈 소스 참조 솔루션을 통해 이 문제를 해결하는 방법을 소개합니다.

## 2026-06-23 · 주간 요약

- **[VPC 리소스 게이트웨이: 구현 패턴과 활용 사례](https://aws.amazon.com/blogs/networking-and-content-delivery/vpc-resource-gateways-implementation-patterns-and-use-cases/)** — 기존 AWS PrivateLink 공급자-소비자 모델에 맞지 않거나 IP 주소 공간이 겹치는 환경에서 VPC 간 서비스 연결이 필요할 때 VPC 리소스 게이트웨이를 활용하는 구현 패턴과 사례를 소개합니다. VPC 피어링이나 AWS Transit Gateway만으로는 해결하기 어려운 복잡한 네트워킹 문제를 해소하는 방법을 다룹니다.
- **[SD-WAN 세분화를 AWS Cloud WAN으로 확장하기 – 2부](https://aws.amazon.com/blogs/networking-and-content-delivery/extending-sd-wan-segmentation-into-aws-cloud-wan-part-2/)** — SD-WAN 세분화를 AWS Cloud WAN으로 확장하는 두 편 시리즈의 2부로, 1부에서 다룬 GRE 기반 Connect 어태치먼트에 이어 멀티테넌트·규제 환경에서 엄격한 네트워크 세분화를 유지하는 구성 방법을 설명합니다. 보안·컴플라이언스 요건을 충족하면서 SD-WAN과 AWS 클라우드 네트워크를 통합하는 방법에 초점을 맞춥니다.
- **[SD-WAN 세분화를 AWS Cloud WAN으로 확장하기 – 1부](https://aws.amazon.com/blogs/networking-and-content-delivery/extending-sd-wan-segmentation-into-aws-cloud-wan-part-1/)** — 멀티테넌트·규제 환경 또는 여러 사업부를 운영하는 조직이 SD-WAN 가상 어플라이언스를 배포하고 AWS Cloud WAN을 통해 네트워크 세분화를 확장하는 방법을 소개하는 두 편 시리즈의 1부입니다. 단일하고 확장 가능한 글로벌 네트워크 아래 세분화된 환경을 통합하는 아키텍처를 다룹니다.
- **[VPC Block Public Access를 활용한 AWS IPv6 인프라 보안 모범 사례](https://aws.amazon.com/blogs/networking-and-content-delivery/best-practices-for-securing-your-ipv6-infrastructure-on-aws-using-vpc-block-public-access/)** — AWS에서 프라이빗 IPv6 리소스를 보호하면서 연결 모델의 유연성을 유지하는 모범 사례와 고려 사항을 다룹니다. VPC Block Public Access를 활용해 IPv6 네트워크 및 애플리케이션 인프라를 안전하게 구성하는 방법을 설명합니다.
- **[AWS Verified Access와 AWS Network Firewall을 활용한 제로 트러스트 액세스 보안](https://aws.amazon.com/blogs/networking-and-content-delivery/securing-zero-trust-access-with-aws-verified-access-and-aws-network-firewall/)** — 기존 VPN의 과도한 네트워크 액세스 허용 문제를 해결하기 위해 AWS Verified Access와 AWS Network Firewall을 결합해 ID 기반 액세스 제어와 세밀한 트래픽 검사를 제공하는 제로 트러스트 솔루션을 소개합니다. 내부 애플리케이션에 대한 액세스를 의도된 범위로 제한하고 보안을 강화하는 구성 방법을 설명합니다.
- **[인터넷 연결 로드 밸런서를 위한 내부 DNS 영역 배포](https://aws.amazon.com/blogs/networking-and-content-delivery/deploying-internal-dns-zones-for-internet-facing-load-balancers/)** — 인터넷 연결 Elastic Load Balancing에 프라이빗 호스팅 영역을 활용해 내부 DNS를 구성하는 방법을 다룹니다. Network Load Balancer, Application Load Balancer, Gateway Load Balancer 등 다양한 ELB 유형에 맞는 DNS 배포 패턴을 설명합니다.
- **[S3 로그와 커스텀 MCP로 AWS DevOps Agent 네트워크 조사 기능 확장 (Amazon Bedrock AgentCore 활용)](https://aws.amazon.com/blogs/networking-and-content-delivery/extending-aws-devops-agent-network-investigations-with-s3-logs-and-custom-mcp-on-amazon-bedrock-agentcore/)** — AWS Application Load Balancer에서 502 오류가 발생했을 때 API 수준 조사를 넘어 Amazon S3에 저장된 로그와 커스텀 MCP를 Amazon Bedrock AgentCore에 연결해 근본 원인을 분석하는 방법을 소개합니다. 네트워킹 장애 대응 시 AI 기반 에이전트로 조사 범위를 확장하는 실용적인 접근법을 제시합니다.
