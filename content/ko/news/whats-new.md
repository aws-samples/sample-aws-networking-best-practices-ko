---
hide:
  - toc
---
# AWS What's New — 네트워킹 (한국어 요약)

[AWS What's New](https://aws.amazon.com/new/)의 신규 발표 중 **네트워킹 관련 항목**만 추려 매일(평일) 오전 자동 요약합니다. 원문은 각 항목의 링크에서 확인하세요. 최신 항목이 맨 위에 표시됩니다.

<!-- NEWS:INSERT -->

## 2026-12-19 · 전일 업데이트

- **[AWS Control Tower AFT 1.25.0, AWS European Sovereign Cloud 및 보안 제어 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-control-tower-aft/)** — AWS Control Tower Account Factory for Terraform(AFT) 버전 1.25.0이 AWS European Sovereign Cloud에서 사용 가능해졌으며, 신규 계정 생성 시 VPC 자동 구성 및 controls-only OU 벤딩 기능이 추가되었습니다. 이를 통해 네트워킹이 미리 설정된 상태로 계정을 프로비저닝할 수 있어 운영 효율성이 향상됩니다.
- **[Amazon EC2 G7 인스턴스, AWS GovCloud (US-West) 리전에서 출시](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-g7-govcloud-west/)** — NVIDIA RTX PRO 4500 Blackwell Server Edition GPU를 탑재한 Amazon EC2 G7 인스턴스가 AWS GovCloud (US-West) 리전에서 사용 가능해졌습니다. G7 인스턴스는 G6 대비 최대 4.6배의 AI 추론 성능과 2.1배의 그래픽 성능을 제공합니다.
- **[Amazon EC2 G7 인스턴스, 추가 리전에서 출시](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-g7-additional-regions/)** — Amazon EC2 G7 인스턴스가 이스라엘(텔아비브), 아시아 태평양(서울, 도쿄), 캐나다(중부) 리전으로 확대 제공됩니다. G6 대비 최대 4.6배의 AI 추론 성능을 제공하여 언어 번역, 영상 분석, 음성 인식 등 다양한 워크로드에 활용할 수 있습니다.
- **[Amazon VPC IPAM 정책, Network Load Balancer 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/12/vpc-ipam-policies-support-nlb/)** — Amazon VPC IP Address Manager(IPAM) 정책이 인터넷 연결 Network Load Balancer(NLB)에서 사용하는 공인 IPv4 주소를 제어할 수 있도록 지원 범위가 확대되었습니다. 이를 통해 네트워크 관리자는 여러 AWS 계정과 리전에 걸쳐 NLB의 IP 할당 전략을 중앙 집중식으로 정의하고 적용할 수 있습니다.
- **[AWS Interconnect 라스트 마일, 파트너 디스커버리 서비스 출시](https://aws.amazon.com/about-aws/whats-new/2026/12/interconnect-last-mile-discovery/)** — AWS Interconnect 라스트 마일에 파트너 디스커버리 서비스가 추가되어, 사용자가 자신의 위치에서 AWS까지 연결 가능한 라스트 마일 공급자를 한 번에 검색하고 설치 시간, SLA, 지원 대역폭을 비교할 수 있게 되었습니다. 출시 시점에는 Megaport가 지원되며, 주소와 필요 대역폭, 목적지 AWS 리전을 입력하면 즉시 결과를 확인할 수 있습니다.

## 2026-12-18 · 전일 업데이트

- **[Amazon CloudWatch, AWS Config 구성 항목 수집 지원](https://aws.amazon.com/about-aws/whats-new/2026/12/cloudwatch-aws-config-items/)** — Amazon CloudWatch가 AWS Config 구성 항목(CI) 수집을 지원하여, 리소스 구성 변경 이력을 CloudWatch의 운영 텔레메트리와 함께 분석할 수 있게 되었습니다. CloudWatch Omni, Logs Insights를 통한 변경 쿼리 및 보안 그룹 규칙 개방 등 특정 변경에 대한 알람 설정이 가능합니다.
- **[AWS WAF, Agentic Offensive Framework 인프라 탐지 기능 추가](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-waf-detects-agentic-frameworks/)** — AWS WAF의 IP 평판 목록 관리형 규칙 그룹이 업데이트되어 ARTEX, PentAGI 등 11종의 Agentic Offensive Framework(AOF)와 연관된 IP 주소를 탐지할 수 있게 되었습니다. Amazon MadPot 위협 인텔리전스를 기반으로 AI 기반 자동화 공격으로부터 웹 애플리케이션과 API를 보호합니다.

## 2026-12-16 · 전일 업데이트

- **[AWS Direct Connect, 칠레 산티아고 인근 신규 로케이션 발표](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-direct-connect-santiago-scala/)** — AWS가 칠레 산티아고 인근 Scala Data Centers Huechuraba 캠퍼스에 두 번째 AWS Direct Connect 로케이션을 추가했습니다. 이 로케이션은 10 Gbps 및 100 Gbps 전용 연결과 MACsec 암호화를 지원하며, 중국을 제외한 모든 퍼블릭 AWS 리전 및 AWS GovCloud(US) 리전에 대한 프라이빗 네트워크 액세스를 제공합니다.
- **[Amazon VPC Flow Logs, AWS Transit Gateway NAT·라우팅 정책·방화벽 컨텍스트 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/12/vpc-flow-logs-tgw-nat-routing-firewall/)** — Amazon VPC Flow Logs에 AWS Transit Gateway의 1:1 NAT, 정책 기반 라우팅, 방화벽 컨텍스트 공유를 위한 네 가지 새로운 필드가 추가되었습니다. 이를 통해 NAT 변환 주소, 정책 불일치로 인한 패킷 드롭 수, 방화벽으로 전송된 소스 컨텍스트를 Flow Logs에서 직접 확인할 수 있어 Transit Gateway 네트워크의 연결 문제 해결이 더욱 빨라집니다.
- **[Amazon RDS, 이스탄불 및 하노이 AWS 로컬 존에서 제공 시작](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-rds-local-zones-istanbul-hanoi/)** — Amazon RDS가 이스탄불과 하노이의 AWS 로컬 존에서 새롭게 제공됩니다. 이를 통해 엔드 유저와 가까운 위치에서 관리형 데이터베이스를 실행하고 데이터 레지던시 요구 사항을 충족할 수 있으며, 인스턴스·자동 백업·스냅샷이 모두 로컬 존 내에 유지됩니다.
- **[AWS Network Firewall, 컨테이너 속성 필터에 논리 연산자 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/12/network-firewall-logical-operators/)** — AWS Network Firewall이 Amazon EKS 및 Amazon ECS의 컨테이너 속성 기반 검사 필터에서 OR 및 NOT 논리 연산자를 지원하게 되었습니다. 기존에는 모든 조건이 AND로만 처리되어 레이블 조합마다 별도의 컨테이너 연결이 필요했지만, 이제 하나의 컨테이너 연결에 여러 조건을 결합해 더 유연하고 간결한 방화벽 규칙을 작성할 수 있습니다.
- **[AWS Resilience Hub, 세 가지 신규 기능 추가](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-resilience-hub-adds-three-new-capabilities/)** — AWS Resilience Hub에 사용자 정의 테스트 템플릿, 사용자 정의 복원력 점수, AWS Lambda 함수에 대한 의존성 디스커버리 기능이 새롭게 추가되었습니다. 이를 통해 플랫폼 엔지니어링 및 SRE 팀이 워크로드의 복원력을 더욱 세밀하게 평가하고 강화할 수 있습니다.

## 2026-12-15 · 전일 업데이트

- **[AWS Transit Gateway에서 정책 기반 라우팅(PBR) 정식 출시](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-transit-gateway-policy-based-routing/)** — AWS Transit Gateway가 정책 기반 라우팅(Policy-Based Routing)을 정식 지원하여, 목적지 IP 주소뿐 아니라 출발지/목적지 IP, 포트, 프로토콜 등 다양한 패킷 속성을 조합해 트래픽 전달 경로를 제어할 수 있게 되었습니다. 이를 통해 트래픽 스티어링이나 워크로드 격리를 위해 복잡한 멀티-VPC 아키텍처를 구성해야 했던 운영 부담이 크게 줄어듭니다.
- **[AWS Network Firewall, 에이전틱 공격 프레임워크(AOF) 탐지 기능 추가](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-network-firewall-agentic-offensive-frameworks)** — AWS Network Firewall의 액티브 위협 방어 관리형 규칙 그룹에 ARTEX, PentAGI, Xalgorix 등 다수의 에이전틱 공격 프레임워크(AOF)에 대한 침해 지표(IoC)가 추가되었습니다. 별도의 규칙 업데이트 없이 자동으로 적용되어, AI 기반 공격 도구를 활용한 위협에 대한 방어력이 강화됩니다.

## 2026-12-12 · 전일 업데이트

- **[AWS Network Load Balancer, QUIC Connection ID 암호화 지원](https://aws.amazon.com/about-aws/whats-new/2026/12/nlb-supports-quic-cid-encryption/)** — AWS Network Load Balancer(NLB)가 QUIC Connection ID(CID) 암호화를 지원하여, QUIC 연결 ID에 포함된 라우팅 정보를 암호화함으로써 외부 관찰자가 연결을 추적하거나 백엔드 인프라를 파악하는 것을 방지합니다. 암호화 키는 AWS Secrets Manager의 ELB 관리 시크릿에 저장되며, IETF QUIC-LB 사양에 따라 NLB만이 라우팅 정보를 복호화할 수 있습니다.
- **[AWS Sign-In, AWS GovCloud (US) 리전에서 인터페이스 VPC 엔드포인트 지원](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-sign-in-vpc-govcloud-us/)** — AWS Sign-In이 AWS GovCloud (US-East) 및 AWS GovCloud (US-West) 리전에서 인터페이스 VPC 엔드포인트를 지원하여, 로그인 트래픽을 퍼블릭 인터넷을 거치지 않고 Amazon VPC 또는 온프레미스 네트워크에서 직접 전송할 수 있게 되었습니다. VPC 엔드포인트 정책을 통해 액세스 제어가 가능하며, 네트워크 격리 및 규정 준수 요구 사항을 충족하는 데 도움이 됩니다.

## 2026-12-11 · 전일 업데이트

- **[Route 53 Resolver 엔드포인트, 2세대 Outpost에서 지원 시작](https://aws.amazon.com/about-aws/whats-new/2026/12/route-53-resolver-outpost-gen-2/)** — Amazon Route 53 Resolver 엔드포인트가 멀티 랙 2세대 AWS Outposts 랙에서 사용 가능해졌습니다. 인바운드·아웃바운드 IPv4 엔드포인트를 Outpost 로컬에서 실행하여 온프레미스 네트워크와의 DNS 이름 확인을 안정적으로 유지할 수 있습니다.
- **[Amazon CloudFront VPC 오리진, TLS 리스너를 사용하는 NLB 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-cloudfront-vpc-origins-nlb-tls/)** — Amazon CloudFront의 VPC 오리진이 TLS 리스너를 사용하는 Network Load Balancer(NLB)를 지원하게 되어, NLB를 프라이빗 서브넷에 유지하면서 인터넷에 노출하지 않고 CloudFront와 연결할 수 있습니다. 기존에는 TCP 리스너를 사용하는 NLB만 지원되었으며, TLS 종료를 위해 NLB를 퍼블릭 서브넷에 배치해야 했던 제약이 해소되었습니다.

## 2026-12-10 · 전일 업데이트

- **[AWS Direct Connect, 유지보수 신호 BGP 커뮤니티 발표](https://aws.amazon.com/about-aws/whats-new/2026/12/direct-connect-maintenance-bgp/)** — AWS Direct Connect가 계획된 유지보수 이벤트 발생 시 BGP 커뮤니티(7224:2200 및 RFC 8326 GRACEFUL_SHUTDOWN 65535:0)를 경로에 첨부하여 고객이 경로 철회 전에 트래픽을 명시적으로 페일오버할 수 있도록 지원합니다. 기존 AS 경로 프리펜드 방식만으로는 트래픽 전환이 불충분한 경우가 있었으나, 이번 BGP 커뮤니티 신호 추가로 보다 안정적인 유지보수 전환이 가능해졌습니다.

## 2026-12-09 · 전일 업데이트

- **[AWS Direct Connect, 프랑스 파리 인근에서 100G 확장 발표](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-direct-connect-digitalrealty-paris)** — AWS가 프랑스 파리 인근 Digital Realty PAR7 데이터센터의 AWS Direct Connect 위치에서 MACsec 암호화를 지원하는 10Gbps 및 100Gbps 전용 연결을 확장했습니다. 이 위치에서 중국 리전을 제외한 모든 퍼블릭 AWS 리전, AWS GovCloud 리전, AWS 로컬 존에 대한 프라이빗 직접 네트워크 액세스가 가능해졌습니다.

## 2026-12-08 · 전일 업데이트

- **[AWS Direct Connect, 오하이오주 콜럼버스 인근 신규 위치 발표](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-direct-connect-edged-columbus/)** — AWS가 오하이오주 콜럼버스 인근 Edged 데이터 센터에 두 번째 AWS Direct Connect 위치를 개설했습니다. 해당 위치에서는 10Gbps 및 100Gbps 전용 연결과 MACsec 암호화를 지원하며, 중국을 제외한 모든 퍼블릭 AWS 리전 및 AWS GovCloud(US) 리전에 프라이빗 네트워크 액세스가 가능합니다.

## 2026-12-05 · 전일 업데이트

- **[AWS Interconnect - last mile, Megaport와 함께 정식 출시](https://aws.amazon.com/about-aws/whats-new/2026/12/interconnect-last-mile-ga-megaport/)** — AWS Interconnect - last mile이 Megaport와 함께 정식 출시되어, 31개국 1,200개 이상의 데이터센터에서 데이터센터·지사·코로케이션 시설을 AWS에 연결할 수 있습니다. 크로스 커넥트 주문이나 라우터 설정 없이 물리적으로 이중화된 두 위치와 4개의 중복 링크로 기본 프로비저닝되며, Direct Connect 포트까지 99.99% 가용성 SLA를 제공합니다.

## 2026-12-04 · 전일 업데이트

- **[AWS Cloud WAN, Policy Dry Run 기능 지원 시작](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-cloud-wan-policy-dry-run/)** — AWS Cloud WAN에서 코어 네트워크 정책 변경 사항을 실제 적용 전에 미리 검토할 수 있는 Policy Dry Run 기능이 출시되었습니다. 모든 세그먼트, 네트워크 기능 그룹, 엣지 위치별로 추가·삭제·변경될 경로를 사전에 확인해 잘못된 설정으로 인한 장애를 예방할 수 있습니다.

## 2026-12-03 · 전일 업데이트

- **[네트워크 운영 간소화를 위한 AWS Ops Agent 네트워킹 전문 기능, 프리뷰 출시](https://aws.amazon.com/about-aws/whats-new/2026/12/announcing-AWS-ops-agent-for-networking-preview/)** — AWS Ops Agent에 네트워킹 전문 기능이 추가되어 프리뷰로 제공됩니다. 자동화된 추론을 활용해 계정 및 리전 전반의 연결 문제 해결, 네트워크 보안 강화, 복원력 개선을 지원하며 기존 개별 API 호출 방식보다 빠르고 정확한 답변을 제공합니다.
- **[AWS Ops Agent, 네트워킹·AI·FinOps·아키텍처 전문 기능 추가](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-ops-agent-adds-domain-expertise/)** — AWS Ops Agent(구 AWS DevOps Agent)가 네트워킹, AI 워크로드 운영, FinOps, Well-Architected 최적화 영역으로 전문성을 확장했습니다. 네트워킹 기능(프리뷰)은 자동화된 추론으로 계정 간·리전 간 연결 문제를 진단하고, 누락되거나 잘못 구성된 방화벽을 탐지하며 복원력 개선 방안을 제안합니다.
- **[AWS AI Factories, 고객 데이터 센터에서 Anthropic 및 OpenAI 모델 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/12/ai-factories-frontiermodels-on-premises/)** — AWS AI Factories가 고객 자체 데이터 센터에서 Amazon Bedrock을 통해 Anthropic의 Claude 모델과 OpenAI 모델을 지원하기 시작했습니다. AI 가속기, 고성능 네트워킹, 컴퓨팅, 스토리지를 결합한 완전 관리형 인프라로 엄격한 보안·규정 준수·데이터 주권 요건을 충족하는 워크로드에 활용할 수 있습니다.

## 2026-12-02 · 전일 업데이트

- **[Amazon Bedrock AgentCore 런타임, Strands Box 지원 발표](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-runtime-strands-box/)** — Amazon Bedrock AgentCore 런타임이 AI 에이전트를 격리하고 오픈소스 정책 언어 Dogwood로 동작을 제어하는 오픈소스 샌드박스 Strands Box를 지원합니다. AgentCore CLI를 통해 프로젝트 생성부터 로컬 테스트, 프로덕션 배포까지 몇 가지 명령으로 처리할 수 있으며, 각 세션은 계층적 격리 환경에서 실행됩니다.
- **[Amazon Redshift Serverless, 설정 없이 약 2초 만에 SQL 실행 가능](https://aws.amazon.com/about-aws/whats-new/2026/12/redshift-serverless-express-configuration/)** — Amazon Redshift Serverless가 컴퓨팅 및 네트워킹 설정 없이 약 2초 만에 SQL을 실행할 수 있는 익스프레스 구성 환경을 제공합니다. 서비스 관리형 리전 엔드포인트를 통해 AWS Glue Data Catalog에 등록된 데이터, Amazon S3 Tables, Apache Iceberg 등 오픈 포맷 데이터를 쿼리할 수 있으며, 쿼리 실행 중에만 비용이 발생합니다.
- **[DuckDB용 Amazon Redshift 익스텐션, 로컬 SQL에서 웨어하우스 규모 쿼리 지원](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-redshift-duckdb-extension/)** — Amazon Redshift가 로컬 DuckDB 세션에서 Amazon Redshift SQL을 실행할 수 있는 오픈소스 DuckDB 익스텐션을 출시했습니다. 쿼리 결과는 DuckDB 릴레이션으로 반환되어 로컬 Parquet·CSV 파일과 동일한 구문에서 조인할 수 있으며, 프로비저닝 클러스터와 Amazon Redshift Serverless 모두 지원합니다.
- **[AWS Greenlight (프리뷰) 발표](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-greenlight-preview)** — AWS가 에이전트의 동작 범위를 자동으로 제어하는 자동화 추론 서비스 AWS Greenlight 프리뷰를 발표했습니다. 규정·절차·전문가 지식에서 규칙을 자동으로 도출하고, 에이전트 추적에서 명시되지 않은 규칙을 추론하며, 승인된 도구와 네트워크 액세스만 허용하는 안전한 기본 설정으로 에이전트를 시작합니다.
- **[Amazon EC2 P7-VeraRubin UltraServer 및 P7-Rubin 인스턴스 정식 출시](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ec2-p7-verarubin-rubin-available/)** — AWS가 NVIDIA Vera Rubin NVL72로 가속되는 Amazon EC2 P7-VeraRubin UltraServer와 NVIDIA Rubin GPU 기반 P7-Rubin 인스턴스를 정식 출시했습니다. P7-VeraRubin UltraServer는 단일 NVLink 도메인에 72개의 NVIDIA Rubin GPU를 연결하여 P6e-GB300 UltraServer 대비 GPU 컴퓨팅 2.3배, GPU 메모리 대역폭 2.4배를 제공하며, AI 훈련 및 추론에서 Amazon EC2 최고 수준의 GPU 성능을 실현합니다.
- **[스토리지 최적화 Amazon EC2 I9g 및 I9ge 인스턴스 출시](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ec2-i9g-and-i9ge-instances/)** — AWS Graviton5 프로세서와 3세대 AWS Nitro SSD를 탑재한 스토리지 최적화 인스턴스 Amazon EC2 I9g 및 I9ge가 정식 출시되었습니다. I9g 인스턴스는 최대 45TB NVMe 스토리지와 이전 세대 대비 최대 100% 향상된 실시간 스토리지 성능을 제공하며, 주요 클라우드 공급자 중 스토리지 최적화 인스턴스 기준 최고의 실시간 스토리지 가격 대비 성능을 자랑합니다.
- **[AWS Graviton5 기반 네트워크 최적화 Amazon EC2 C9gn 인스턴스 프리뷰 출시](https://aws.amazon.com/about-aws/whats-new/2026/12/ec2-c9gn-instances-preview/)** — AWS Graviton5 프로세서를 탑재한 네트워크 최적화 Amazon EC2 C9gn 인스턴스가 프리뷰로 제공됩니다. C9gn 인스턴스는 차세대 AWS 네트워킹 기술인 AWS Nitro v7 카드를 최초로 탑재하여 네트워크 최적화 EC2 인스턴스 중 최고 수준인 최대 600 Gbps 네트워크 대역폭과 최대 50% 향상된 패킷 처리 성능을 제공합니다.

## 2026-12-01 · 전일 업데이트

- **[AWS Interconnect - last mile, AT&T와 함께 정식 출시](https://aws.amazon.com/about-aws/whats-new/2026/11/interconnect-last-mile-ga-att/)** — AWS Interconnect - last mile이 AT&T 네트워크를 통해 정식 출시되어, 데이터 센터·지사·코로케이션 시설을 AWS에 관리형 프라이빗 연결로 이을 수 있습니다. 기본적으로 물리적으로 분리된 두 위치에 4개의 이중화 링크가 프로비저닝되며, Direct Connect 포트까지 99.99% 가용성 SLA와 무중단 유지보수를 보장합니다.
- **[AgentCore 하네스의 외부 도구 통합 간소화 기능, 프리뷰로 제공](https://aws.amazon.com/about-aws/whats-new/2026/11/agentcore-connections-preview/)** — Amazon Bedrock AgentCore가 외부 도구를 AgentCore 하네스 에이전트에 연결하는 간소화된 콘솔 경험을 프리뷰로 제공합니다. 관리자가 도구를 한 번 설정하고 허용 작업을 승인하면, 개발자는 자격 증명이나 Gateway 리소스를 직접 다루지 않고도 에이전트에 도구를 연결할 수 있습니다.
- **[Amazon EC2 M9i 인스턴스 프리뷰 발표](https://aws.amazon.com/about-aws/whats-new/2026/11/ec2-m9i-instances-preview/)** — Intel 차세대 Xeon 프로세서(코드명 Diamond Rapids)를 탑재한 Amazon EC2 M9i 인스턴스가 프리뷰로 출시되었습니다. M8i 대비 컴퓨팅 성능이 최대 47% 향상되었으며, 네트워킹 및 Amazon EBS 대역폭도 증가해 웹 애플리케이션, Java 워크로드, CPU 기반 추론 등 다양한 용도에 활용할 수 있습니다.
- **[Amazon Bedrock AgentCore 런타임, x86 아키텍처 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/11/agentcore-runtime-x86-support/)** — Amazon Bedrock AgentCore 런타임 v2가 x86(x86_64) 아키텍처를 지원하여, 기존에 ARM64만 지원하던 제약이 해소되었습니다. x86 네이티브 라이브러리나 벤더 바이너리에 의존하는 에이전트를 크로스 컴파일 없이 그대로 배포할 수 있으며, 동일한 하드웨어 격리 microVM 세션과 일관된 콜드 스타트 시간이 유지됩니다.
- **[Amazon EC2 컴퓨팅 최적화 C9a 인스턴스 프리뷰 발표](https://aws.amazon.com/about-aws/whats-new/2026/11/ec2-c9a-instances-preview/)** — 6세대 AMD EPYC 프로세서를 탑재한 Amazon EC2 C9a 인스턴스가 프리뷰로 출시되었습니다. C8a 대비 컴퓨팅 성능이 최대 20% 향상되고 네트워킹 및 Amazon EBS 대역폭도 증가하였으며, 비디오 인코딩과 CPU 기반 AI 추론 워크로드에서 특히 높은 성능 향상을 제공합니다.

## 2026-11-30 · 전일 업데이트

- **[Amazon S3 Files, VPC 외부 에이전트에서의 마운트 지원](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-files-mount-agents-outside-vpc/)** — Amazon S3 Files 파일 시스템을 VPC 구성 없이 Amazon Bedrock AgentCore Runtime 또는 AWS Lambda MicroVM에서 실행되는 에이전트에서 직접 마운트할 수 있게 되었습니다. 이를 통해 에이전트용 공유 파일 스토리지 설정이 간소화되고 VPC 액세스 구성 없이도 S3 데이터를 파일로 활용할 수 있습니다.
- **[AWS, 엣지에서의 Amazon EC2 게이티드 프리뷰 발표](https://aws.amazon.com/about-aws/whats-new/2026/11/announces-amazon-ec2-at-the-edge-preview/)** — AWS 네트워크 엣지 위치에서 가상 엣지 네트워크와 M8iden-edge 인스턴스를 실행할 수 있는 Amazon EC2 at the edge의 게이티드 프리뷰가 발표되었습니다. 이를 통해 콘텐츠 전송, 실시간 통신, 네트워크 보안, 텔코/5G 가상 기능 등 네트워크 집약적 워크로드에서 라우팅 제어와 패킷 성능을 자체 관리 코로케이션 시설 없이 구현할 수 있습니다.
- **[Amazon VPC SSE Connect, AWS 네트워크의 보안 액세스 간소화](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-vpc-sse-connect-ga/)** — Amazon VPC SSE Connect는 AWS Transit Gateway 및 AWS Cloud WAN 기반 네트워크에서 선호하는 SSE(Security Service Edge) 공급자의 서비스를 통해 네트워크 액세스 제어와 보안을 내장하는 새로운 기능입니다. 기존 네트워크 패브릭을 재설계하지 않고도 몇 번의 클릭만으로 보안 액세스 관리를 통합할 수 있습니다.
- **[AWS Backup, 온프레미스 및 자체 관리 워크로드 보호 지원 확대](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-backup-on-premises-self-managed-workloads/)** — AWS Backup이 Cohesity 데이터 보호 기술을 활용하여 온프레미스 물리 서버, NAS 파일 공유, VMware 가상 머신, Oracle 및 Microsoft SQL Server 데이터베이스까지 보호 범위를 확장했습니다. 기존 AWS 백업 정책, 볼트, 보안 제어를 그대로 사용하여 AWS와 온프레미스 워크로드를 단일 백업 전략으로 통합 관리할 수 있습니다.
- **[Amazon EC2 High Memory U8inh 인스턴스 출시](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ec2-high-memory-u8inh-instances/)** — Amazon EC2 High Memory U8inh 인스턴스가 출시되어 최대 2,064 vCPU와 48TB 메모리를 제공하며, 이는 Amazon EC2 인스턴스 중 최대 메모리 용량입니다. U7inh-32TB 인스턴스 대비 네트워킹 및 EBS 대역폭이 50% 향상되고 EBS IOPS가 43% 증가하여 대규모 SAP HANA 인메모리 데이터베이스 워크로드에 최적화되어 있습니다.

## 2026-11-27 · 전일 업데이트

- **[Elastic Load Balancing for Envoy 정식 출시](https://aws.amazon.com/about-aws/whats-new/2026/11/elastic-load-balancing-for-envoy-generally-available)** — AWS가 오픈소스 Envoy 프록시를 기반으로 하는 새로운 로드 밸런서 유형인 ELB for Envoy를 정식 출시했습니다. AWS Nitro System의 하드웨어 격리가 적용된 전용 Amazon EC2 인스턴스에서 실행되어 Envoy의 제로데이 취약점 장애 반경을 로드 밸런서 내로 제한하며, CVE 모니터링 및 보안 패치를 AWS가 자동으로 관리합니다.

## 2026-11-26 · 전일 업데이트

- **[Amazon EC2 M8g 인스턴스, 이스라엘(텔아비브) 리전 출시](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ec2-m8g-instances-telaviv-region/)** — AWS Graviton4 프로세서 기반의 Amazon EC2 M8g 인스턴스가 이스라엘(텔아비브) 리전에서 사용 가능해졌습니다. 이 인스턴스는 Graviton3 기반 대비 최대 30% 향상된 성능을 제공하며, 애플리케이션 서버·마이크로서비스·게임 서버 등 범용 워크로드에 적합합니다.
- **[AWS IoT Core, HTTP 규칙 액션에 전용 IPv6 주소 범위 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-iot-core-dedicated-ipv6-ranges/)** — AWS IoT Core가 HTTP 규칙 액션을 통해 HTTPS 엔드포인트로 트래픽을 전송할 때 전용 IPv6 주소 범위를 사용하도록 업데이트되었습니다. 이를 통해 HTTPS 엔드포인트가 AWS IoT Core 발신 트래픽만 허용하고 나머지 공용 인터넷 트래픽을 차단하도록 구성할 수 있어 엔드포인트의 노출 범위를 줄일 수 있습니다.

## 2026-11-25 · 전일 업데이트

- **[Amazon API Gateway, API Portal 출시 발표](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-api-gateway-announces-api-portal/)** — Amazon API Gateway가 AWS 조직 전체의 API 및 AI 엔드포인트를 자동으로 검색·관리·문서화하는 신기능 API Portal을 출시했습니다. 별도 설치나 로그 전달 없이 AWS 트래픽 로그와 서비스 구성 레코드를 활용해 Amazon API Gateway, Application Load Balancer, Amazon CloudFront 뒤에 있는 API 인벤토리를 지속적으로 최신 상태로 유지합니다.

## 2026-11-24 · 전일 업데이트

- **[AWS WAF, Amazon Bedrock Guardrails를 활용한 LLM·MCP·A2A 엔드포인트 자동 탐지 및 보호 기능 발표](https://aws.amazon.com/about-aws/whats-new/2026/11/waf-ai-endpoint-discovery-protection/)** — AWS WAF가 Amazon API Gateway, Application Load Balancer, Amazon CloudFront 뒤에 위치한 LLM, MCP, A2A 엔드포인트를 자동으로 탐지하고 Amazon Bedrock Guardrails로 보호하는 기능을 정식 출시했습니다. 에이전트 배포나 로그 전달 없이 트래픽 로그와 서비스 구성 레코드에서 AI 엔드포인트를 자동 식별하여 AWS Organization 전체에 걸쳐 보안을 적용할 수 있습니다.
- **[Amazon CloudFront, AWS European Sovereign Cloud에서 사용 가능](https://aws.amazon.com/about-aws/whats-new/2026/11/cloudfront-european-sovereign-cloud)** — Amazon CloudFront가 AWS European Sovereign Cloud에서 정식 제공되어, EU 데이터 주권 요건을 가진 조직이 콘텐츠 전송, TLS 종료, 로그 및 구성을 EU 경계 내에서 유지하면서 CloudFront의 성능과 보안을 활용할 수 있게 되었습니다. 기존에는 EU 내 트래픽 유지를 위해 자체 전송 및 TLS 종료 인프라를 직접 구축해야 했습니다.
- **[Amazon CloudFront, 오리진 연결에 HTTP/2 지원 발표](https://aws.amazon.com/about-aws/whats-new/2026/01/amazon-cloudfront-http2-origins/)** — Amazon CloudFront가 커스텀 오리진 및 VPC 오리진에 대한 HTTP/2 연결을 지원하여, 더 적은 연결과 TLS 핸드셰이크로 다수의 요청을 처리할 수 있게 되었습니다. 이를 통해 AI 에이전트의 MCP 서버 호출이나 모바일·웹 앱의 백엔드 API 호출 등 트래픽 급증 시 오리진 부하를 크게 줄일 수 있습니다.
- **[AWS Global Accelerator, TLS 리스너가 있는 NLB에 대한 클라이언트 IP 보존 지원](https://aws.amazon.com/about-aws/whats-new/2026/11/global-accelerator-client-ip-nlb-tls/)** — AWS Global Accelerator가 TLS 리스너를 사용하는 Network Load Balancer(NLB) 엔드포인트에 대해 클라이언트 IP 주소 보존을 지원하여, NLB에서 TLS를 종료하면서도 애플리케이션에서 실제 클라이언트 IP를 확인할 수 있게 되었습니다. 이를 통해 실제 클라이언트 IP 기반의 보안 그룹, 지역 차단, 속도 제한, 감사 로깅 등의 보안 제어를 적용할 수 있습니다.
- **[Amazon EC2 G7 인스턴스 metal 사이즈 출시 발표](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-g7-metal-size/)** — AWS가 NVIDIA RTX PRO 4500 Blackwell Server Edition GPU로 가속되는 Amazon EC2 G7 인스턴스의 metal 사이즈를 정식 출시했습니다. G7 metal 인스턴스는 베어 메탈 인프라에 직접 액세스가 필요한 물리적 AI 시뮬레이션, AI 에이전트 샌드박스, 그래픽 워크로드에 활용할 수 있으며, G6 대비 최대 4.6배의 AI 추론 성능을 제공합니다.
- **[Amazon Aurora Serverless MySQL, 최대 384 ACU 지원](https://aws.amazon.com/about-aws/whats-new/2026/11/aurora-serverless-mysql-supports-384-acu/)** — Amazon Aurora Serverless가 Aurora MySQL 호환 에디션에서 최대 384 ACU(Aurora Capacity Units)를 지원하여 기존 최대치인 256 ACU 대비 50% 증가했으며, 단일 데이터베이스가 최대 768 GiB 메모리까지 확장 가능해졌습니다. 이는 활동 급증과 긴 유휴 구간이 반복되는 에이전트형 AI 애플리케이션에 특히 적합합니다.
- **[AWS WAF를 활용한 API 보안 자동화 기능 정식 출시](https://aws.amazon.com/about-aws/whats-new/2026/11/api-security-with-waf/)** — AWS Organization 전체에서 Amazon API Gateway, Application Load Balancer, Amazon CloudFront 뒤에 위치한 모든 API를 자동으로 탐지하고 AWS WAF로 보호하는 기능이 정식 출시되었습니다. 새로운 API Gateway API Portal은 트래픽 로그와 서비스 구성 레코드에서 API를 자동 식별하고, 좀비·섀도우 API를 탐지하며 각 API의 보안 상태를 평가합니다.
- **[Amazon SageMaker HyperPod, Amazon EKS 오케스트레이션 클러스터 생성을 위한 콘솔 경험 개선](https://aws.amazon.com/about-aws/whats-new/2026/11/sagemaker-hyperpod-console-eks/)** — Amazon SageMaker HyperPod가 Amazon EKS 오케스트레이션 클러스터 생성을 위한 AWS Management Console 경험을 개선하여, 네트워킹·인스턴스 그룹·스토리지·권한·복원력·관측성 등의 설정을 단계별 워크플로로 구성할 수 있게 되었습니다. 필수 설정과 선택 설정을 분리하고 스마트 기본값 및 워크로드 프로파일을 제공하여 ML 인프라 관리자의 클러스터 설정 부담을 줄였습니다.

## 2026-11-21 · 전일 업데이트

- **[AWS Network Firewall, 자동화된 인터넷 방화벽 퍼블릭 프리뷰 출시](https://aws.amazon.com/about-aws/whats-new/2026/11/network-firewall-automated-internet/)** — AWS Network Firewall이 인터넷 게이트웨이에 직접 연결되는 자동화된 인터넷 방화벽 기능을 퍼블릭 프리뷰로 공개했습니다. 라우팅 또는 아키텍처 변경 없이 모든 VPC의 인바운드·아웃바운드 트래픽에 보안 규칙을 중앙 집중식으로 적용할 수 있으며, 네이티브 NAT 기능도 함께 제공됩니다.
- **[AWS CloudFormation Service-Managed StackSets, 중첩 스택을 지원하는 사용자 지정 실행 역할 추가](https://aws.amazon.com/about-aws/whats-new/2026/11/stacksets-custom-execution-roles/)** — AWS CloudFormation StackSets가 서비스 관리형 스택 세트에서 사용자 지정 실행 역할을 지원하여, 각 대상 계정에서 StackSets가 사용하는 권한 범위를 세밀하게 제어할 수 있게 되었습니다. 이를 통해 중첩 스택, 매크로, 변환을 활용한 재사용 가능한 템플릿을 조직 전체 계정과 리전에 일괄 배포할 수 있습니다.
- **[Amazon ECS Action Logs, 태스크·컨테이너 인스턴스·용량 공급자까지 범위 확장](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ecs-action-logs-expanded-troubleshooting)** — Amazon ECS의 Action Logs가 서비스 배포 외에도 태스크, 컨테이너 인스턴스, 클러스터, 용량 공급자까지 커버 범위를 확장했습니다. 이를 통해 태스크 실패나 클러스터 스케일링 문제를 AWS 지원팀 없이도 타임스탬프가 포함된 상세 기록으로 직접 진단하고 빠르게 해결할 수 있습니다.
- **[Amazon Route 53, 가용 영역(AZ) 선호 라우팅 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/11/route-53-affinity-routing/)** — Amazon Route 53이 AZ 선호 라우팅을 새롭게 지원하여, VPC 내 클라이언트의 DNS 쿼리를 동일한 AZ에 위치한 리소스로 우선 응답합니다. 이를 통해 AZ 간 트래픽을 줄여 지연 시간을 낮추고 애플리케이션 성능을 향상시킬 수 있습니다.
- **[Amazon VPC IPAM 정책, 자동화된 인터넷 방화벽 및 AWS Lambda Web Functions·MicroVM 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/11/vpc-ipam-policies-firewall-lambda/)** — Amazon VPC IPAM 정책이 AWS Network Firewall 자동화된 인터넷 방화벽과 AWS Lambda Web Functions·MicroVM을 지원하여, BYOIP 또는 Amazon 제공 연속 IPv4 블록 등 특정 IPAM 풀에서 퍼블릭 IPv4 주소를 중앙 집중식으로 할당할 수 있게 되었습니다. 이를 통해 보안 태세를 강화하고 네트워크 운영을 단순화하며 BYOIP 사용 시 퍼블릭 IPv4 비용을 절감할 수 있습니다.
- **[콜롬비아 보고타 AWS 로컬 존 정식 출시 발표](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-local-zone-bogota-colombia/)** — AWS가 콜롬비아 보고타에 새로운 로컬 존을 정식 출시하여, 실시간 게임·라이브 동영상 스트리밍·의료 영상·금융 거래 처리 등 한 자릿수 밀리초 지연 시간이 필요한 워크로드를 지원합니다. AWS 리전과 동일한 API 및 도구를 사용하면서 컴퓨팅, 스토리지, 네트워킹 인프라를 보고타 인근 사용자에게 더 가깝게 제공합니다.
- **[Amazon Route 53 프라이빗 호스팅 영역, 퍼블릭 DNS 폴백 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/11/route-53-public-dns-fallback/)** — Amazon Route 53 프라이빗 호스팅 영역이 퍼블릭 DNS 폴백을 지원하여, 영역 내에 일치하는 레코드가 없는 쿼리에 대해 NXDOMAIN 대신 퍼블릭 DNS 응답을 반환합니다. 이 기능은 Advanced Hosted Zones의 일부로 제공되며, 기존에 퍼블릭 영역의 모든 레코드를 프라이빗 영역에 복사해야 했던 운영 부담을 줄여줍니다.
- **[Amazon VPC Lattice, VPC 리소스에 대한 CloudWatch 지표 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/11/vpc-lattice-cloudwatch-metrics/)** — Amazon VPC Lattice가 VPC 리소스에 대한 Amazon CloudWatch 지표 게시를 지원하여, 리소스 공급자와 소비자 모두 데이터베이스·클러스터·온프레미스 엔드포인트 등으로의 TCP 트래픽을 실시간으로 확인할 수 있게 되었습니다. 기존에는 추가 처리가 필요한 리소스 액세스 로그에 의존해야 했으나, 이제 CloudWatch 지표를 통해 더 간편하게 관측성을 확보할 수 있습니다.
- **[Amazon Route 53, Advanced Hosted Zones 출시](https://aws.amazon.com/about-aws/whats-new/2026/11/route-53-offers-advanced-hosted-zones/)** — Amazon Route 53이 변경 가드레일, 레코드 수준 변경 이력, 프라이빗 호스팅 영역의 퍼블릭 DNS 폴백 등 추가 보호 기능과 관측성을 제공하는 새로운 호스팅 영역 계층인 Advanced Hosted Zones를 출시했습니다. 실수로 인한 레코드 삭제나 위임 제거로 도메인이 중단되는 상황을 방지하여 DNS 운영의 복원력을 높입니다.

## 2026-11-20 · 전일 업데이트

- **[Amazon CloudFront SaaS Manager에 IP 기반 라우팅 및 연결 로그 추가](https://aws.amazon.com/about-aws/whats-new/2026/11/cloudfront-ip-based-routing-connection-logging)** — Amazon CloudFront SaaS Manager가 IP 주소 기반 라우팅을 지원하여 동일한 와일드카드 도메인에서 고객 계층별로 다른 구성을 제공할 수 있게 되었습니다. 또한 연결 로깅을 통해 뷰어 연결에 대한 관측성도 확보할 수 있습니다.
- **[Amazon CloudFront SaaS Manager의 도메인 이전 및 온보딩 간소화](https://aws.amazon.com/about-aws/whats-new/2026/11/cloudfront-domain-moves-distribution-tenants)** — Amazon CloudFront가 다운타임 없이 단일 요청으로 고객 도메인을 플랫폼으로 이전할 수 있는 기능을 추가하여, TLS 인증서 구성 중에도 요청을 처리할 수 있게 되었습니다. 이를 통해 기존 AWS 고객을 멀티 테넌트 배포로 트래픽 영향 없이 전환할 수 있습니다.
- **[Amazon Route 53, 프라이빗 엔드포인트 헬스 체크 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/11/route-53-private-endpoint-health-checks/)** — Amazon Route 53가 프라이빗 엔드포인트 헬스 체크를 지원하여, 퍼블릭 인터넷에 노출되지 않는 내부 API·데이터베이스·로드 밸런서 등에 대해 네이티브 헬스 모니터링과 자동 DNS 장애 조치를 사용할 수 있게 되었습니다. 프라이빗 호스팅 영역의 DNS 레코드와 연결하여 정상 엔드포인트로만 트래픽을 라우팅할 수 있습니다.
- **[AWS WAF, 실시간 조사를 위한 보안 분석 대시보드 출시](https://aws.amazon.com/about-aws/whats-new/2026/02/aws-waf-security-analytics-dashboard/)** — AWS WAF가 계정 내 모든 웹 ACL의 트래픽을 단일 뷰로 통합하는 보안 분석 대시보드를 출시했습니다. 별도의 로깅 파이프라인 없이 콘솔에서 직접 요청 로그를 검색할 수 있으며, 21일치 전체 요청 데이터를 추가 비용 없이 제공합니다.
- **[익스프레스 구성으로 생성된 Aurora PostgreSQL, Amazon VPC 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/11/aurora-postgresql-express-vpc/)** — 익스프레스 구성으로 생성된 Aurora PostgreSQL 데이터베이스를 단일 API 호출 또는 Amazon RDS 콘솔 수정 작업으로 Amazon VPC 내로 이전할 수 있게 되었습니다. 데이터 마이그레이션 없이 AI 기반 프로토타입을 프로덕션으로 전환하면서 보안 및 규정 준수 요건을 충족할 수 있습니다.
- **[Amazon Aurora, 다른 VPC로 클러스터 이전 지원](https://aws.amazon.com/about-aws/whats-new/2026/11/aurora-move-clusters-to-different-vpc/)** — Aurora PostgreSQL 및 Aurora MySQL 클러스터를 데이터 마이그레이션 없이 단일 API 호출로 다른 Amazon VPC로 이전할 수 있게 되었습니다. IP 주소 공간 확보, 비중첩 CIDR 범위 적용, 네트워크 아키텍처 통합 등 다양한 네트워킹 요구 사항을 충족하는 데 활용할 수 있습니다.
- **[AWS Continuum for Penetration Testing, 일시 중지 및 재개 기능 지원](https://aws.amazon.com/about-aws/whats-new/2026/11/continuum-pentest-pause-resume/)** — AWS Continuum for Penetration Testing이 실행 중인 침투 테스트 작업을 일시 중지하고 마지막 체크포인트에서 재개할 수 있는 기능을 추가했습니다. 클라이언트 구성 오류로 작업이 실패하더라도 기존 결과와 완료된 작업을 유지한 채 이어서 진행할 수 있습니다.
- **[AWS Site-to-Site VPN, 포스트 퀀텀 키 교환 지원](https://aws.amazon.com/about-aws/whats-new/2026/11/site-to-site-vpn-post-quantum/)** — AWS Site-to-Site VPN이 NIST 가이드라인 기반의 포스트 퀀텀 암호화 마이그레이션을 지원하기 위해 포스트 퀀텀 키 교환 방식을 추가했습니다. CreateVpnConnection 및 ModifyVpnTunnelOptions API를 통해 VPN 터널 옵션에 포스트 퀀텀 키 교환 방식을 구성할 수 있으며 추가 비용은 없습니다.
- **[Amazon VPC Flow Logs, Amazon EKS 메타데이터 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-vpc-flow-logs-amazon-eks-metadata/)** — Amazon VPC Flow Logs가 플로우 로그 레코드에 Amazon EKS 메타데이터를 추가하여, 트래픽을 송수신한 파드와 해당 클러스터·네임스페이스·레이블을 식별할 수 있게 되었습니다. 노드에 별도 모니터링 소프트웨어를 설치하지 않고도 EKS 클러스터의 보안 이벤트 조사와 네트워크 문제 해결이 빨라집니다.
- **[AWS Network Firewall, 명시적 프록시 기능 및 NAT Gateway 연결 지원 출시](https://aws.amazon.com/about-aws/whats-new/2026/11/network-firewall-proxy-nat-gateway/)** — AWS Network Firewall이 NAT Gateway와의 연결을 지원하고, 명시적 프록시와 투명 방화벽 모두로 동작하면서 네이티브 네트워크 주소 변환을 제공할 수 있게 되었습니다. 이를 통해 애플리케이션 트래픽 필터링, 데이터 유출 방지, 악성 코드 주입 차단을 통합적으로 구성할 수 있습니다.
- **[Amazon Inspector Code Security, GitHub Enterprise Server 및 프라이빗 연결 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/11/inspector-code-ghes-private-network/)** — Amazon Inspector Code Security가 GitHub Enterprise Server(GHES) 통합과 GHES·GitLab Self-Managed를 위한 프라이빗 네트워크 연결을 지원합니다. Amazon VPC 구성 또는 AWS CodeConnections를 통해 방화벽을 전체 AWS IP 범위에 개방하지 않고도 프라이빗 네트워크 내 리포지토리를 스캔할 수 있습니다.
- **[Amazon Bedrock AgentCore Identity, 프라이빗 인증 기관 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/11/bedrock-agentcore-identity-private-ca/)** — Amazon Bedrock AgentCore Identity가 커스텀 OAuth 2.0 자격 증명 공급자에 대해 프라이빗 인증 기관(CA)을 지원합니다. VPC 내에 호스팅된 ID 공급자(IdP)와의 연결에서 AWS Private CA, 엔터프라이즈 CA, 자체 서명 루트 CA가 발급한 인증서를 신뢰하도록 구성할 수 있습니다.
- **[AWS Network Load Balancer, 상호 TLS 인증 지원](https://aws.amazon.com/about-aws/whats-new/2026/11/network-load-balancer-mtls/)** — AWS Network Load Balancer(NLB)가 X.509 인증서를 제시하는 클라이언트에 대한 상호 TLS(mTLS) 인증을 지원합니다. NLB의 TLS 리스너에서 클라이언트 인증서를 검증하므로, 백엔드 애플리케이션에 인증서 로직을 추가하지 않고도 신뢰할 수 있는 클라이언트만 대상에 접근하도록 제한할 수 있습니다.
- **[AWS CloudFormation StackSets, 대규모 배포 추적을 위한 진행 상황 관측성 추가](https://aws.amazon.com/about-aws/whats-new/2026/11/cloudformation-stacksets-progress/)** — AWS CloudFormation StackSets가 수십~수천 개 계정과 AWS 리전에 걸친 배포의 단계별 진행 상황을 표시하는 기능을 추가했습니다. 배포 완료를 기다리지 않고 각 단계의 진행 상태를 실시간으로 확인하고 필요 시 즉시 조치할 수 있어 네트워킹·보안 설정의 대규모 롤아웃 관리가 용이해집니다.
- **[Amazon CloudWatch, Amazon VPC 네트워크 성능 모니터링 간소화](https://aws.amazon.com/about-aws/whats-new/2026/11/cloudwatch-network-path-monitoring/)** — Amazon CloudWatch Network Monitoring이 퍼포먼스 모니터를 통해 소프트웨어 설치 없이 VPC 워크로드가 사용하는 AWS 네트워크 경로의 상태를 거의 실시간으로 모니터링할 수 있게 되었습니다. 경로별 지연 시간, 네트워크 영향 점수, 트래픽 볼륨 등의 지표를 제공하며, 모니터링할 VPC를 선택하면 몇 분 내에 지표를 확인할 수 있습니다.

## 2026-11-19 · 전일 업데이트

- **[Amazon CloudFront 표준 로깅, CMCD 및 추가 로그 필드 지원](https://aws.amazon.com/about-aws/whats-new/2026/11/cloudfront-standard-logging-cmcd-fields)** — Amazon CloudFront 표준 로깅이 기존에 실시간 로그에서만 제공되던 필드(CloudFront 서버 IP, 배포 식별자, 미디어 품질 신뢰도 점수, CMCD 등)를 추가 지원합니다. 별도의 실시간 로그 스트림 없이 Amazon S3, Amazon CloudWatch Logs, Amazon Data Firehose로 전송할 수 있어 로그 수집 구성이 간소화됩니다.
- **[Amazon CloudFront, WebSocket 및 gRPC에 대한 오리진 상호 TLS 지원 발표](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-cloudfront-origin-mtls-websockets-grpc/)** — Amazon CloudFront가 오리진 상호 TLS(mTLS) 인증을 WebSocket 및 gRPC 트래픽까지 확장 지원합니다. 이를 통해 채팅 플랫폼, 협업 편집 도구, 실시간 대시보드 등 지속적·양방향 연결이 필요한 애플리케이션을 미인증 요청으로부터 보호할 수 있습니다.
- **[Amazon CloudFront Functions, 네트워크 호출 기능 지원](https://aws.amazon.com/about-aws/whats-new/2026/11/cloudfront-functions-network-calls/)** — Amazon CloudFront Functions가 새로운 cf.fetch() 메서드를 통해 엣지에서 외부 API를 직접 호출하고 그 응답을 기반으로 요청을 처리할 수 있게 되었습니다. 기존에는 외부 데이터가 필요한 로직을 Lambda@Edge나 오리진으로 이전해야 했으나, 이제 엣지에서 개인화·인증·라우팅을 실시간으로 수행할 수 있습니다.
- **[Amazon SageMaker HyperPod, EKS 오케스트레이션 클러스터에서 더 높은 파드 밀도 지원](https://aws.amazon.com/about-aws/whats-new/2026/11/sagemaker-hyperpod-higher-pod-density/)** — Amazon SageMaker HyperPod가 EKS 오케스트레이션 클러스터에서 노드당 더 많은 파드를 실행할 수 있도록 지원하며, Amazon VPC CNI가 파드 증가에 따라 네트워크 용량을 자동으로 확장합니다. Karpenter 기반 오토스케일링도 높은 파드 용량을 지원하여 더 적은 인스턴스로 동일한 워크로드를 처리할 수 있습니다.
- **[Cost Optimization Hub, 유휴 Amazon EC2 인스턴스 중지 기능 지원](https://aws.amazon.com/about-aws/whats-new/2026/11/cost-hub-stop-idle-ec2/)** — AWS Cost Optimization Hub에서 유휴 Amazon EC2 인스턴스를 콘솔을 벗어나지 않고 직접 중지할 수 있게 되었습니다. 기존에는 EC2 콘솔로 이동해 해당 인스턴스를 직접 찾아야 했으나, 이제 절감 기회 페이지에서 바로 중지 작업을 수행할 수 있습니다.
- **[Amazon SageMaker HyperPod Inference, 분산 및 멀티 노드 추론을 위한 NVIDIA Dynamo 지원](https://aws.amazon.com/about-aws/whats-new/2026/11/sagemaker-hyperpod-nvidia-dynamo/)** — Amazon SageMaker HyperPod Inference가 NVIDIA Dynamo를 지원하여 단일 인스턴스의 GPU 메모리를 초과하는 대형 모델의 멀티 노드 추론과 프리필·디코드 단계 분리를 가능하게 합니다. Inference Operator 애드온을 통해 HyperPod가 Dynamo를 직접 관리하므로 분산 서빙 인프라를 직접 구축·운영할 필요가 없습니다.
- **[AWS Transform, AWS Outposts로의 마이그레이션 지원](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-transform-outposts-migration/)** — AWS Transform이 AWS Outposts를 마이그레이션 대상으로 지원하여 온프레미스 환경, 다른 Outpost, 또는 다른 가용 영역·리전에서 Outposts로 워크로드를 이전할 수 있게 되었습니다. 저지연 요구사항으로 Outposts를 운영하는 고객도 AI 에이전트 기반의 자동화된 마이그레이션 워크플로를 활용할 수 있습니다.
- **[AWS Transform, Well-Architected Agent 검토 기능 제공](https://aws.amazon.com/about-aws/whats-new/2026/11/transform-well-architected-agent/)** — AWS Transform 마이그레이션 서비스가 인프라를 AWS로 이전하는 과정에서 대상 네트워크에 대한 Well-Architected 검토를 자동으로 제공합니다. 보안, 안정성, 비용 최적화 원칙에 기반한 권고 사항이 배포 전 네트워크 설계에 직접 적용되어 배포 후 수정 비용을 줄일 수 있습니다.
- **[AWS Transit Gateway, Gateway Load Balancer와의 네이티브 통합 지원](https://aws.amazon.com/about-aws/whats-new/2026/11/transit-gateway-gwlb-integration/)** — AWS Transit Gateway가 Gateway Load Balancer 유형의 네트워크 기능 어태치먼트를 지원하여 방화벽 등 보안 어플라이언스를 복잡한 VPC 구성 없이 트랜짓 게이트웨이에 연결할 수 있게 되었습니다. Transit Gateway가 선택한 가용 영역에 Gateway Load Balancer 엔드포인트를 자동으로 생성·관리하므로 전용 엔드포인트 서브넷과 라우팅 테이블을 별도로 구성할 필요가 없습니다.
- **[AWS WAF, Bot Control 타겟 보호 온보딩 간소화 발표](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-waf-bot-control-onboarding/)** — AWS WAF가 Bot Control의 타겟 검사 수준에 대한 간소화된 콘솔 경험을 제공하며, 단일 설정으로 Amazon CloudFront 배포에 AWS 권장 구성의 타겟 봇 보호를 적용할 수 있습니다. 봇 신뢰도 수준(높음·중간·낮음) 및 최신 탐지를 자동 유지하는 LATEST 버전이 추가되어 정교한 AI 기반 봇에 대한 보호를 강화합니다.

## 2026-11-18 · 전일 업데이트

- **[Amazon EC2 C8gn 인스턴스, AWS 이스라엘(텔아비브) 리전에서 출시](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ec2-c8gn/)** — AWS Graviton4 프로세서 기반의 Amazon EC2 C8gn 인스턴스가 AWS 이스라엘(텔아비브) 리전에서 제공됩니다. 최대 600 Gbps 네트워크 대역폭을 지원하며, 이전 세대 C7gn 대비 컴퓨팅 성능이 최대 30% 향상되었습니다.
- **[Amazon EC2 C8ine 인스턴스, AWS 유럽(아일랜드) 리전에서 출시](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ec2-c8ine)** — AWS 전용 6세대 Intel Xeon Scalable 프로세서 기반의 Amazon EC2 C8ine 인스턴스가 AWS 유럽(아일랜드) 리전에서 제공됩니다. 이전 세대 C6in 대비 최대 43% 높은 성능과 vCPU당 최대 2.5배 향상된 패킷 처리 성능을 제공합니다.
- **[Amazon EVS, r7i.metal 인스턴스·외부 스토리지·Agent Skill 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-evs-r7i-agent-skill-support/)** — Amazon Elastic VMware Service(Amazon EVS)가 VCF 9.x 배포를 위한 r7i.metal-24xl 및 r7i.metal-48xl EC2 베어 메탈 인스턴스를 지원하며, Amazon FSx for NetApp ONTAP 등 외부 스토리지 솔루션과의 연동도 가능해졌습니다. 로컬 NVMe 디스크 없이 외부 스토리지를 주 스토리지로 활용할 수 있어 메모리 집약적 VMware 워크로드의 유연성이 높아집니다.
- **[Amazon VPC, AWS Transit Gateway, AWS Cloud WAN, 리전 간 트래픽에 99.999% 가용성 SLA 제공](https://aws.amazon.com/about-aws/whats-new/2026/11/vpc-tgw-cloudwan-99999-sla/)** — AWS가 Multipath Resilience 기능을 통해 Amazon VPC 리전 간 피어링, AWS Transit Gateway, AWS Cloud WAN의 리전 간 트래픽에 대해 99.999% 가용성 SLA를 제공합니다. 물리적으로 다양한 경로를 활용해 경로 장애 시 자동으로 트래픽을 전환함으로써 결제 처리, 금융 거래 등 미션 크리티컬 애플리케이션의 복원력을 강화합니다.
- **[Amazon S3, 추가 엔드포인트에 포스트 양자 TLS 키 교환 지원 확대](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-post-quantum-tls-key-exchange-support/)** — Amazon S3가 S3 Vectors 및 AWS PrivateLink for Amazon S3 인터페이스 엔드포인트에 포스트 양자 TLS(PQ-TLS) 키 교환 지원을 추가했습니다. NIST 표준 알고리즘인 ML-KEM을 통해 양자 컴퓨팅 위협에 대비한 암호화 보호 범위가 더욱 확대됩니다.
- **[Amazon S3, AWS CloudTrail에서 포스트 양자 TLS 관측성 제공](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-post-quantum-tls-aws-cloudtrail/)** — Amazon S3가 AWS CloudTrail에 TLS 키 교환 알고리즘 정보를 기록하여, 어떤 요청과 클라이언트가 포스트 양자 TLS(PQ-TLS)를 사용하는지 확인할 수 있게 되었습니다. 이를 통해 클래식 키 교환을 사용하는 애플리케이션과 IAM 주체를 식별하고 업그레이드 계획을 수립하는 데 도움이 됩니다.
- **[Amazon Route 53 Resolver DNS Firewall, Infoblox Threat Defense 지원 추가(프리뷰)](https://aws.amazon.com/about-aws/whats-new/2026/11/route53-dns-firewall-infoblox-preview/)** — Amazon Route 53 Resolver DNS Firewall이 Infoblox Threat Defense와 통합되어(프리뷰), AWS Marketplace에서 구독한 Infoblox 위협 인텔리전스를 DNS Firewall 규칙에 직접 적용할 수 있게 되었습니다. 이를 통해 Amazon VPC 내 애플리케이션을 DNS 계층에서 악성 및 고위험 도메인으로부터 선제적으로 보호할 수 있습니다.
- **[Amazon Route 53 Resolver DNS Firewall, 허용 목록 자동 생성 기능 지원](https://aws.amazon.com/about-aws/whats-new/2026/11/route-53-dns-firewall-auto-allowlists/)** — Amazon Route 53 Resolver DNS Firewall이 VPC의 실제 DNS 쿼리 트래픽을 분석하여 도메인 허용 목록을 자동으로 생성하는 기능을 지원합니다. 이를 통해 보안 팀이 수동으로 DNS 쿼리 로그를 분석하지 않고도 최소 권한 DNS 액세스 정책을 신속하게 적용하고 DNS 기반 데이터 유출 위험을 줄일 수 있습니다.
- **[AWS Transit Gateway, 세분화 정책을 위한 리소스 컨텍스트 공유 기능 지원](https://aws.amazon.com/about-aws/whats-new/2026/11/transit-gateway-firewall-context-sharing/)** — AWS Transit Gateway가 연결된 방화벽 등 보안 서비스와 리소스 컨텍스트를 공유하는 기능을 지원하여, IP 주소 대신 Amazon VPC, VPC 서브넷, VPC 보안 그룹, Transit Gateway 어태치먼트를 기반으로 세분화 정책을 적용할 수 있게 되었습니다. 이를 통해 새로운 워크로드가 추가되어도 규칙을 수동으로 업데이트하지 않고 일관된 보안 정책을 유지할 수 있습니다.
- **[Amazon Route 53 Global Resolver, 하이브리드 네트워크를 위한 AWS Cloud WAN 지원](https://aws.amazon.com/about-aws/whats-new/2026/11/route-53-global-resolver-cloud-wan/)** — Amazon Route 53 Global Resolver가 AWS Cloud WAN 구성을 통해 관리되는 프라이빗 연결에서 애니캐스트 DNS 확인을 지원하여, AWS Direct Connect 또는 AWS VPN을 통해 퍼블릭 및 프라이빗 도메인의 DNS 쿼리를 처리할 수 있게 되었습니다. 리전 간 자동 장애 조치 기능을 통해 하이브리드 네트워크 환경에서 고가용성 DNS 확인이 가능합니다.
- **[AWS Network Firewall, AWS Transit Gateway 연결 환경에서 컨텍스트 인식 규칙 지원](https://aws.amazon.com/about-aws/whats-new/2026/11/network-firewall-context-aware-rules/)** — AWS Transit Gateway에 연결된 AWS Network Firewall이 컨텍스트 인식 규칙을 지원하여, IP 주소 대신 VPC 리소스 컨텍스트를 기반으로 방화벽 정책을 작성할 수 있게 되었습니다. 새로운 워크로드가 추가될 때 기존 규칙이 자동으로 적용되어 일관된 보안 제어를 유지하기가 더 쉬워집니다.
- **[AWS Security Hub Network Scanning, Amazon RDS 데이터베이스 인스턴스 스캔 지원](https://aws.amazon.com/about-aws/whats-new/2026/11/security-hub-network-scanning-rds/)** — AWS Security Hub Network Scanning이 Amazon RDS DB 인스턴스를 스캔하여 인터넷에서 접근 가능한 인스턴스를 자동으로 식별합니다. 퍼블릭 액세스가 구성된 RDS 인스턴스의 도달 가능한 포트를 탐지하고 관련 결과를 생성하여 데이터베이스 노출 위험에 대한 관측성을 높입니다.

## 2026-11-17 · 전일 업데이트

- **[Amazon EBS 스냅샷에 추가 KMS 키 연결 지원](https://aws.amazon.com/about-aws/whats-new/2026/11/ebs-snapshots-associate-kms-keys/)** — Amazon EBS 스냅샷에 추가 AWS KMS 키를 연결할 수 있게 되어, 재암호화 없이 계정 간 암호화된 스냅샷 공유 및 복사가 가능해졌습니다. 이를 통해 재해 복구 및 백업 워크플로를 간소화할 수 있습니다.
- **[IAM Identity Center, VPC 엔드포인트 및 네트워크 액세스 제어 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/11/iam-identity-center-vpc-endpoints/)** — AWS IAM Identity Center가 AWS PrivateLink 기반의 인터페이스 VPC 엔드포인트와 네트워크 액세스 제어를 지원하여, IAM Identity Center 트래픽을 AWS 프라이빗 네트워크로 라우팅하고 액세스 가능한 네트워크를 제한할 수 있게 되었습니다. 기존에는 모든 로그인 및 API 트래픽이 퍼블릭 엔드포인트를 통해야 했으나, 이번 출시로 보안 및 네트워크 격리 요구사항을 충족하기가 용이해졌습니다.
- **[Amazon VPC를 위한 네트워킹 유연 비용 할당(FCA) 출시](https://aws.amazon.com/about-aws/whats-new/2026/11/networking-flexible-cost-allocation/)** — Amazon VPC에 네트워킹 유연 비용 할당(FCA) 기능이 추가되어, NAT 게이트웨이 데이터 처리 및 데이터 전송 등 공유 네트워킹 비용을 실제로 발생시킨 리소스별로 분리해 표시할 수 있게 되었습니다. 기존에는 AWS Cost and Usage Report에서 네트워킹 사용량이 단일 항목으로 표시되어 팀별 비용 배분에 수작업이 필요했으나, 이제 리소스 단위의 정확한 비용 파악이 가능해졌습니다.

## 2026-11-14 · 전일 업데이트

- **[Amazon Route 53, 레코드 세트 보호 기능 지원 시작](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-route-53-record-set-protection/)** — Amazon Route 53에서 호스팅 영역 내 중요한 DNS 레코드를 실수로 변경하지 못하도록 막는 레코드 세트 보호 기능이 추가되었습니다. 이제 권한 있는 사용자가 보호를 해제하기 전까지 보호된 레코드에 대한 모든 변경이 차단되어, 기존에 IAM 정책에 레코드 수준 조건을 일일이 작성해야 했던 번거로움이 해소됩니다.

## 2026-11-13 · 전일 업데이트

- **[Amazon Aurora 및 RDS, Graviton5 기반 R9g 데이터베이스 인스턴스 지원](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-aurora-rds-postgresql-mysql-mariadb-r9g-instances/)** — AWS Graviton5 기반 R9g 데이터베이스 인스턴스가 Amazon Aurora(PostgreSQL·MySQL 호환) 및 Amazon RDS for PostgreSQL·MySQL·MariaDB에서 정식 출시되었습니다. Graviton4 대비 최대 30% 성능 향상과 최대 22% 가격 대비 성능 개선을 제공하며, large부터 48xlarge까지 9가지 크기로 제공됩니다.
- **[Amazon Route 53 Domains, 만료 및 삭제된 도메인 셀프서비스 복원 지원](https://aws.amazon.com/about-aws/whats-new/2026/11/route-53-domains-self-service-restore/)** — Amazon Route 53 Domains에서 이제 만료되거나 최근 삭제된 도메인을 AWS Support 요청 없이 콘솔·CLI·SDK를 통해 직접 복원할 수 있습니다. 갱신 누락, 결제 수단 만료, 실수로 인한 삭제 등으로 잃어버린 도메인과 이에 의존하는 웹사이트·이메일·애플리케이션을 신속하게 복구할 수 있습니다.
- **[AWS Cloud WAN, Direct Connect 어태치먼트에서 BGP 커뮤니티 기반 라우팅 정책 지원](https://aws.amazon.com/about-aws/whats-new/2026/11/cloud-wan-bgp-community-directconnect/)** — AWS Cloud WAN이 이제 Direct Connect 어태치먼트에서 BGP 커뮤니티를 지원하여, 온프레미스에서 라우팅 의도를 태깅하고 Cloud WAN 내부에서 필터링 및 경로 선호 규칙을 적용한 뒤 커뮤니티를 온프레미스 라우터로 다시 전파할 수 있습니다. 이를 통해 기업은 온프레미스 환경에서 라우팅 정책을 동적으로 신호하여 하이브리드 네트워크 오케스트레이션을 간소화할 수 있습니다.

## 2026-11-12 · 전일 업데이트

- **[AWS Network Security Manager, AWS European Sovereign Cloud 및 추가 신규 리전에서 출시](https://aws.amazon.com/about-aws/whats-new/2026/11/network-security-mgr-eu-sovereign-cloud/)** — AWS Network Security Manager가 AWS European Sovereign Cloud 리전을 포함한 31개 신규 리전에서 정식 출시되었습니다. 이 서비스는 AWS WAF 및 AWS Shield와 연동하여 대규모 네트워크 보안 정책 배포 및 적용을 단순화합니다.
- **[AWS Cloud WAN, Flow Logs 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-cloud-wan-flow-logs/)** — AWS Cloud WAN이 Flow Logs를 지원하여 글로벌 네트워크 전반의 IP 트래픽을 단일 계정에서 중앙 집중식으로 확인할 수 있게 되었습니다. 기존에는 여러 VPC·계정·리전의 VPC Flow Logs를 개별적으로 수집해야 했으나, 이제 VPC 간·리전 간 트래픽을 하나의 통합된 뷰로 파악할 수 있습니다.
- **[Amazon EKS Auto Mode, Pod에 대한 보안 그룹 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-eks-auto-mode-security-groups-for-pods/)** — Amazon EKS Auto Mode가 Pod 수준의 보안 그룹을 지원하여, 동일 노드의 서로 다른 워크로드에 개별 Amazon EC2 보안 그룹 규칙을 적용할 수 있게 되었습니다. 이를 통해 별도의 노드 풀 없이도 Pod 단위의 네트워크 수준 세분화가 가능하며, Amazon RDS 및 Amazon ElastiCache 등 보안 그룹 기반 액세스 제어를 사용하는 리소스에 Pod가 직접 연결할 수 있습니다.

## 2026-11-11 · 전일 업데이트

- **[Amazon EC2 G7 인스턴스, 추가 리전에서 제공 시작](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-g7-additional-regions/)** — Amazon EC2 G7 인스턴스가 유럽(런던), 아시아 태평양(뭄바이, 시드니), 남미(상파울루) 리전으로 확대 제공됩니다. G7 인스턴스는 NVIDIA RTX PRO 4500 Blackwell GPU를 탑재해 G6 대비 AI 추론 성능 최대 4.6배, 그래픽 성능 최대 2.1배를 제공합니다.
- **[AWS Network Firewall, 차세대 방화벽 정책 출시](https://aws.amazon.com/about-aws/whats-new/2026/11/network-firewall-launches-ngfw-policy/)** — AWS Network Firewall이 차세대 방화벽(NGFW) 정책을 새롭게 출시하여 더 단순한 정책 구조와 향상된 규칙 용량을 제공합니다. 기존 방식과 달리 방화벽 보호와 IPS 보호를 결합하지 않고 계층화함으로써 보안 태세를 강화하고 정책 관리를 간소화합니다.

## 2026-11-10 · 전일 업데이트

- **[Amazon Bedrock AgentCore, Web Search API 출시](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-bedrock-agentcore-web-search-api/)** — Amazon Bedrock AgentCore에서 단일 API 호출로 웹 검색을 수행할 수 있는 InvokeWebSearch API가 정식 출시되었습니다. 별도 리소스 생성 없이 순위가 매겨진 검색 결과(텍스트 발췌, URL, 게시 시간 등)를 반환하며, 도메인 필터링도 지원합니다.
- **[Amazon Route 53 Profiles, VPC당 다중 프로파일 연결 지원](https://aws.amazon.com/about-aws/whats-new/2026/11/route-53-profiles-multiple-per-vpc/)** — Amazon Route 53 Profiles가 이제 하나의 VPC에 여러 프로파일을 연결할 수 있도록 업데이트되었습니다. 이를 통해 보안 팀의 DNS Firewall 규칙 그룹과 네트워크 관리 팀의 프라이빗 호스팅 영역·Resolver 규칙을 별도 프로파일로 독립 관리하면서 동일 VPC에 적용할 수 있습니다.
- **[Amazon EKS, ECS, EC2를 위한 하드웨어 격리 기반 AWS Nitro Sandboxes 출시](https://aws.amazon.com/about-aws/whats-new/2026/11/nitro-sandboxes-eks-ecs-ec2/)** — AWS Nitro Sandboxes가 Nitro Hypervisor로 관리되는 경량 VM 형태로 출시되어, Amazon EKS 파드·Amazon ECS 태스크·독립 VM에 하드웨어 수준의 격리 경계를 제공합니다. 단일 인스턴스 내에서 신뢰할 수 없는 멀티테넌트 또는 규제 대상 워크로드를 네이티브에 가까운 EC2 성능으로 안전하게 실행할 수 있습니다.

## 2026-11-07 · 전일 업데이트

- **[Amazon MSK Replicator, AWS GovCloud (US-East, US-West) 리전에서 출시](https://aws.amazon.com/about-aws/whats-new/2026/10/amazon-msk-replicator-additional-aws-regions)** — Amazon MSK Replicator가 AWS GovCloud (US-East, US-West) 리전에서 사용 가능해졌습니다. 이를 통해 Amazon MSK 클러스터 간 또는 온프레미스·자체 관리형·타 클라우드의 외부 Apache Kafka 클러스터에서 Amazon MSK Provisioned 클러스터로 스트리밍 데이터를 자동으로 복제할 수 있으며, 별도의 복제 인프라 없이 복원력 높은 스트리밍 애플리케이션을 구축할 수 있습니다.

## 2026-11-06 · 전일 업데이트

- **[AWS Interconnect - last mile, 미국 Northern Virginia에 새 메트로 추가](https://aws.amazon.com/about-aws/whats-new/2026/11/interconnect-last-mile-northern-virginia/)** — AWS Interconnect - last mile이 미국 Northern Virginia에 새 메트로를 추가하여 New York에 이어 두 번째 제공 지역이 되었습니다. 이 서비스는 데이터 센터, 지사, 코로케이션 시설을 AWS에 관리형 프라이빗 연결로 이어주며, 기본적으로 물리적으로 분리된 두 위치와 4개의 이중화 링크를 통해 Direct Connect 포인트까지 99.99% 가용성 SLA를 제공합니다.
- **[AWS Network Load Balancer, AWS Phoenix 로컬 존에서 사용 가능](https://aws.amazon.com/about-aws/whats-new/2026/10/aws-nlb-available-phx-local-zone/)** — AWS Network Load Balancer가 Phoenix 로컬 존(us-west-2-phx-2a)에서 직접 생성 가능해졌습니다. 기존에는 로드 밸런서를 상위 리전의 가용 영역에 배치해야 했으나, 이번 출시로 트래픽이 로컬 존 내에서 처리되어 지연 시간이 줄어들고 네트워크 경로가 단순해집니다.
- **[AWS Security Hub 네트워크 스캐닝, AWS GovCloud (US)에서 지원 시작](https://aws.amazon.com/about-aws/whats-new/2026/11/security-hub-network-scanning-govcloud/)** — AWS Security Hub의 네트워크 스캐닝 기능이 AWS GovCloud (US)에서 사용 가능해졌습니다. 이 기능은 보안 그룹 규칙이나 라우팅 테이블 기반의 이론적 도달 가능성이 아닌, 인터넷에서 실제로 접근 가능한 공개 IP, 가상 머신, 로드 밸런서 및 열린 포트를 직접 탐지하여 보안 위협을 보다 정확하게 파악할 수 있습니다.
- **[AWS WAF AI 트래픽 수익화, Stripe를 통한 법정화폐 지급 지원](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-waf-stripe-fiat-payouts/)** — AWS WAF의 AI 트래픽 수익화 기능이 Stripe와 통합되어, 퍼블리셔와 API 공급자가 AI 봇·에이전트로부터 받은 스테이블코인 결제를 Stripe 잔액으로 현지 통화 정산할 수 있게 되었습니다. 이를 통해 암호화폐 지갑 없이도 에이전트 액세스를 수익화할 수 있으며, 기존 가격 정책과 에이전트 정책은 그대로 유지됩니다.

## 2026-11-05 · 전일 업데이트

- **[AWS Interconnect - Last Mile, Equinix와 함께 프리뷰 출시](https://aws.amazon.com/about-aws/whats-new/2026/11/interconnect-last-mile-preview-equinix/)** — AWS Interconnect - Last Mile이 Equinix와의 파트너십으로 프리뷰 공개되었으며, Equinix의 전 세계 282개 데이터센터 인프라를 몇 번의 클릭만으로 AWS에 연결할 수 있습니다. 크로스 커넥트 주문이나 라우터 설정 없이 관리형 프라이빗 연결을 제공하며, AWS Management Console에서 리전·대역폭·Direct Connect Gateway·Equinix Fabric One 프로젝트 ID를 선택하면 설정이 완료됩니다.
- **[Amazon EC2 및 VPC 콘솔, 모든 리소스 유형에 대한 연관 리소스 표시 지원](https://aws.amazon.com/about-aws/whats-new/2026/11/ec2-vpc-related-resources-all-types/)** — Amazon EC2, Amazon VPC, AWS Global View 콘솔이 이제 EC2 인스턴스, Amazon EBS 볼륨, 시작 템플릿, Auto Scaling 그룹, 서브넷, 라우팅 테이블 등 모든 리소스 유형에 대해 연관 리소스를 표시합니다. 기존에는 보안 그룹에만 제공되던 기능이 전체 리소스 유형으로 확대되어 리소스 간 관계를 더 쉽게 파악할 수 있으며, 관련 리소스 탭이 콘솔 툴바로 이동해 액세스가 편리해졌습니다.

## 2026-11-03 · 전일 업데이트

- **[Amazon CloudFront, AWS Service Quotas를 통한 셀프서비스 한도 증가 지원](https://aws.amazon.com/about-aws/whats-new/2026/11/cloudfront-self-service-quotas/)** — Amazon CloudFront가 AWS Service Quotas와 통합되어 배포, 캐시 정책, 오리진, 대체 도메인 이름 등 28개 할당량을 콘솔 또는 API에서 직접 조회·모니터링·증가 요청할 수 있게 되었습니다. AWS Business Support 이상 고객은 공개된 임계값 내 한도 증가 요청이 자동 승인되어 지원 케이스 없이 즉시 처리됩니다.

## 2026-10-31 · 전일 업데이트

- **[Amazon CloudFront, 뷰어 ISP 및 포스트 퀀텀 TLS 상세 정보 제공](https://aws.amazon.com/about-aws/whats-new/2026/10/cloudfront-viewer-isp-post-quantum-visbility/)** — Amazon CloudFront가 두 가지 새로운 선택적 헤더를 오리진으로 전달할 수 있게 되었습니다. CloudFront-Viewer-ISP 헤더로 요청이 발생한 네트워크(ISP)를 파악하고, CloudFront-Viewer-TLS-Details 헤더로 포스트 퀀텀 암호화(PQC) 사용 여부를 포함한 TLS 연결 암호화 방식을 확인할 수 있습니다.
- **[AWS WAF, Amazon CloudFront 배포에 대한 자동 SDK 통합 발표](https://aws.amazon.com/about-aws/whats-new/2026/10/aws-waf-automatic-sdk-integration-amazon-cloudfront/)** — AWS WAF가 Amazon CloudFront 배포에 AWS WAF JavaScript SDK 스크립트 태그를 애플리케이션 코드나 빌드 프로세스 변경 없이 자동으로 삽입하는 기능을 발표했습니다. 이를 통해 Bot Control, 계정 탈취 방지(ATP), 계정 생성 사기 방지(ACFP) 등 세 가지 관리형 규칙 그룹에 필요한 클라이언트 측 신호를 별도 코드 수정 없이 제공할 수 있습니다.

## 2026-10-30 · 전일 업데이트

- **[Amazon ElastiCache Serverless 퍼블릭 엔드포인트, AWS GovCloud (US)에서 지원 시작](https://aws.amazon.com/about-aws/whats-new/2026/10/amazon-elasticache-serverless-public-endpoints-govcloud/)** — Amazon ElastiCache Serverless for Valkey가 AWS GovCloud (US) 리전에서 퍼블릭 엔드포인트를 지원합니다. VPN, 배스천 호스트, SSH 터널 없이 VPC 외부 애플리케이션에서 직접 캐시에 연결할 수 있으며, 모든 연결은 TLS 1.3 기반 IAM 인증으로 보호됩니다.

## 2026-10-29 · 전일 업데이트

- **[Amazon EKS Auto Mode, Kubernetes Gateway API 지원 시작](https://aws.amazon.com/about-aws/whats-new/2026/10/amazon-eks-auto-mode-kubernetes-gateway-api/)** — Amazon EKS Auto Mode가 Kubernetes Gateway API를 지원하여 별도 컨트롤러 설치 없이 Gateway 및 HTTPRoute 리소스로 애플리케이션 로드 밸런싱을 구성할 수 있게 되었습니다. HTTP·gRPC 라우팅, 멀티팀 환경을 위한 네임스페이스 간 트래픽 라우팅 등 차세대 Kubernetes 트래픽 관리 표준을 EKS Auto Mode가 자동으로 AWS 인프라를 프로비저닝하며 지원합니다.

## 2026-10-28 · 전일 업데이트

- **[Amazon Aurora Serverless, 최대 384 ACU 지원으로 확장](https://aws.amazon.com/about-aws/whats-new/2026/10/aurora-serverless-supports-384-acu/)** — Amazon Aurora Serverless가 Aurora PostgreSQL 호환 에디션에서 최대 384 ACU(Aurora Capacity Unit)를 지원하며, 이는 기존 256 ACU 대비 50% 증가한 수치입니다. 단일 데이터베이스가 최대 768 GiB 메모리까지 확장 가능해져, 급격한 부하 변동과 긴 유휴 시간이 특징인 에이전틱 AI 애플리케이션에 특히 적합합니다.

## 2026-10-24 · 전일 업데이트

- **[AWS Transit Gateway 및 AWS Cloud WAN, 1:1 NAT 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/10/aws-transit-gateway-cloud-wan-1-1-nat/)** — AWS Transit Gateway와 AWS Cloud WAN이 Regional Private NAT Gateway와의 통합을 통해 어태치먼트에서 직접 1:1 NAT를 지원합니다. 이를 통해 동일한 IP 주소 대역을 사용하는 사설 네트워크 간에 IP 재할당이나 별도 NAT 어플라이언스 없이 통신이 가능해져, M&A나 파트너 네트워크 연결 시 발생하는 CIDR 중복 문제를 해소할 수 있습니다.

## 2026-10-23 · 전일 업데이트

- **[AWS Direct Connect, 인도 방갈로르에서 100G 확장 발표](https://aws.amazon.com/about-aws/whats-new/2026/10/aws-direct-connect-100g-bangalore/)** — 인도 방갈로르 인근 Netmagic DC2 데이터센터의 기존 AWS Direct Connect 위치에서 100Gbps 전용 연결이 지원됩니다. 이를 통해 중국을 제외한 모든 퍼블릭 AWS 리전, AWS GovCloud 리전, AWS Local Zones에 프라이빗 직접 연결이 가능해졌습니다.
- **[AWS, Megaport와 함께 AWS Interconnect 라스트 마일 프리뷰 발표](https://aws.amazon.com/about-aws/whats-new/2026/10/aws-announces-AWS-interconnect-last-mile-megaport-preview/)** — AWS와 Megaport가 협력하여 지사, 데이터센터, 원격 위치를 AWS에 몇 번의 클릭만으로 연결할 수 있는 완전 관리형 연결 서비스인 AWS Interconnect 라스트 마일 프리뷰를 출시했습니다. 31개국 1,200개 이상의 데이터센터를 아우르는 Megaport의 소프트웨어 정의 네트워크(SDN)와 AWS 콘솔을 통해 네트워크 설정의 복잡성을 크게 줄일 수 있습니다.
- **[AWS Transform, 신규 네트워크 구축 및 보안 그룹 현대화 기능 추가](https://aws.amazon.com/about-aws/whats-new/2026/10/aws-transform-new-networks/)** — AWS Transform이 기존 네트워크 마이그레이션 및 현대화 외에도, 신규 네트워크를 처음부터 구축하거나 온프레미스 액세스 규칙을 최적화된 보안 그룹으로 변환해 기존 VPC에 배포하는 기능을 새롭게 지원합니다. 이를 통해 AWS 모범 사례에 맞는 안전하고 확장 가능한 네트워크 기반을 갖출 수 있습니다.

## 2026-10-22 · 전일 업데이트

- **[AWS Direct Connect, 영국 맨체스터에서 100G 확장 발표](https://aws.amazon.com/about-aws/whats-new/2026/10/aws-direct-connect-100g-manchester/)** — AWS가 영국 맨체스터 인근 Equinix MA3 데이터센터의 기존 AWS Direct Connect 위치에서 MACsec 암호화를 지원하는 10Gbps 및 100Gbps 전용 연결을 확장했습니다. 이로써 해당 위치에서 중국을 제외한 모든 퍼블릭 AWS 리전, AWS GovCloud 리전, AWS Local Zones에 대한 프라이빗 직접 네트워크 액세스가 가능해졌으며, 영국 내 100Gbps MACsec 지원 Direct Connect 위치는 세 곳으로 늘었습니다.
- **[AWS Network Firewall, Route 53 Resolved IP Validation 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/10/network-firewall-route-53-ip-validation/)** — AWS Network Firewall이 Route 53 Resolved IP Validation을 지원하여 도메인 기반 필터링을 HTTP/HTTPS 외에 SFTP, SSH 등 모든 프로토콜로 확장했습니다. 이 기능은 연결 대상 IP 주소가 VPC의 Amazon Route 53 VPC Resolver를 통해 확인된 것인지 검증함으로써 클라이언트가 도메인 규칙을 우회하거나 SNI 스푸핑을 시도하는 보안 취약점을 차단합니다.
- **[Amazon WorkSpaces, AI 에이전트의 엔터프라이즈 클라우드 데스크톱 보안 액세스 간소화](https://aws.amazon.com/about-aws/whats-new/2026/10/workspaces-ai-agents-oauth-connection-management)** — Amazon WorkSpaces가 관리형 Model Context Protocol(MCP) 서비스의 일부로 AI 에이전트의 인증 및 데스크톱 연결을 자동 처리하여, 커스텀 코드 작성 없이 에이전트를 관리형 클라우드 데스크톱에 연결할 수 있게 되었습니다. 기존 AWS 자격 증명과 OAuth 2.0을 통해 세션을 생성하고 스트리밍 URL 관리 등의 복잡한 사전 작업을 서비스가 대신 처리하므로, 인프라 운영 부담이 크게 줄어듭니다.

## 2026-10-21 · 전일 업데이트

- **[Amazon ECS Gateway 출시 — ECS 서비스를 위한 관리형 인그레스 솔루션](https://aws.amazon.com/about-aws/whats-new/2026/10/announcing-amazon-ecs-gateway/)** — AWS가 컨테이너화된 애플리케이션의 인그레스 네트워킹을 단순화하는 Amazon ECS Gateway를 발표했습니다. 플랫폼 팀이 게이트웨이에 조직 네트워킹 표준을 한 번 정의하면 Application Load Balancer(ALB) 및 관련 리소스가 자동으로 프로비저닝되며, 애플리케이션 팀은 별도의 네트워킹 전문 지식 없이 해당 표준을 상속받아 중앙 집중식으로 트래픽을 제어할 수 있습니다.

## 2026-10-17 · 전일 업데이트

- **[Oracle Database@AWS, ODB 피어링에서 집계 경로 및 기본 경로 지원](https://aws.amazon.com/about-aws/whats-new/2026/10/oracle-database-aws-aggregate-routes-odb/)** — Oracle Database@AWS(ODB)가 ODB 피어링 구성 시 집계 경로와 기본 경로(0.0.0.0/0) 광고를 지원합니다. 이를 통해 새로운 Amazon VPC나 온프레미스 네트워크를 ODB 네트워크에 연결할 때 CIDR을 개별적으로 추가할 필요 없이 네트워크 운영을 간소화할 수 있습니다.

## 2026-10-16 · 전일 업데이트

- **[AWS HealthOmics, 공유 VPC 지원 시작](https://aws.amazon.com/about-aws/whats-new/2026/10/omics-workflows-shared-vpcs/)** — AWS HealthOmics가 AWS Resource Access Manager(RAM)를 통해 다른 AWS 계정이 관리하는 Amazon VPC를 공유할 수 있게 되었습니다. 이를 통해 조직 내 여러 계정에 걸쳐 서브넷과 보안 그룹을 단일 VPC에서 중앙 집중식으로 관리할 수 있습니다.
- **[Amazon CloudFront, VPC 오리진에 대한 듀얼 스택 지원 발표](https://aws.amazon.com/about-aws/whats-new/2026/10/cloudfront-vpc-origin-dualstack/)** — Amazon CloudFront가 VPC 오리진에 대한 듀얼 스택 지원을 추가하여, 프라이빗 서브넷에 위치한 ALB, NLB, EC2 인스턴스까지 IPv6 트래픽을 엔드투엔드로 전달할 수 있게 되었습니다. 오리진을 인터넷에 노출하지 않고도 IPv6 아키텍처 및 규정 준수 요건을 충족할 수 있습니다.

## 2026-10-15 · 전일 업데이트

- **[노드 부트스트래핑을 위한 AWS Blockchain Snapshots 발표](https://aws.amazon.com/about-aws/whats-new/2026/10/blockchain-snapshots-node-bootstrapping/)** — AWS가 Ethereum 및 Solana 블록체인 노드 운영자를 위해 사전 동기화된 체인 데이터를 Amazon S3에 공개 스냅샷으로 제공하는 Blockchain Snapshots on AWS를 발표했습니다. 이를 통해 P2P 네트워크 동기화 대신 스냅샷에서 노드를 부트스트래핑할 수 있어 지연 시간 단축과 데이터 전송 최적화 효과를 얻을 수 있습니다.

## 2026-10-14 · 전일 업데이트

- **[Amazon Route 53, 프리미엄 도메인 등록·이전·갱신 지원 시작](https://aws.amazon.com/about-aws/whats-new/2026/10/route-53-premium-domains/)** — Amazon Route 53 Domains가 이제 프리미엄 도메인 이름의 검색, 등록, 이전, 갱신, 복원을 직접 지원합니다. 이를 통해 고객은 짧고 기억하기 쉬운 고수요 프리미엄 도메인을 다른 등록 대행사 없이 Route 53 하나로 통합 관리할 수 있게 되었습니다.

## 2026-10-13 · 전일 업데이트

- **[Amazon CloudFront, AWS Lambda Web Functions를 오리진으로 지원](https://aws.amazon.com/about-aws/whats-new/2026/10/cloudfront-lambda-web-functions-origin/)** — Amazon CloudFront가 AWS Lambda Web Functions를 오리진으로 지원하기 시작하여, 엣지에서 TLS 종료·캐싱·커스텀 도메인을 활용한 낮은 지연 시간의 웹 애플리케이션 제공이 가능해졌습니다. CloudFront Origin Access Control(OAC)을 통해 Lambda Web Function에 대한 직접 접근을 차단하여 보안을 강화할 수 있습니다.
- **[Amazon EC2 G7 인스턴스, 유럽(프랑크푸르트) 및 유럽(스톡홀름) 리전에서 제공 시작](https://aws.amazon.com/about-aws/whats-new/2026/10/amazon-g7-european-regions/)** — NVIDIA RTX PRO 4500 Blackwell Server Edition GPU를 탑재한 Amazon EC2 G7 인스턴스가 유럽(프랑크푸르트)과 유럽(스톡홀름) 리전에서 새롭게 제공됩니다. G7 인스턴스는 G6 대비 AI 추론 성능 최대 4.6배, 그래픽 성능 최대 2.1배 향상을 제공하여 AI 모델 배포 및 GPU 가속 워크로드에 활용할 수 있습니다.
- **[AWS Lambda, Lambda Web Functions 발표](https://aws.amazon.com/about-aws/whats-new/2026/10/aws-lambda-web-functions/)** — AWS Lambda가 HTTP 요청을 직접 처리하는 새로운 서버리스 컴퓨팅 기본 단위인 Lambda Web Functions를 발표했습니다. Express나 Hono 같은 기존 프레임워크를 어댑터 없이 그대로 사용할 수 있으며, AI 추론 엔드포인트·SSR 웹 앱·스트리밍 API 등 다양한 워크로드를 지원하고 유휴 CPU 시간이 아닌 활성 CPU 시간 기준으로 과금됩니다.

## 2026-10-10 · 전일 업데이트

- **[Amazon EC2 R8gd 인스턴스, 추가 리전에서 제공 시작](https://aws.amazon.com/about-aws/whats-new/2026/10/amazon-ec2-r8gd-thf/)** — Amazon EC2 R8gd 인스턴스가 AWS European Sovereign Cloud(독일) 리전에서 새롭게 제공됩니다. AWS Graviton4 프로세서 기반으로 최대 11.4TB NVMe SSD 로컬 스토리지, 최대 50Gbps 네트워크 대역폭을 지원하여 고속·저지연 로컬 스토리지가 필요한 애플리케이션에 적합합니다.
- **[Amazon EC2 R8g 인스턴스, 추가 리전에서 제공 시작](https://aws.amazon.com/about-aws/whats-new/2026/10/amazon-ec2-r8g-instances-thf/)** — Amazon EC2 R8g 인스턴스가 AWS European Sovereign Cloud(독일) 리전에서 제공됩니다. AWS Graviton4 프로세서 기반으로 Graviton3 대비 최대 30% 향상된 성능을 제공하며, 데이터베이스·인메모리 캐시·실시간 빅데이터 분석 등 메모리 집약적 워크로드에 적합합니다.
- **[Amazon SageMaker Unified Studio, 커스텀 Tooling 블루프린트 지원 시작](https://aws.amazon.com/about-aws/whats-new/2026/10/sagemaker-custom-tooling-blueprints/)** — Amazon SageMaker Unified Studio에서 커스텀 Tooling 블루프린트를 지원하여, 도메인 관리자가 자체 AWS CloudFormation 템플릿으로 프로젝트 환경의 기반을 정의할 수 있게 되었습니다. 이를 통해 회사 명명 규칙에 맞는 IAM 역할 이름이나 커스텀 권한 경계 등 조직별 요구 사항에 맞춘 환경 구성이 가능합니다.

## 2026-10-09 · 전일 업데이트

- **[AWS Network Firewall, 컨테이너 속성 필터에 와일드카드 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/10/aws-network-firewall-container-attributes-wildcard)** — AWS Network Firewall이 Amazon EKS 및 Amazon ECS의 컨테이너 속성 기반 검사 필터에서 와일드카드 매칭을 지원합니다. 이를 통해 `app=payments-*`와 같은 패턴 하나로 여러 컨테이너 워크로드 변형을 단일 규칙으로 처리할 수 있어 규칙 관리가 간소화됩니다.
- **[Amazon EC2 C8gb 인스턴스, 추가 리전에서 정식 출시](https://aws.amazon.com/about-aws/whats-new/2026/10/amazon-ec2-c8gb/)** — AWS Graviton4 프로세서 기반의 Amazon EC2 C8gb 인스턴스가 미국 동부(오하이오), 미국 서부(북캘리포니아), EU(프랑크푸르트, 아일랜드, 파리, 스톡홀름), 아프리카(케이프타운) 리전에서 추가로 제공됩니다. 최대 300 Gbps EBS 대역폭과 160만 IOPS를 지원하며, 동급 Graviton4 기반 인스턴스 대비 높은 블록 스토리지 성능을 제공합니다.

## 2026-10-08 · 전일 업데이트

- **[AWS Config, 77개 신규 리소스 유형 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/10/aws-config-new-resource-types)** — AWS Config가 Amazon EC2, Amazon S3 Files, Amazon Q Business 등 주요 서비스에 걸쳐 77개의 신규 리소스 유형을 추가로 지원합니다. 전체 리소스 유형 기록을 활성화한 경우 자동으로 추적되며, Config 규칙 및 Config 집계기에서도 활용할 수 있어 AWS 환경에 대한 감사 및 규정 준수 범위가 더욱 확대됩니다.

## 2026-10-07 · 전일 업데이트

- **[AWS Certificate Manager, AWS PrivateLink를 통한 ACME 인증서 발급 지원](https://aws.amazon.com/about-aws/whats-new/2026/10/AWS-Certificate-Manager-ACME-Privatelink)** — AWS Certificate Manager(ACM)가 AWS PrivateLink를 통한 ACME 공개 인증서 발급을 지원하여, 공개 TLS 인증서 요청 및 갱신 트래픽을 AWS 네트워크 내부의 프라이빗 경로로 처리할 수 있게 되었습니다. VPC 인터페이스 엔드포인트를 생성하면 기존 ACME 클라이언트 변경 없이 적용 가능합니다.

## 2026-10-06 · 전일 업데이트

- **[AWS IAM Identity Center, Identity Store에 대한 네트워크 액세스 제어 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/10/aws-identity-store-network-controls/)** — AWS IAM Identity Center가 사용자 및 그룹을 저장하는 Identity Store에 대해 네트워크 액세스 제어를 지원합니다. 요청이 발생하는 네트워크를 기반으로 Identity Store API 및 SCIM API에 대한 액세스를 제한할 수 있어, 사용자 프로비저닝 워크플로와 외부 ID 공급자 연동의 보안을 강화할 수 있습니다.
- **[AWS Client VPN, 디바이스 포스처 평가 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/10/aws-client-vpn-device-posture/)** — AWS Client VPN이 디바이스 포스처 평가를 지원하여, 연결을 시도하는 사용자 디바이스가 보안 및 규정 준수 요건을 충족하는지 확인한 후에만 네트워크 액세스를 허용할 수 있게 되었습니다. CrowdStrike, Jamf, JumpCloud와의 통합을 통해 디바이스 보안 신호를 자동으로 평가함으로써 신뢰할 수 있는 디바이스만 AWS 리소스에 접근하도록 제어할 수 있습니다.

## 2026-10-03 · 전일 업데이트

- **[Amazon ECS, Amazon VPC Lattice를 활용한 블루/그린·선형·카나리 배포 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/10/amazon-ecs-vpc-lattice-blue-green-deployments)** — Amazon ECS가 Amazon VPC Lattice를 사용하는 서비스에 대해 블루/그린, 선형, 카나리 배포 전략을 기본 지원합니다. 이를 통해 VPC 간 및 계정 간 서비스 통신에 VPC Lattice를 활용하는 애플리케이션이 ECS에서 직접 트래픽 전환을 제어하며 안전하게 업데이트를 배포할 수 있습니다.
- **[AgentCore Gateway, VPC 엔드포인트에 대한 프라이빗 TLS 인증서 지원](https://aws.amazon.com/about-aws/whats-new/2026/10/agentcore-gateway-private-tls-vpc/)** — Amazon Bedrock AgentCore Gateway가 MCP, OpenAPI, HTTP 프록시 대상에 대해 프라이빗 CA(인증 기관)가 서명한 TLS 인증서를 지원합니다. 이를 통해 중간 Application Load Balancer 없이 Amazon VPC Lattice 기반 프라이빗 엔드포인트에 직접 연결할 수 있어 VPC 내 보안 연결 구성이 간소화됩니다.

## 2026-10-02 · 전일 업데이트

- **[Amazon Redshift, 데이터 레이크에 대한 리전 간 쿼리 지원](https://aws.amazon.com/about-aws/whats-new/2026/10/redshift-cross-Region-queries-for-data-lake)** — Amazon Redshift가 다른 AWS 리전에 위치한 Amazon S3 데이터 레이크 테이블을 직접 쿼리할 수 있게 되었습니다. Enhanced VPC 라우팅을 통해 S3와 Redshift 간 데이터 레이크 쿼리 트래픽이 VPC 내부에 유지되어, 글로벌 분산 데이터를 다루는 기업과 보안 요구사항이 엄격한 고객에게 유용합니다.
- **[Route 53 Global Resolver 및 DNS Firewall에 DNS 분석 및 인사이트 기능 발표](https://aws.amazon.com/about-aws/whats-new/2026/10/route-53-dns-analytics-insights/)** — Route 53 Global Resolver와 DNS Firewall이 Amazon CloudWatch 네이티브 통합을 통해 DNS 분석 및 인사이트 기능을 제공합니다. 네트워크 관리자와 보안 팀은 DNS 쿼리 패턴에 대한 완전한 관측성을 확보하고, DNS Firewall 규칙 효과 모니터링, 이상 활동 탐지, DNS 인프라 성능 최적화가 가능해집니다.
- **[Amazon Kinesis Video Streams, AWS PrivateLink를 통한 VPC 엔드포인트 지원](https://aws.amazon.com/about-aws/whats-new/2026/09/kinesis-video-streams-vpc-privatelink/)** — Amazon Kinesis Video Streams가 AWS PrivateLink 기반의 인터페이스 VPC 엔드포인트를 지원하여, 컨트롤 플레인과 비디오 수집·재생 데이터 플레인 전반에 걸쳐 트래픽이 AWS 네트워크 내에 유지됩니다. 이를 통해 엄격한 보안·컴플라이언스·네트워크 격리 요구사항을 가진 고객은 인터넷 게이트웨이, NAT 디바이스, 퍼블릭 IP 없이 비디오를 수집·저장·재생할 수 있습니다.

## 2026-10-01 · 전일 업데이트

- **[AWS CLI, Agent Toolkit for AWS의 대량 스킬 업데이트 및 버전 확인 기능 지원](https://aws.amazon.com/about-aws/whats-new/2026/09/aws-cli-agent-toolkit-update-skill/)** — AWS CLI에 Agent Toolkit for AWS를 위한 두 가지 새로운 명령이 추가되어, 설치된 모든 스킬의 버전을 레지스트리와 비교하거나 단일 명령으로 일괄 업데이트할 수 있게 되었습니다. 이를 통해 15,000개 이상의 AWS API에 대한 에이전트 스킬을 더 효율적으로 최신 상태로 유지할 수 있습니다.
- **[AWS Parallel Computing Service, 스케일링 로그 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/09/aws-pcs-scaling-logs/)** — AWS Parallel Computing Service(AWS PCS)가 클러스터 내 컴퓨팅 노드 그룹의 스케일링 상태 변화를 기록하는 스케일링 로그를 지원합니다. 인스턴스 시작, 노드 등록, 스케일 다운, 실패 원인 등을 추적할 수 있어 스케일링 문제 해결이 용이해집니다.
- **[AWS Transfer Family, SFTP 커넥터 할당량 최대 1,000개까지 자동 승인 지원](https://aws.amazon.com/about-aws/whats-new/2026/09/aws-transfer-family-sftp-connector-quota-1000/)** — AWS Transfer Family가 SFTP 커넥터 할당량 증가 요청을 AWS 계정당 최대 1,000개까지 자동으로 승인하도록 변경되어, 수동 승인 대기 없이 파일 전송 규모를 확장할 수 있게 되었습니다. 자동 승인은 서비스 관리형 및 Amazon VPC Lattice 이그레스를 사용하는 커넥터 모두에 적용됩니다.

## 2026-09-30 · 전일 업데이트

- **[AWS DataSync, 공유 VPC 지원 시작](https://aws.amazon.com/about-aws/whats-new/2026/09/aws-datasync-shared-vpcs/)** — AWS DataSync가 AWS Resource Access Manager(RAM)를 통해 공유된 서브넷과 VPC 엔드포인트를 사용한 데이터 전송을 지원합니다. 이를 통해 계정마다 별도의 DataSync VPC 엔드포인트를 생성할 필요 없이 중앙 계정에서 관리되는 공유 서브넷을 통해 프라이빗 데이터 전송이 가능해져 운영 부담이 줄어듭니다.
- **[Amazon ElastiCache Serverless for Valkey, 퍼블릭 엔드포인트 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/09/amazon-elasticache-serverless-public-endpoints/)** — Amazon ElastiCache Serverless for Valkey가 퍼블릭 엔드포인트를 지원하여 VPN, 배스천 호스트, SSH 터널 없이 인터넷을 통해 캐시에 직접 연결할 수 있게 되었습니다. VPC 구성이나 별도 인프라 프로비저닝 없이 1분 이내에 생성 가능해 프로토타이핑이나 VPC에 접근하기 어려운 워크로드에 유용합니다.
- **[Amazon Route 53 Resolver DNS Firewall의 Palo Alto Networks Advanced DNS Security 지원, 정식 출시(GA)](https://aws.amazon.com/about-aws/whats-new/2026/09/route-53-dns-firewall-panw-dns-security-generally-available)** — Amazon Route 53 Resolver DNS Firewall이 Palo Alto Networks(PANW) Advanced DNS Security와의 통합을 32개 AWS 리전에서 정식 출시하여, 별도 방화벽 배포나 VPC 구성 변경 없이 VPC 내에서 직접 악성 DNS 트래픽을 탐지·차단할 수 있습니다. C&C, 악성코드, 피싱, 신규 등록 도메인 등 PANW의 DNS 위협 보호 규칙을 Route 53 DNS Firewall을 통해 바로 적용할 수 있습니다.

## 2026-09-26 · 전일 업데이트

- **[AWS IAM 아웃바운드 ID 페더레이션, OIDC 디스커버리용 인터페이스 VPC 엔드포인트 지원](https://aws.amazon.com/about-aws/whats-new/2026/09/aws-sts-vpc-oidc/)** — AWS IAM 아웃바운드 ID 페더레이션이 이제 AWS PrivateLink를 통한 인터페이스 VPC 엔드포인트를 지원하여, OIDC 디스커버리 메타데이터 및 JWKS 검증 키 엔드포인트에 퍼블릭 인터넷을 거치지 않고 VPC 내부에서 직접 액세스할 수 있습니다. 이를 통해 외부 서비스에 액세스하는 AWS 워크로드가 단기 JWT를 보다 안전하게 발급받을 수 있습니다.

## 2026-09-25 · 전일 업데이트

- **[AWS Network Security Manager, 미국 동부(버지니아 북부) 리전에서 정식 출시](https://aws.amazon.com/about-aws/whats-new/2026/09/network-security-manager-us-east-va/)** — AWS Network Security Manager가 정식 출시되어 AWS WAF, AWS Shield Advanced를 통한 방화벽 및 DDoS 보호 정책을 AWS 조직 전체에 일관되게 배포·적용할 수 있습니다. 향후 AWS Network Firewall 지원도 추가될 예정이며, 상시 보안 배포 자동화 기능을 통해 대규모 보안 정책 관리를 간소화합니다.
- **[확장 가능한 LLM 추론을 위한 Amazon SageMaker HyperPod Inference Gateway 출시](https://aws.amazon.com/about-aws/whats-new/2026/09/sagemaker-hyperpod-inference-gateway/)** — Amazon SageMaker HyperPod Inference Gateway는 Kubernetes 네이티브 GPU 인식 라우팅 시스템으로, 기존 라운드로빈 로드 밸런싱을 실시간 추론 신호 기반 라우팅으로 대체해 첫 번째 토큰 지연 시간을 최대 82%, p99 TTFT를 최대 97~98% 줄입니다. EKS 관리형 애드온으로 애플리케이션 변경 없이 기존 SageMaker HyperPod 인프라에 배포할 수 있습니다.
- **[Amazon GameLift Servers, 5개 신규 리전 및 8개 로컬 존으로 확장](https://aws.amazon.com/about-aws/whats-new/2026/09/amazon-gamelift-servers-region-expansion-2026)** — Amazon GameLift Servers가 5개의 신규 AWS 리전과 8개의 AWS 로컬 존으로 확장되어 라틴 아메리카, 동남아시아, 유럽, 중동, 남아시아 지역의 플레이어와 서버 간 지리적 거리로 인한 지연 시간 문제를 완화합니다. 게임 개발사는 플레이어에 더 가까운 위치에 게임 서버 플릿을 배포해 멀티플레이어 게임 경험을 개선할 수 있습니다.

## 2026-09-24 · 전일 업데이트

- **[Amazon EMR on EKS, IPv6 Amazon EKS 클러스터 지원 시작](https://aws.amazon.com/about-aws/whats-new/2026/09/amazon-emr-eks-ipv6-support)** — Amazon EMR on EKS가 IPv6 Amazon EKS 클러스터에서의 워크로드 실행을 지원합니다. 이를 통해 대규모 Apache Spark 및 Apache Flink 워크로드를 IPv6의 광대한 주소 공간을 활용해 실행할 수 있어 IP 주소 고갈 문제를 해소할 수 있습니다.

## 2026-09-23 · 전일 업데이트

- **[Amazon Route 53 Resolver, 2세대 AWS Outposts 랙에서 정식 출시](https://aws.amazon.com/about-aws/whats-new/2026/09/route-53-resolver-gen2-outposts/)** — Amazon Route 53 Resolver가 2세대 AWS Outposts에서 정식 출시되어, Outpost에서 실행되는 워크로드의 DNS 쿼리를 로컬에서 직접 처리함으로써 지연 시간을 줄이고 Service Link 의존성을 제거합니다. 또한 Service Link 연결이 끊어진 상황에서도 캐시된 DNS 레코드를 유지해 지속적인 DNS 해석을 보장합니다.

## 2026-09-22 · 전일 업데이트

- **[Amazon EVS, FedRAMP Class C 범위에 포함](https://aws.amazon.com/about-aws/whats-new/2026/09/amazon-evs-fedramp-class-c/)** — Amazon Elastic VMware Service(EVS)가 미국 전 리전에서 FedRAMP Class C(구 Moderate 기준) 범위에 포함되었습니다. 이를 통해 미국 정부 기관 및 관련 고객은 Amazon VPC 내 EC2 베어메탈 인스턴스에서 VMware Cloud Foundation(VCF)을 실행할 때 표준화된 보안 인증 기준을 충족할 수 있습니다.

## 2026-09-19 · 전일 업데이트

- **[Amazon ECS Express Mode, AWS Graviton(ARM64) 워크로드 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/09/amazon-ecs-express-mode-arm-architecture/)** — Amazon ECS Express Mode가 ARM64 CPU 아키텍처를 지원하여 AWS Graviton 기반 컴퓨팅에 ARM 컨테이너 이미지를 손쉽게 배포할 수 있게 되었습니다. 이를 통해 x86 인스턴스 대비 최대 40% 향상된 가격 대비 성능을 활용할 수 있으며, 네트워킹·로드 밸런싱 등 인프라 구성은 ECS Express Mode가 자동으로 처리합니다.
- **[AWS RTB Fabric, 구성 가능한 가용 영역 어피니티 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/09/aws-rtb-fabric-configurable-availability-zone-affinity/)** — AWS RTB Fabric이 응답자 게이트웨이에 대해 구성 가능한 가용 영역(AZ) 어피니티를 지원하여, 파트너가 자신의 AZ 또는 게이트웨이가 걸쳐 있는 임의의 AZ로 연결하도록 선택할 수 있게 되었습니다. 이를 통해 AdTech 기업의 DSP·SSP가 여러 AZ에 걸쳐 운영하는 입찰 시스템의 인프라 효율을 추가 비용 없이 높일 수 있습니다.
- **[AWS PrivateLink, 네트워크 세그먼트 액세스를 위한 터널 엔드포인트 발표](https://aws.amazon.com/about-aws/whats-new/2026/9/privatelink-tunnel-endpoint/)** — AWS PrivateLink가 새로운 유형의 VPC 엔드포인트인 '터널' 엔드포인트를 도입하여, 다른 VPC 또는 계정의 네트워크 세그먼트에 비공개·안전하게 액세스할 수 있게 되었습니다. 기존에는 외부 벤더 등 제3자와 리소스를 공유하려면 개별 리소스마다 별도 설정이 필요했으나, 이제 터널 엔드포인트를 통해 네트워크 세그먼트 전체에 접근할 수 있어 계정 간 연결 구성이 간소화됩니다.

## 2026-09-18 · 전일 업데이트

- **[AWS Transfer Family, NLB 뒤에 위치한 SFTP 서버에서 소스 IP 보존 지원](https://aws.amazon.com/about-aws/whats-new/2026/09/transfer-family-sftp-source-ip-nlb/)** — AWS Transfer Family가 VPC 호스팅 엔드포인트의 SFTP 서버 앞에 NLB를 배치할 때 Proxy Protocol v2(PPv2)를 사용해 클라이언트 소스 IP를 보존하도록 지원합니다. 이를 통해 기존에 NLB의 프라이빗 IP로 대체되던 문제가 해결되어 IP 기반 감사, 액세스 제어, 컴플라이언스 요구사항을 충족할 수 있습니다.

## 2026-09-17 · 전일 업데이트

- **[AWS Client VPN, MacOS 27 Golden Gate 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/09/aws-client-vpn-macos-golden-gate/)** — AWS Client VPN이 클라이언트 버전 6.0 이상부터 MacOS 27 Golden Gate를 지원합니다. 기존에 지원하던 MacOS 13.0~26.0, Windows, Ubuntu-Linux에 이어 최신 MacOS 버전에서도 원격 액세스가 가능해졌습니다.
- **[AWS Step Functions, 신규 AWS 서비스 통합을 자동으로 추가 — AWS Lambda MicroVMs 시작으로](https://aws.amazon.com/about-aws/whats-new/2026/06/aws-step-functions-integrations/)** — AWS Step Functions가 새로운 AWS 서비스 출시 후 몇 주 내에 AWS SDK 통합을 자동으로 추가하도록 개선되었으며, AWS Lambda MicroVMs 및 AWS Lambda Core가 첫 번째 대상입니다. 이를 통해 별도 업데이트를 기다리지 않고 최신 서비스를 워크플로에서 즉시 오케스트레이션할 수 있습니다.

## 2026-09-16 · 전일 업데이트

- **[AWS Direct Connect, 전용 연결에 대한 정액제 요금 발표](https://aws.amazon.com/about-aws/whats-new/2026/09/aws-direct-connect-announces-flat-rate-pricing/)** — AWS Direct Connect가 10G 및 100G 전용 연결에 대해 정액제 요금 옵션을 도입했습니다. 대용량 지속적 데이터 전송 아웃(DTO) 워크로드를 운영하는 고객이 월별 비용을 예측하기 어려웠던 문제를 해소할 수 있습니다.
- **[Amazon Q Console에서 자연어로 CloudTrail 이벤트 분석](https://aws.amazon.com/about-aws/whats-new/2026/09/cloudtrail-amazon-q-console/)** — AWS CloudTrail이 Amazon Q Console과 통합되어 자연어 질문만으로 CloudTrail 구성 확인, 보안 조사, 운영 문제 해결이 가능해졌습니다. 별도의 쿼리 작성이나 로그 파일 수동 파싱 없이 계정 활동을 분석할 수 있어 보안 감사 및 컴플라이언스 대응이 간소화됩니다.

## 2026-09-11 · 전일 업데이트

- **[2세대 단일 랙 AWS Outposts 출시 발표](https://aws.amazon.com/about-aws/whats-new/2026/09/single-rack-aws-outposts/)** — AWS가 2세대 단일 랙 AWS Outposts의 일반 공급을 발표했습니다. 이 42U 자급식 랙은 최대 2,688 vCPU와 100TB의 Amazon EBS 스토리지를 제공하며, 공간·전력 제약 환경에서 낮은 지연 시간과 로컬 데이터 처리가 필요한 워크로드를 위해 컴퓨팅·스토리지·네트워킹을 단일 유닛으로 통합합니다.
- **[Amazon CloudWatch, 합성 모니터를 통한 TGW 리전 간 피어링 네트워크 상태 지표 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/09/cloudwatch-network-monitoring-tgw-support/)** — Amazon CloudWatch Network Monitoring의 합성 모니터가 AWS Transit Gateway 리전 간 피어링 연결 경로에서 발생하는 성능 저하의 원인이 AWS 네트워크인지 판별하는 네트워크 상태 지표(NHI)를 지원합니다. 기존에는 AWS Direct Connect 경로에만 NHI가 적용되었으나, 이번 업데이트로 피어링된 리전 간 경로까지 확대되어 장애 원인 격리 시간을 단축할 수 있습니다.
- **[AWS Elemental MediaLive, A/B 포렌식 워터마킹 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/09/medialive-ab-forensic-watermarking/)** — AWS Elemental MediaLive가 A/B 포렌식 워터마킹을 지원하여, 단일 채널에서 시각적으로 투명한 서로 다른 워터마크를 포함한 두 개의 동기화된 출력 변형을 생성합니다. 다운스트림 패키징 및 CDN 인프라가 이를 세션별 고유 시퀀스로 조합해 유출 콘텐츠의 출처를 추적할 수 있습니다.
- **[AWS Storage Gateway, Amazon S3 File Gateway의 FIPS 준수 프라이빗 연결 지원](https://aws.amazon.com/about-aws/whats-new/2026/09/storage-gateway-fips-privatelink-s3/)** — AWS Storage Gateway가 Amazon S3 File Gateway에 대해 AWS PrivateLink를 통한 FIPS 140-3 검증 엔드포인트를 지원합니다. 이제 FIPS 준수 트래픽을 퍼블릭 인터넷을 거치지 않고 프라이빗 AWS 네트워크 내에서 처리할 수 있어, 규제 대상 워크로드에서의 활용이 용이해집니다.
- **[Amazon EVS, 추가 리전으로 서비스 확대](https://aws.amazon.com/about-aws/whats-new/2026/09/amazon-evs-available-in-additional-regions/)** — Amazon Elastic VMware Service(Amazon EVS)가 아시아 태평양(오사카), 아시아 태평양(타이베이), 유럽(스페인), 이스라엘(텔아비브) 리전에서 새롭게 제공됩니다. Amazon EVS는 AWS Nitro 기반의 EC2 베어메탈 인스턴스 위에서 Amazon VPC 내에 VMware Cloud Foundation(VCF) 환경을 직접 실행할 수 있게 해줍니다.

## 2026-09-10 · 전일 업데이트

- **[AWS Lambda, Lambda Managed Instances에서 Graviton5 기반 EC2 인스턴스 지원](https://aws.amazon.com/about-aws/whats-new/2026/09/aws-lambda-graviton5-ec2/)** — AWS Lambda가 Lambda Managed Instances에서 Graviton5 기반 C9g, C9gd, M9g, M9gd 인스턴스를 지원하기 시작했습니다. Graviton4 대비 최대 25% 향상된 컴퓨팅 성능을 제공하며, 인프라 관리 없이 EC2 가격 이점을 활용할 수 있습니다.
- **[Amazon EBS Volume Clones, 계정 간 볼륨 복사 지원](https://aws.amazon.com/about-aws/whats-new/2026/09/ebs-volume-clones-cross-account-copy/)** — Amazon EBS Volume Clones가 계정 간 EBS 볼륨 복사 및 재암호화를 지원합니다. 대상 계정의 AWS KMS 키로 재암호화하면서 볼륨을 복사할 수 있어, 프로덕션과 개발 환경을 별도 계정으로 분리한 조직이 안전하게 데이터를 공유할 수 있습니다.
- **[Amazon CloudFront용 Dynamic Image Transformation, 4가지 신규 기능 추가](https://aws.amazon.com/about-aws/whats-new/2026/08/dynamic-image-transformation-adds-new-features/)** — Amazon CloudFront용 Dynamic Image Transformation(DIT)에 커스텀 레이블 감지 기반 스마트 크롭, 고급 구성 제어, 브라우저 및 디바이스별 자동 이미지 최적화 등 4가지 새로운 기능이 추가되었습니다. 이를 통해 다양한 디바이스 환경에서 적절한 크기의 이미지를 효율적으로 제공할 수 있습니다.

## 2026-09-09 · 전일 업데이트

- **[Amazon CloudFront용 Dynamic Image Transformation에 4가지 새로운 기능 추가](https://aws.amazon.com/about-aws/whats-new/2026/08/dynamic-image-transfromation-adds-new-features/)** — Amazon CloudFront용 Dynamic Image Transformation(DIT)에 커스텀 레이블 감지 기반 스마트 크롭, 고급 구성 제어, 멀티 계층 디바이스 감지를 활용한 자동 이미지 최적화 등 4가지 새로운 기능이 추가되었습니다. 이를 통해 스마트폰부터 스마트 TV까지 다양한 디바이스에서 최적화된 이미지를 제공할 수 있어 콘텐츠 전송 효율이 향상됩니다.

## 2026-09-05 · 전일 업데이트

- **[Amazon EC2 C8g 인스턴스, 추가 리전에서 제공 시작](https://aws.amazon.com/about-aws/whats-new/2026/09/amazon-ec2-c8g-instances-additional-regions/)** — Amazon EC2 C8g 인스턴스가 AWS 아시아 태평양(타이베이, 뉴질랜드) 및 AWS GovCloud(US-East) 리전에서 새롭게 제공됩니다. AWS Graviton4 프로세서 기반으로 Graviton3 대비 최대 30% 향상된 성능을 제공하며, HPC·배치 처리·게임·비디오 인코딩 등 컴퓨팅 집약적 워크로드에 적합합니다.

## 2026-09-04 · 전일 업데이트

- **[Amazon EC2 P6-B200 인스턴스, AWS 아시아 태평양(하이데라바드) 리전 출시](https://aws.amazon.com/about-aws/whats-new/2026/09/amazon-ec2-p6-b200-instances-available-asia-pacific-hyderabad)** — NVIDIA Blackwell GPU 기반의 Amazon EC2 P6-B200 인스턴스가 AWS 아시아 태평양(하이데라바드) 리전에서 제공됩니다. P5en 대비 최대 2배의 AI 학습·추론 성능과 최대 3.2Tbps의 EFAv4 네트워킹을 지원합니다.
- **[Amazon EC2 P6-B300 인스턴스, AWS 아시아 태평양(자카르타) 리전 출시](https://aws.amazon.com/about-aws/whats-new/2026/09/amazon-ec2-p6-b300-instances-available-asia-pacific-jakarta)** — NVIDIA Blackwell Ultra GPU 8개와 6.4Tbps EFA 네트워킹을 갖춘 Amazon EC2 P6-B300 인스턴스가 AWS 아시아 태평양(자카르타) 리전에서 출시되었습니다. P6-B200 대비 2배의 네트워킹 대역폭과 1.5배의 GPU 메모리를 제공하여 대규모 파운데이션 모델 학습 및 배포에 적합합니다.
- **[Amazon CloudFront, 정액제 요금제 API 지원 발표](https://aws.amazon.com/about-aws/whats-new/2026/09/cloudfront-flat-rate-pricing-plans-api/)** — Amazon CloudFront의 정액제 요금제를 이제 AWS CLI, SDK, CloudFormation, CDK 또는 PricingPlanManager API를 통해 프로그래밍 방식으로 구독 및 관리할 수 있습니다. 이를 통해 IaC 워크플로에서 콘솔 수동 작업 없이 콘텐츠 전송, WAF, DDoS, DNS 등을 포함한 정액 요금제를 자동화할 수 있습니다.
- **[AWS Gateway Load Balancer, 빠른 장애 복구를 위한 TCP Reset 지원](https://aws.amazon.com/about-aws/whats-new/2026/09/aws-gateway-load-balancer-tcp-reset/)** — AWS Gateway Load Balancer(GWLB)가 대상 인스턴스가 비정상 상태가 되거나 등록 해제될 때, 또는 유휴 타임아웃 만료 시 TCP Reset(RST) 패킷을 전송하는 기능을 지원합니다. 이를 통해 장애 감지 및 복구 시간을 기존 수 분에서 수 초로 단축할 수 있습니다.
- **[Amazon S3, FIPS 엔드포인트에 대한 PrivateLink 지원](https://aws.amazon.com/about-aws/whats-new/2026/09/amazon-s3-privatelink-fips-endpoints)** — Amazon S3가 FIPS 140-3 검증 엔드포인트에 대해 AWS PrivateLink를 지원하기 시작했습니다. 이를 통해 보안 및 규정 준수 요건이 있는 고객은 트래픽을 VPC 내부에 유지하면서 FIPS 검증 암호화 모듈을 사용해 S3에 연결할 수 있습니다.
- **[Amazon MemoryDB, AWS GovCloud(미국) 리전에서 AWS PrivateLink 지원](https://aws.amazon.com/about-aws/whats-new/2026/09/amazon-memorydb-privatelink/)** — Amazon MemoryDB가 AWS GovCloud(US-West) 및 AWS GovCloud(US-East) 리전에서 AWS PrivateLink를 통한 프라이빗 액세스를 지원합니다. 인터페이스 VPC 엔드포인트를 생성하면 퍼블릭 인터넷에 트래픽을 노출하지 않고 VPC에서 MemoryDB에 안전하게 연결할 수 있습니다.

## 2026-09-01 · 전일 업데이트

- **[Amazon Redshift, Enhanced VPC Routing 환경에서 AWS IAM Identity Center 인증 지원](https://aws.amazon.com/about-aws/whats-new/2026/08/amazon-redshift-supports-idc-evr)** — Amazon Redshift가 Enhanced VPC Routing(EVR)이 구성된 프로비저닝 클러스터 및 서버리스 워크그룹에서 AWS IAM Identity Center 인증을 지원합니다. 이를 통해 기업 자격 증명으로 SSO 액세스가 가능하며, 모든 트래픽이 Amazon VPC를 통해 AWS 네트워크 내에서만 이동하므로 데이터 상주 및 네트워크 격리 요건을 충족할 수 있습니다.
- **[Amazon Cognito, 사용자 풀 도메인 없이 머신 간 인증 지원](https://aws.amazon.com/about-aws/whats-new/2026/08/amazon-cognito-get-client-token/)** — Amazon Cognito가 새로운 GetClientToken API 작업을 통해 사용자 풀 도메인 구성 없이 AWS SDK, CLI, 또는 API로 직접 머신 간(M2M) 액세스 토큰을 발급받을 수 있게 되었습니다. 이를 통해 마이크로서비스 및 자동화 워크로드의 서비스 간 통신 인증 경로가 추가되어 네트워크 구성 복잡도를 줄일 수 있습니다.

## 2026-08-29 · 전일 업데이트

- **[Amazon EC2 C8gn 인스턴스, AWS 유럽(파리) 리전에서 출시](https://aws.amazon.com/about-aws/whats-new/2026/08/amazon-ec2-c8gn-europe-paris/)** — AWS Graviton4 프로세서 기반의 Amazon EC2 C8gn 인스턴스가 유럽(파리) 리전에서 제공됩니다. 최대 600 Gbps 네트워크 대역폭을 지원하며, 네트워크 최적화 EC2 인스턴스 중 가장 높은 네트워크 대역폭을 제공합니다.
- **[Amazon EC2 P6-B300 인스턴스, 추가 AWS 리전에서 출시](https://aws.amazon.com/about-aws/whats-new/2026/08/amazon-ec2-p6-b300-instances-available-additional-regions)** — Amazon EC2 P6-B300 인스턴스가 아시아 태평양(하이데라바드) 및 남미(상파울루) 리전으로 확대 제공됩니다. 6.4 Tbps EFA 네트워킹과 300 Gbps 전용 ENA 처리량을 갖추고 있으며, P6-B200 대비 2배의 네트워킹 대역폭을 제공해 대규모 파운데이션 모델 학습 및 배포에 적합합니다.

## 2026-08-27 · 전일 업데이트

- **[Amazon EC2 R8id 인스턴스, 추가 AWS 리전에서 제공 시작](https://aws.amazon.com/about-aws/whats-new/2026/08/amazon-ec2-r8id/)** — Amazon EC2 R8id 인스턴스가 아시아 태평양(뭄바이, 말레이시아, 시드니), 캐나다(중부), 유럽(아일랜드, 스톡홀름) 리전으로 확대 제공됩니다. R8id 인스턴스는 최대 22.8TB NVMe SSD 로컬 스토리지와 R6id 대비 최대 43% 높은 성능을 제공하여 인메모리 데이터베이스 및 실시간 빅데이터 분석 등 메모리 집약적 워크로드에 적합합니다.
- **[Amazon EC2 C8id 및 M8id 인스턴스, 추가 AWS 리전에서 제공 시작](https://aws.amazon.com/about-aws/whats-new/2026/08/amazon-ec2-c8id-m8id-aws-regions/)** — Amazon EC2 C8id 인스턴스는 아시아 태평양(시드니)과 캐나다(중부), M8id 인스턴스는 아시아 태평양(뭄바이)과 캐나다(중부) 리전으로 확대 제공됩니다. 두 인스턴스 모두 최대 22.8TB의 로컬 NVMe SSD 스토리지를 제공하며, 이전 6세대 인스턴스 대비 최대 43% 높은 컴퓨팅 성능과 3.3배 더 많은 메모리 대역폭을 지원합니다.

## 2026-08-26 · 전일 업데이트

- **[AWS Batch, Amazon ECS Managed Instances 지원 시작](https://aws.amazon.com/about-aws/whats-new/2026/08/aws-batch-on-ecs-managed-instances/)** — AWS Batch가 Amazon ECS Managed Instances(ECS MI)를 새로운 컴퓨팅 옵션으로 지원하여, GPU 가속 및 컴퓨팅 집약적 배치 워크로드를 AWS 관리형 인프라에서 실행할 수 있게 되었습니다. AMI 업데이트, 보안 패치, 인스턴스 수명 주기를 AWS가 자동으로 처리하므로 고객이 직접 Amazon EC2 인프라를 관리하는 운영 부담이 줄어듭니다.
- **[AWS Lambda MicroVMs, AWS PrivateLink 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/08/lambda-microvms-supports-privatelink)** — AWS Lambda MicroVMs가 AWS PrivateLink를 지원하여 Amazon VPC 리소스에서 퍼블릭 인터넷을 거치지 않고 Lambda MicroVMs에 직접 프라이빗 연결이 가능해졌습니다. 이를 통해 금융, 의료, 공공 분야 등 규제 산업의 엄격한 네트워크 격리 요건을 충족할 수 있습니다.

## 2026-08-22 · 전일 업데이트

- **[Amazon EC2 C8gd, M8gd, R8gd 인스턴스, 추가 AWS 리전에서 제공 시작](https://aws.amazon.com/about-aws/whats-new/2026/08/amazon-ec2-c8gd-m8gd/)** — Amazon EC2 C8gd, M8gd, R8gd 인스턴스가 싱가포르, 멕시코(중부), 멜버른, 취리히 등 추가 리전으로 확대 제공됩니다. AWS Graviton4 프로세서 기반으로 최대 11.4TB의 로컬 NVMe SSD 스토리지를 탑재하며, Graviton3 대비 최대 30% 향상된 성능을 제공합니다.

## 2026-08-21 · 전일 업데이트

- **[라스베이거스, 네바다주 신규 AWS Local Zone 일반 출시 발표](https://aws.amazon.com/about-aws/whats-new/2026/08/aws-local-zones-las-vegas-nevada/)** — AWS가 미국 라스베이거스, 네바다주에 새로운 AWS Local Zone을 일반 출시했습니다. 이 로컬 존은 Amazon EC2 C7i/M7i/R7i/C8gn 인스턴스, Amazon EBS, Amazon ECS, Amazon EKS, Application Load Balancer, AWS Direct Connect를 지원하여 해당 대도시권 사용자에게 낮은 지연 시간의 컴퓨팅·네트워킹 서비스를 제공합니다.
- **[Amazon EC2 P6-B300 인스턴스, 아시아 태평양(서울) 리전에서 출시](https://aws.amazon.com/about-aws/whats-new/2026/08/amazon-ec2-p6-b300/)** — Amazon EC2 P6-B300 인스턴스가 아시아 태평양(서울) 리전에서 사용 가능해졌습니다. 이 인스턴스는 6.4 Tbps EFA 네트워킹과 300 Gbps 전용 ENA 처리량을 제공하며, P6-B200 대비 2배의 네트워킹 대역폭을 갖춰 대규모 파운데이션 모델 학습 및 추론 워크로드에 적합합니다.
- **[Amazon CloudFront, Amazon S3 Multi-Region Access Points에 대한 Origin Access Control(OAC) 지원](https://aws.amazon.com/about-aws/whats-new/2026/08/amazon-cloudfront-oac-s3-mrap)** — Amazon CloudFront가 Amazon S3 Multi-Region Access Points(MRAP)에 대해 Origin Access Control(OAC)을 지원하기 시작했습니다. 이를 통해 고객은 별도의 SigV4a 서명 처리 없이 지정된 CloudFront 배포에서만 MRAP 오리진에 액세스하도록 제한할 수 있어, 글로벌 분산 콘텐츠 제공의 보안과 운영 편의성이 향상됩니다.
- **[AWS Direct Connect, 인바운드 프리픽스 제어 및 더 높은 프리픽스 규모 지원 도입](https://aws.amazon.com/about-aws/whats-new/2026/08/aws-direct-connect-new-prefix-controls)** — AWS Direct Connect가 인바운드 프리픽스 제어 기능을 도입하여 프라이빗 및 트랜짓 가상 인터페이스(VIF)에서 IPv4·IPv6 각각 최대 1,000개의 경로 프리픽스를 허용합니다. 기존 최대 100개 제한으로 인해 경로 요약 등의 우회 설계가 필요했던 대규모 온프레미스 네트워크 환경에서 운영 복잡성이 크게 줄어들 것으로 기대됩니다.

## 2026-08-20 · 전일 업데이트

- **[AWS Marketplace, Amazon Lightsail 지원 시작](https://aws.amazon.com/about-aws/whats-new/2026/08/aws-marketplace-launch-ami-amazon-lightsail)** — AWS Marketplace에서 선택된 AMI를 Amazon Lightsail에 바로 배포할 수 있게 되었습니다. 고정 월정액으로 컴퓨팅·스토리지·데이터 전송을 제공하는 Lightsail의 간편한 인스턴스 생성 경험과 Marketplace AMI를 결합해 애플리케이션 배포가 더욱 쉬워졌습니다.
- **[AWS Storage Gateway, Tape 및 Volume Gateway에 FIPS 준수 프라이빗 연결 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/08/storage-gateway-fips-privatelink/)** — AWS Storage Gateway의 Tape Gateway와 Volume Gateway가 AWS PrivateLink를 통해 FIPS 140-3 검증 엔드포인트를 지원하게 되었습니다. 이제 FIPS 준수 트래픽을 퍼블릭 인터넷 대신 VPC 내 인터페이스 VPC 엔드포인트를 통해 프라이빗 AWS 네트워크로 유지할 수 있어 규제 대상 워크로드에서의 활용이 용이해졌습니다.

## 2026-08-18 · 전일 업데이트

- **[Amazon EC2 Auto Scaling, 인스턴스 일괄 종료 지원](https://aws.amazon.com/about-aws/whats-new/2026/08/amazon-ec2-auto-scaling-batch-termination)** — Amazon EC2 Auto Scaling이 단일 API 호출로 최대 100개의 인스턴스를 일괄 종료하는 기능을 지원합니다. AI/ML 학습 작업이나 이벤트 기반 아키텍처처럼 대규모 플릿을 빠르게 축소해야 하는 워크로드에서 API 호출 횟수를 줄이고 스케일 다운 속도를 높일 수 있습니다.
- **[Amazon MSK, Provisioned 클러스터에 대한 사용자 지정 도메인 이름 구성 지원](https://aws.amazon.com/about-aws/whats-new/2026/17/amazon-msk-custom-domain-names/)** — Amazon MSK Provisioned 클러스터에서 ZooKeeper 및 KRaft 모드 모두 클러스터 수준의 사용자 지정 도메인 이름을 손쉽게 설정할 수 있게 되었습니다. 이를 통해 클러스터 마이그레이션, 재해 복구 페일오버, 스케일링 시 클라이언트 애플리케이션의 연결 엔드포인트를 재구성 없이 유지할 수 있습니다.
- **[AWS Network Firewall, 스테이트풀 규칙 적중 횟수 지원](https://aws.amazon.com/about-aws/whats-new/2026/08/aws-network-firewall-stateful-rule-hit-counts/)** — AWS Network Firewall이 스테이트풀 규칙별 적중 횟수를 제공하여 각 규칙이 네트워크 트래픽과 얼마나 자주 매칭되는지 파악할 수 있게 되었습니다. 이를 통해 인시던트 대응 가속화, 중복·미사용 규칙 식별, 정책 변경 검증 등 방화벽 정책 관리를 개선할 수 있습니다.
- **[Amazon OpenSearch Service, VPC 도메인에 대한 자동 시맨틱 강화 지원](https://aws.amazon.com/about-aws/whats-new/2026/08/amazon-opensearch-service-vpc/)** — Amazon OpenSearch Service가 VPC 도메인에서도 자동 시맨틱 강화 기능을 지원하여, 프라이빗 네트워크 환경의 고객이 도메인을 퍼블릭 인터넷에 노출하지 않고도 AI 기반 시맨틱 검색을 활용할 수 있게 되었습니다. 이 기능은 쿼리의 의미를 이해해 키워드 일치 없이도 관련 결과를 반환하는 컨텍스트 인식 검색을 가능하게 합니다.

## 2026-08-14 · 전일 업데이트

- **[AWS Client VPN, CLI 지원·관리 제어·빠른 연결 기능 추가](https://aws.amazon.com/about-aws/whats-new/2026/08/aws-client-vpn-cli/)** — AWS VPN Client v6.0.x가 출시되어 CLI 지원, 기업용 관리 제어, 빠른 연결 수립 기능이 추가되었습니다. CLI를 통해 VPN 연결을 자동화 워크플로 및 IaC 배포에 통합할 수 있으며, 기존에는 서드파티 도구가 필요했던 작업을 기본 기능으로 처리할 수 있습니다.
- **[Spot Placement Score, 로컬 존 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/08/spot-placement-score-local-zones/)** — AWS Spot Placement Score가 이제 로컬 존을 포함한 점수를 제공하여 Spot 용량 요청 성공 가능성이 높은 위치를 더 넓은 범위에서 파악할 수 있습니다. 기존에는 로컬 존 용량 정보가 지역 및 영역 점수에서 제외되었으나, 이제 선택적으로 포함할 수 있습니다.
- **[AWS Certificate Manager, 이메일에서 DNS 검증 방식으로 전환 지원](https://aws.amazon.com/about-aws/whats-new/2026/08/AWS-Certificate-Manager-Email-DNS-Switch)** — AWS Certificate Manager(ACM)가 기존 공개 TLS 인증서의 도메인 검증 방식을 인증서 재발급이나 ARN 변경 없이 이메일에서 DNS로 전환할 수 있도록 지원합니다. CA/B Forum의 이메일 기반 도메인 검증 폐지 방침에 따라 ACM은 2027년부터 이메일 검증 인증서 발급을 단계적으로 중단할 예정입니다.

## 2026-08-13 · 전일 업데이트

- **[AWS Global View, AWS 리전 및 AWS 로컬 존을 위한 인터랙티브 맵 뷰 제공](https://aws.amazon.com/about-aws/whats-new/2026/08/aws-global-view-map-view/)** — AWS Management Console의 AWS Global View에 인터랙티브 맵 뷰가 추가되어, 기존 목록 방식 대신 지도에서 AWS 리전과 로컬 존의 위치를 시각적으로 확인할 수 있게 되었습니다. 이를 통해 고객은 글로벌 AWS 인프라 풋프린트를 보다 직관적으로 파악하고 인프라 배치 결정을 내릴 수 있습니다.

## 2026-08-11 · 전일 업데이트

- **[Amazon EC2, 애플리케이션 상태 확인 기능 도입](https://aws.amazon.com/about-aws/whats-new/2026/08/amazon-ec2-application-status-checks)** — Amazon EC2가 인스턴스 내 애플리케이션 수준의 문제를 감지하고 대응할 수 있는 새로운 상태 확인 기능을 출시했습니다. 웹 서버 중단, Docker 데몬 미실행, 잘못된 네트워킹 구성, 트래픽 전달 불가 네트워크 인터페이스 등 애플리케이션 계층 장애를 자동으로 탐지할 수 있어 기존 시스템 수준 상태 확인을 보완합니다.

## 2026-08-09 · 전일 업데이트

- **[Amazon VPC IPAM, BYOIP 접두사에 대한 BGP 경로 보호 모니터링 및 위임된 RPKI 지원](https://aws.amazon.com/about-aws/whats-new/2026/08/amazon-vpc-ipam-bgp-rpki-byoip/)** — Amazon VPC IPAM이 BYOIP 접두사에 대해 BGP 경로 보호 모니터링과 위임된 RPKI 관리를 지원합니다. 네트워크 관리자는 단일 대시보드에서 RPKI 유효성 상태, ROA 강도, 경로 중복 감지를 중앙 집중식으로 확인하고 계정 및 리전 전반의 ROA 관리를 자동화할 수 있습니다.

## 2026-08-08 · 전일 업데이트

- **[Amazon OpenSearch UI, 네트워크 액세스 제어 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/08/opensearch-ui-network-access-control)** — Amazon OpenSearch Service의 OpenSearch UI 애플리케이션에 네트워크 액세스 제어 기능이 추가되어, aws:SourceVpce·aws:SourceVpc·aws:SourceIp 등 IAM 조건 키를 활용해 승인된 네트워크로만 액세스를 제한할 수 있습니다. ID 기반·리소스 기반·서비스 제어 정책 등 세 가지 수준에서 네트워크 제한을 적용해 일관된 데이터 경계를 구성할 수 있습니다.

## 2026-08-07 · 전일 업데이트

- **[Amazon EC2 G7 인스턴스, AWS 유럽(스페인) 리전에서 출시](https://aws.amazon.com/about-aws/whats-new/2026/08/amazon-ec2-g7-available-spain)** — NVIDIA RTX PRO 4500 Blackwell GPU를 탑재한 Amazon EC2 G7 인스턴스가 유럽(스페인) 리전에서 제공됩니다. G6 대비 AI 추론 성능 최대 4.6배, 그래픽 성능 최대 2.1배 향상되어 언어 번역·영상 분석·음성 인식 등 GPU 가속 워크로드에 활용할 수 있습니다.
- **[Amazon EC2 M8g 인스턴스, 추가 리전으로 확대 제공](https://aws.amazon.com/about-aws/whats-new/2026/08/amazon-ec2-m8g-instances-additional-regions/)** — AWS Graviton4 프로세서 기반의 Amazon EC2 M8g 인스턴스가 AWS 아시아 태평양(타이베이) 및 AWS 멕시코(중부) 리전에서 새롭게 제공됩니다. Graviton3 기반 인스턴스 대비 최대 30% 향상된 성능을 제공하며, 애플리케이션 서버·마이크로서비스·게임 서버 등 범용 워크로드에 적합합니다.

## 2026-08-06 · 전일 업데이트

- **[AWS Lambda, VPC 외부 함수에 최대 3,000 Mbps 확장형 네트워크 대역폭 지원 발표](https://aws.amazon.com/about-aws/whats-new/2026/08/aws-lambda-network-bandwidth/)** — AWS Lambda가 VPC 외부에서 실행되는 함수에 대해 메모리 크기에 비례하는 확장형 네트워크 대역폭을 지원합니다. 메모리 2 GB에서 625 Mbps, 10 GB에서 최대 3,000 Mbps까지 제공되어 대용량 데이터를 처리하는 지연 시간에 민감한 워크로드의 데이터 전송 성능이 크게 향상됩니다.

## 2026-08-05 · 전일 업데이트

- **[[미리 보기 발표] AWS Network Firewall 기능으로 포워드 프록시 재도입](https://aws.amazon.com/about-aws/whats-new/2026/08/aws-network-firewall-forward-proxy-preview/)** — AWS Network Firewall이 기존의 모든 필터링 기능을 유지하면서 명시적 포워드 프록시로도 동작할 수 있게 되었습니다. 이전에 별도 제품으로 분리되어 있던 프록시 기능이 Network Firewall에 통합되어, 단일 보안 정책으로 데이터 유출 및 악성코드 주입에 대한 중앙 집중식 보안 제어가 가능해집니다.
- **[Amazon EC2 C8g 인스턴스, 추가 리전에서 제공 시작](https://aws.amazon.com/about-aws/whats-new/2026/08/amazon-ec2-c8g-instances-additional-regions/)** — Amazon EC2 C8g 인스턴스가 유럽(파리), 아프리카(케이프타운), 이스라엘(텔아비브), 캐나다 서부(캘거리) 리전에서 새롭게 제공됩니다. AWS Graviton4 프로세서 기반으로 Graviton3 대비 최대 30% 향상된 성능을 제공하며, HPC·배치 처리·게임·비디오 인코딩 등 컴퓨팅 집약적 워크로드에 적합합니다.
- **[AWS Application Load Balancer 및 Network Load Balancer, RFC 9151 준수 보안 정책 지원](https://aws.amazon.com/about-aws/whats-new/2026/08/aws-application-network/)** — AWS ALB와 NLB가 미국 NSA의 CNSA 1.0 요건을 정의한 RFC 9151을 준수하는 새로운 TLS 기반 보안 정책을 지원합니다. TLS 1.2 및 TLS 1.3 프로토콜에서 CNSA 1.0 TLS 보안 요건을 충족해야 하는 고객은 이제 ALB·NLB에서 해당 정책을 직접 적용할 수 있습니다.
- **[Amazon EC2 I8g 인스턴스, AWS 유럽(파리) 및 아시아 태평양(자카르타) 리전 출시](https://aws.amazon.com/about-aws/whats-new/2026/08/amazon-ec2-i8g-instances-aws-paris-jakarta-regions/)** — AWS Graviton4 프로세서 기반의 스토리지 최적화 Amazon EC2 I8g 인스턴스가 유럽(파리)과 아시아 태평양(자카르타) 리전에서 정식 출시되었습니다. 3세대 AWS Nitro SSD를 탑재하여 I4g 대비 TB당 실시간 스토리지 성능이 최대 65% 향상되고, 스토리지 I/O 지연 시간은 최대 50% 단축됩니다.

## 2026-08-01 · 전일 업데이트

- **[Amazon CloudWatch, 관리형 Prometheus 수집기 발표](https://aws.amazon.com/about-aws/whats-new/2026/07/cloudwatch-managed-collectors/)** — Amazon CloudWatch가 에이전트 배포 없이 Prometheus 지표를 수집할 수 있는 완전 관리형 수집기를 출시했습니다. 기존에는 자체 관리형 OpenTelemetry Collector를 직접 배포·운영해야 했으나, 이제 스크레이프 설정과 리소스 연결만 제공하면 CloudWatch가 프로비저닝과 스케일링을 자동으로 처리합니다.

## 2026-07-31 · 전일 업데이트

- **[AWS Direct Connect, Virtual Interface에서 BGP 경로 가시성 지원](https://aws.amazon.com/about-aws/whats-new/2026/07/aws-direct-connect-bgp-visibility/)** — AWS Direct Connect가 프라이빗·트랜짓·퍼블릭 Virtual Interface에서 BGP 경로 가시성을 제공하여, AWS가 수락하거나 광고하는 경로를 AS 경로 및 BGP 커뮤니티 값과 함께 확인할 수 있게 되었습니다. 이를 통해 네트워크 관리자는 하이브리드 네트워크의 라우팅 문제 해결 및 경로 전파 검증을 보다 효율적으로 수행할 수 있습니다.
- **[AWS Transit Gateway, 정책 기반 라우팅(PBR) 정식 출시 발표](https://aws.amazon.com/about-aws/whats-new/2026/07/aws-transit-gateway-policy-based-routing/)** — AWS Transit Gateway가 정책 기반 라우팅(PBR)을 정식 지원하여, 목적지 IP 주소만이 아닌 출발지·목적지 IP, 포트, 프로토콜 등 복합 패킷 속성을 기반으로 트래픽 전달 방향을 세밀하게 제어할 수 있게 되었습니다. 이로써 트래픽 스티어링이나 워크로드 격리를 위해 다중 VPC 아키텍처를 구성하던 복잡성과 운영 부담을 줄일 수 있습니다.

## 2026-07-30 · 전일 업데이트

- **[AWS Glue REST API 커넥터, VPC 지원·필터 푸시다운·파티션 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/07/aws-glue-rest-connector-filtering-partitioning-vpc)** — AWS Glue의 REST API 커넥터가 VPC 연결, 필터 푸시다운, 파티션 지원을 새롭게 제공합니다. 이를 통해 프라이빗 엔드포인트에 안전하게 연결하고, 필요한 데이터만 전송하며, 병렬 읽기로 수집 속도를 높이는 ETL 파이프라인을 커스텀 코드 없이 구성할 수 있습니다.

## 2026-07-29 · 전일 업데이트

- **[Amazon EKS, 클러스터 OIDC 엔드포인트에 AWS PrivateLink 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/07/amazon-eks-oidc-endpoint-privatelink)** — Amazon EKS 클러스터의 OIDC 디스커버리 및 JWKS 엔드포인트를 AWS PrivateLink를 통해 VPC 내부에서 인터넷 없이 비공개로 접근할 수 있게 되었습니다. 이를 통해 eksctl, Terraform, 커스텀 토큰 검증기 등 VPC 내 도구들이 인터페이스 VPC 엔드포인트를 생성하여 IRSA 관련 OIDC 문서와 JWKS를 안전하게 조회할 수 있습니다.

## 2026-07-28 · 전일 업데이트

- **[Amazon Neptune, IAM 태그 기반 액세스 제어 지원](https://aws.amazon.com/about-aws/whats-new/2026/07/amazon-neptune-tbac/)** — Amazon Neptune Database가 IAM을 위한 태그 기반 액세스 제어(TBAC)를 지원하여, AWS 리소스 태그와 IAM 주체 태그를 IAM 정책 및 서비스 제어 정책(SCP)의 조건으로 활용해 데이터 플레인 작업에 대한 액세스를 제어할 수 있게 되었습니다. 이를 통해 대규모 다중 클러스터 환경에서 클러스터별 ARN을 일일이 열거하지 않고도 속성 기반으로 조직의 액세스 경계를 동적으로 적용할 수 있습니다.

## 2026-07-24 · 전일 업데이트

- **[Amazon CloudWatch Logs, Application Load Balancer 로그 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/07/amazon-cloudwatch-logs/)** — Amazon CloudWatch Logs가 ALB 로그를 벤디드 로그로 지원하여 액세스·연결·헬스 체크 로그를 CloudWatch에서 직접 분석할 수 있게 되었습니다. CloudWatch 텔레메트리 활성화 규칙을 통해 기존 및 신규 ALB 리소스의 로깅을 자동 구성할 수 있어 네트워크 트래픽 문제 진단이 간소화됩니다.
- **[Amazon EVS, 추가 리전으로 서비스 확대](https://aws.amazon.com/about-aws/whats-new/2026/07/amazon-evs-available-in-additional-regions/)** — Amazon Elastic VMware Service(Amazon EVS)가 아시아 태평양(서울), 유럽(취리히), 유럽(스톡홀름) 리전에서 새롭게 제공됩니다. AWS Nitro 기반 EC2 베어메탈 인스턴스 위에서 Amazon VPC 내에 VMware Cloud Foundation 환경을 직접 구성할 수 있어, 더 많은 지역에서 VMware 워크로드를 AWS로 신속하게 마이그레이션할 수 있습니다.
- **[SageMaker AI 추론에서 G7e 인스턴스 제공 리전 확대](https://aws.amazon.com/about-aws/whats-new/2026/07/g7e-sagemaker-ai/)** — Amazon EC2 G7e 인스턴스가 아시아 태평양(서울·도쿄) 및 유럽(런던) 리전의 Amazon SageMaker AI 추론에서 사용 가능해졌습니다. G7e 인스턴스는 최대 1,600 Gbps의 Elastic Fabric Adapter 네트워킹 대역폭을 제공하며, 이전 세대 G6e 대비 최대 2.3배 향상된 추론 성능으로 아시아·유럽 최종 사용자에게 더 가까운 위치에서 엔드포인트를 배포할 수 있습니다.
- **[Amazon SageMaker AI 추론, G7 인스턴스 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/07/amazon-sagemaker-ai-g7/)** — Amazon SageMaker AI 추론이 NVIDIA RTX PRO 4500 Blackwell GPU 기반 G7 인스턴스를 지원하며, 이전 세대 G6 대비 최대 4.6배 향상된 AI 추론 성능을 제공합니다. GPU당 32GB 메모리를 갖춰 중대형 생성형 AI 모델을 과도한 프로비저닝이나 모델 양자화 없이 비용 효율적으로 서빙할 수 있습니다.

## 2026-07-23 · 전일 업데이트

- **[AWS Network Load Balancer, 맞춤형 트래픽 라우팅을 위한 리스너 규칙 지원](https://aws.amazon.com/about-aws/whats-new/2026/07/aws-network-load-balancer-supports-listener-rules/)** — Network Load Balancer(NLB)가 리스너 규칙을 지원하여 소스 IP 주소 유형에 따라 트래픽을 서로 다른 대상 그룹으로 라우팅할 수 있게 되었습니다. 이를 통해 단일 듀얼 스택 NLB에서 IPv6 클라이언트 트래픽은 IPv6 대상으로, IPv4 클라이언트 트래픽은 IPv4 대상으로 각각 전달하면서 양쪽 모두 원본 클라이언트 IP 주소를 종단 간 보존할 수 있습니다.
- **[Amazon EKS Auto Mode 및 Karpenter에서 EFA 및 배치 그룹 지원](https://aws.amazon.com/about-aws/whats-new/2026/07/amazon-eks-efa-placement-groups/)** — Amazon EKS가 EKS Auto Mode와 오픈소스 Karpenter 프로젝트의 노드 풀에서 Amazon EC2 배치 그룹과 Elastic Fabric Adapter(EFA) 네트워크 디바이스 구성을 지원합니다. 이를 통해 분산 학습 및 추론 워크로드에 최적화된 네트워크 인터페이스 구성과 EC2 인스턴스의 물리적 배치를 세밀하게 제어할 수 있습니다.
- **[AWS Direct Connect, 페루 리마에서 100G 확장 발표](https://aws.amazon.com/about-aws/whats-new/2026/07/aws-direct-connect-100g-lima/)** — AWS가 페루 리마의 Cirion 데이터센터 내 기존 AWS Direct Connect 위치에서 100Gbps 전용 연결을 확장한다고 발표했습니다. 이번 확장은 페루 최초로 MACsec 암호화를 지원하는 100Gbps Direct Connect 연결을 제공하며, 중국을 제외한 모든 퍼블릭 AWS 리전, AWS GovCloud 리전, AWS 로컬 존에 대한 프라이빗 네트워크 액세스가 가능합니다.

## 2026-07-22 · 전일 업데이트

- **[Amazon EC2 R6in 및 R6idn 인스턴스, 추가 리전에서 제공 시작](https://aws.amazon.com/about-aws/whats-new/2026/07/amazon-ec2-r6in-r6idn/)** — Amazon EC2 R6in 및 R6idn 인스턴스가 유럽(파리)과 캐나다(중부) 리전에서 새롭게 제공됩니다. 이 6세대 네트워크 최적화 인스턴스는 최대 200Gbps 네트워크 대역폭을 지원하며, 5세대 대비 2배 높은 네트워크 대역폭과 패킷 처리 성능을 제공합니다.
- **[Amazon EC2 C6in 인스턴스, 아시아 태평양(타이베이) 리전에서 제공 시작](https://aws.amazon.com/about-aws/whats-new/2026/07/amazon-ec2-c6in/)** — Amazon EC2 C6in 인스턴스가 아시아 태평양(타이베이) 리전에서 새롭게 제공됩니다. 최대 200Gbps 네트워크 대역폭을 지원하는 이 6세대 네트워크 최적화 인스턴스는 네트워크 가상 어플라이언스, 텔코 5G UPF, 데이터 분석 등 고성능 네트워크 집약적 워크로드에 활용할 수 있습니다.
- **[Amazon EC2 M6in 및 M6idn 인스턴스, 추가 리전에서 제공 시작](https://aws.amazon.com/about-aws/whats-new/2026/07/amazon-ec2-m6in-m6idn/)** — Amazon EC2 M6in 및 M6idn 인스턴스가 아시아 태평양(하이데라바드)과 남미(상파울루) 리전에서 새롭게 제공됩니다. 최대 200Gbps 네트워크 대역폭을 갖춘 이 6세대 네트워크 최적화 인스턴스는 고성능 파일 시스템, 분산형 웹 서비스 등 네트워크 집약적 워크로드의 성능과 처리량 향상에 활용할 수 있습니다.
- **[Amazon ECS 고급 배포 전략, AWS 유럽 소버린 클라우드에서 지원 시작](https://aws.amazon.com/about-aws/whats-new/2026/07/ecs-adv-deployments-eu-sovereign-cloud/)** — Amazon ECS의 블루/그린, 선형, 카나리 배포 전략이 AWS 유럽 소버린 클라우드에서 새롭게 지원됩니다. 별도의 커스텀 배포 툴링 없이 배포 라이프사이클 훅, 베이크 타임, 빠른 롤백 등 프로덕션 수준의 제어 기능을 활용해 컨테이너화된 애플리케이션을 더 안전하게 업데이트할 수 있습니다.

## 2026-07-21 · 전일 업데이트

- **[AWS CloudTrail에서 ID 기반으로 네트워크 활동 이벤트를 선택적으로 로깅](https://aws.amazon.com/about-aws/whats-new/2026/07/aws-cloudtrail-filter-useridentity-advance-selectors/)** — AWS CloudTrail의 VPC 엔드포인트 네트워크 활동 이벤트에 대해 IAM 사용자 ID 기반 필터링이 추가되었습니다. 이를 통해 신뢰할 수 없는 ID의 액세스 거부 이벤트만 선택적으로 기록하는 등 로깅 비용과 노이즈를 줄이면서 무단 액세스 시도를 효과적으로 포착할 수 있습니다.
- **[그리스 아테네 AWS 로컬 존 정식 출시 발표](https://aws.amazon.com/about-aws/whats-new/2026/07/aws-local-zone-athens-greece/)** — AWS가 그리스 아테네에 새로운 로컬 존을 정식 출시했으며, 이는 EMEA 지역에서 Amazon S3 및 Amazon EBS 로컬 스냅샷을 지원하는 두 번째 로컬 존입니다. 그리스 내 데이터 레지던시 요구 사항 충족을 위해 Amazon EC2(C7i·M7i·R7i 인스턴스), Amazon S3, Amazon EBS 등 주요 서비스를 현지에서 이용할 수 있습니다.
- **[KNFSD File Cache 프리뷰 출시 발표](https://aws.amazon.com/about-aws/whats-new/2026/07/knfsd-file-cache/)** — AWS가 오픈소스 기반의 확장 가능한 NFS 캐시 솔루션인 KNFSD File Cache를 프리뷰로 공개했습니다. 온프레미스 파일러, 다른 AWS 가용 영역·리전의 파일 시스템, 또는 AWS Interconnect를 통한 멀티클라우드 환경의 NFS 서버를 마운트하여 AWS 내 NFS 클라이언트에 재공유함으로써 네트워크 파일 액세스 성능을 향상시킬 수 있습니다.

## 2026-07-17 · 전일 업데이트

- **[Amazon CloudWatch Logs Insights, 25개의 새로운 쿼리 명령 및 함수 추가](https://aws.amazon.com/about-aws/whats-new/2026/7/amazon-cloudwatch-logs-insights-ql/)** — Amazon CloudWatch Logs Insights 쿼리 언어에 타입 변환·인코딩 함수(hexToAscii, decToHex 등), 날짜/시간 함수(parseDate, formatDate 등), 통계 집계, 결측값 처리, 시간 창 비교, 이상값 탐지, 룩업 데이터 보강 등 25개의 새로운 명령과 함수가 추가되었습니다. 이를 통해 복잡한 로그 분석 및 상관 관계 파악이 더욱 용이해져 네트워킹 운영 관측성이 향상됩니다.

## 2026-07-16 · 전일 업데이트

- **[Amazon EC2 G7e 인스턴스, 추가 리전에서 제공 시작](https://aws.amazon.com/about-aws/whats-new/2026/07/amazon-g7e-additional-regions/)** — Amazon EC2 G7e 인스턴스가 유럽(프랑크푸르트, 스톡홀름) 및 아시아 태평양(뭄바이) 리전에서 새롭게 제공됩니다. NVIDIA RTX PRO 6000 Blackwell GPU 기반으로 G6e 대비 최대 2.3배 추론 성능을 제공하며, LLM·생성형 AI·공간 컴퓨팅 워크로드에 활용할 수 있습니다.
- **[Amazon RDS 및 Aurora, 추가 AWS 리전에서 R8g·M8g 데이터베이스 인스턴스 지원](https://aws.amazon.com/about-aws/whats-new/2026/7/amazon-rds-aurora-r8g-m8g-regions/)** — AWS Graviton4 기반 R8g 및 M8g 데이터베이스 인스턴스가 Amazon Aurora(MySQL·PostgreSQL 호환)와 Amazon RDS의 여러 추가 리전에서 정식 제공됩니다. 이를 통해 더 많은 리전의 고객이 Graviton4의 향상된 성능과 비용 효율성을 데이터베이스 워크로드에 활용할 수 있습니다.
- **[AWS Elastic Disaster Recovery, AWS 간 워크로드 복구 시간 단축](https://aws.amazon.com/about-aws/whats-new/2026/07/aws-drs-fast-recovery/)** — AWS Elastic Disaster Recovery(AWS DRS)가 Amazon EC2에서 실행 중인 소스 서버에 대해 불필요한 준비 단계를 건너뛰어 Windows는 최대 65%, Linux는 최대 40% 복구 시간을 단축합니다. AWS 기반 워크로드는 이미 호환 드라이버와 구성을 갖추고 있어 더 적은 단계로 빠르게 애플리케이션을 복구할 수 있습니다.
- **[Amazon CloudWatch, 로그 보강을 위한 룩업 프로세서 발표](https://aws.amazon.com/about-aws/whats-new/2026/07/amazon-cloudwatch-lookup-processor/)** — Amazon CloudWatch가 CloudWatch Pipeline 내에서 CSV 파일 기반 룩업 테이블을 활용해 로그 이벤트에 추가 컨텍스트를 자동으로 보강하는 룩업 프로세서를 지원합니다. 예를 들어 IP 주소와 애플리케이션 팀을 매핑한 CSV를 업로드하면 VPC Flow Logs 수집 시 팀 소유 정보를 자동으로 태깅할 수 있어 네트워크 로그 분석이 용이해집니다.
- **[Amazon EC2 M8in, M8idn, M8ib, M8idb 인스턴스, 추가 리전에서 제공 시작](https://aws.amazon.com/about-aws/whats-new/2026/07/m8in-m8idn-m8ib-m8idb-new-regions)** — 네트워크 최적화 인스턴스인 Amazon EC2 M8in·M8idn과 EBS 최적화 인스턴스인 M8ib·M8idb가 미국 동부(오하이오), 유럽(아일랜드), 아시아 태평양(도쿄) 리전에서 추가로 제공됩니다. M8in·M8idn은 최대 600Gbps 네트워크 대역폭을 제공하며, 최신 6세대 AWS Nitro 카드를 탑재해 이전 세대 대비 최대 43% 높은 성능을 발휘합니다.

## 2026-07-15 · 전일 업데이트

- **[Amazon Managed Service for Apache Flink, Flink 애플리케이션 구축·운영을 위한 AI Agent Skills 제공](https://aws.amazon.com/about-aws/whats-new/2026/07/amazon-managed-service-flink-agent-skills/)** — Amazon Managed Service for Apache Flink가 AI 코딩 어시스턴트에 전문 가이던스를 제공하는 AI Agent Skills를 출시했습니다. 애플리케이션 생성, 트러블슈팅, 스케일링, 모니터링, 네트워킹 구성, 비용 최적화 등의 작업을 지원하며 Flink 2.2 등 최신 버전으로의 업그레이드도 간소화합니다.
- **[Amazon CloudFront Functions, CloudFront 액세스 로그로의 직접 로깅 지원](https://aws.amazon.com/about-aws/whats-new/2026/07/cloudfront-functions-access-logs/)** — Amazon CloudFront Functions에서 새로운 헬퍼 메서드 cf.logCustomData()를 사용해 커스텀 데이터를 CloudFront 액세스 로그에 직접 기록할 수 있게 되었습니다. 기존에는 함수 로그가 Amazon CloudWatch Logs에 별도로 저장되어 액세스 로그와 상호 연계가 필요했으나, 이번 업데이트로 단일 로그 시스템에서 엣지 함수 동작과 요청 정보를 통합 분석할 수 있습니다.

## 2026-07-11 · 전일 업데이트

- **[Amazon EC2 네트워크/EBS 인스턴스, 추가 리전에서 제공 시작](https://aws.amazon.com/about-aws/whats-new/2026/07/amazon-ec2-r8in-r8ib-r8idn-r8idb)** — Amazon EC2 R8in, R8ib, R8idn, R8idb 인스턴스가 아시아 태평양(도쿄) 및 유럽(프랑크푸르트, 아일랜드) 리전에서 새롭게 제공됩니다. 특히 R8in·R8idn 인스턴스는 600 Gbps 네트워크 대역폭을 지원하며, 이는 향상된 네트워킹 EC2 인스턴스 중 최고 수준입니다.
- **[Amazon EC2 G7 인스턴스, AWS 미국 동부(버지니아 북부) 리전에서 제공 시작](https://aws.amazon.com/about-aws/whats-new/2026/07/amazon-ec2-g7-available-North-Virginia)** — NVIDIA RTX PRO 4500 Blackwell Server Edition GPU 기반의 Amazon EC2 G7 인스턴스가 미국 동부(버지니아 북부) 리전에서 출시되었습니다. G6 인스턴스 대비 AI 추론 성능은 최대 4.6배, 그래픽 성능은 최대 2.1배 향상되어 AI 모델 배포 및 GPU 가속 워크로드에 활용할 수 있습니다.
- **[AWS DMS Schema Conversion, 오프라인 SQL Server 변환 지원](https://aws.amazon.com/about-aws/whats-new/2026/07/aws-dms-schema-conversion-offline-source/)** — AWS Database Migration Service(DMS) Schema Conversion이 Microsoft SQL Server의 오프라인 소스 변환을 지원하여, 소스 데이터베이스에 직접 연결하지 않고도 스키마 변환이 가능해졌습니다. 이를 통해 보안 검토, 방화벽 변경, VPN 설정 없이 마이그레이션을 진행할 수 있어 엄격한 보안 정책을 가진 조직에 특히 유용합니다.
- **[Amazon EC2 I8g 인스턴스, AWS GovCloud(미국) 리전에서 제공 시작](https://aws.amazon.com/about-aws/whats-new/2026/07/amazon-ec2-i8g-instances-aws-govcloud-us-regions/)** — 스토리지 최적화 Amazon EC2 I8g 인스턴스가 AWS GovCloud(미국 동부, 미국 서부) 리전에서 정식 출시되었습니다. AWS Graviton4 프로세서와 3세대 AWS Nitro SSD를 탑재하여 이전 세대 I4g 대비 컴퓨팅 성능은 최대 60%, 스토리지 I/O 지연 시간은 최대 50% 개선되었습니다.

## 2026-07-10 · 전일 업데이트

- **[AWS Client VPN, 4개 추가 AWS 리전으로 가용 범위 확대](https://aws.amazon.com/about-aws/whats-new/2026/07/aws-client-vpn-four-additional-regions/)** — AWS Client VPN이 캐나다 서부(캘거리), 멕시코(중부), 아시아 태평양(뉴질랜드·타이베이) 등 4개 신규 리전에서 제공됩니다. 이 완전 관리형 서비스를 통해 원격 인력이 AWS 및 온프레미스 네트워크 리소스에 안전하게 연결할 수 있으며, 별도의 하드웨어 VPN 어플라이언스 없이 단일 콘솔에서 관리할 수 있습니다.
- **[AWS Config, 191개 추가 관리형 규칙 지원](https://aws.amazon.com/about-aws/whats-new/2026/07/aws-config-additional-managed-rules)** — AWS Config가 Amazon Bedrock, Amazon SageMaker, Amazon ECS, Amazon EKS, Amazon RDS 등 주요 서비스를 대상으로 191개의 관리형 규칙을 새롭게 지원합니다. 신규 규칙은 암호화, 로깅, 퍼블릭 액세스, 네트워크 보안, 데이터 보호 등의 구성 평가를 포함하며, AI 워크로드와 핵심 클라우드 인프라 전반의 거버넌스 적용 범위가 확대됩니다.

## 2026-07-09 · 전일 업데이트

- **[AWS Security Hub, 공개적으로 접근 가능한 리소스를 식별하는 Network Scanning 기능 출시](https://aws.amazon.com/about-aws/whats-new/2026/07/aws-security-hub-network-scanning/)** — AWS Security Hub에 Network Scanning 기능이 추가되어 실제 인터넷에서 접근 가능한 리소스를 탐지할 수 있게 되었습니다. 보안 그룹 규칙이나 라우팅 테이블 기반의 이론적 분석이 아닌 실제 프로빙 방식으로 AWS 및 Azure 환경의 공개 IP, 가상 머신, 로드 밸런서의 열린 포트와 실행 중인 서비스를 식별합니다.

## 2026-07-08 · 전일 업데이트

- **[Amazon EC2 C8ine 인스턴스, AWS 유럽(프랑크푸르트) 리전에서 제공 시작](https://aws.amazon.com/about-aws/whats-new/2026/07/amazon-ec2-c8ine-aws-frankfurt/)** — Amazon EC2 C8ine 인스턴스가 AWS 유럽(프랑크푸르트) 리전에서 사용 가능해졌습니다. 6세대 AWS Nitro 카드를 탑재해 이전 세대 C6in 대비 최대 43% 높은 성능과 vCPU당 최대 2.5배 향상된 패킷 처리 성능을 제공하며, 인터넷 게이트웨이를 통한 트래픽에서 최대 2배 높은 네트워크 처리량을 지원합니다.
- **[AWS, VPC Encryption Controls에 선언적 제어 기능 도입](https://aws.amazon.com/about-aws/whats-new/2026/07/vpc-encryption-controls-declarative-controls/)** — 이제 선언적 정책(declarative policies)을 사용해 환경 내 모든 VPC에 VPC Encryption Controls를 모니터링 또는 강제 적용 모드로 중앙 집중식 관리할 수 있습니다. 계정, 조직 또는 특정 조직 단위 수준에서 VPC 내·간 전송 중 암호화를 감사·적용하고 HIPAA, FedRAMP, PCI 등 규정 준수를 입증하는 데 활용할 수 있습니다.

## 2026-07-07 · 전일 업데이트

- **[Amazon EVS, VCF 9.0 및 9.1 지원 발표](https://aws.amazon.com/about-aws/whats-new/2026/07/amazon-evs-vcf9)** — Amazon Elastic VMware Service(EVS)가 VMware Cloud Foundation(VCF) 9.0 및 9.1을 지원합니다. Amazon VPC 내 EC2 베어메탈 인스턴스에서 최신 VCF 버전을 직접 실행하고, 기존 데이터센터와 동일한 도구·프로세스로 관리할 수 있습니다.

## 2026-07-03 · 전일 업데이트

- **[AWS Config, 8개의 새로운 리소스 유형 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/06/aws-config-new-resource-types)** — AWS Config가 Amazon API Gateway, Amazon EC2, Amazon S3 Vectors 등 주요 서비스에 걸쳐 8개의 새로운 리소스 유형을 추가로 지원합니다. 이를 통해 더 넓은 범위의 리소스에 대한 검색, 평가, 감사 및 교정이 가능해지며, 전체 리소스 유형 기록이 활성화된 경우 자동으로 추적됩니다.

## 2026-07-02 · 전일 업데이트

- **[ECS Service Connect, 영역 인식 라우팅 지원 시작](https://aws.amazon.com/about-aws/whats-new/2026/07/ecs-service-connect-zone-aware/)** — Amazon ECS의 ECS Service Connect가 영역 인식 라우팅을 지원하여, 동일 AZ 내 서비스 간 트래픽을 우선 라우팅함으로써 AZ 간 데이터 전송 비용과 지연 시간을 줄일 수 있습니다. 엔드포인트 수가 변동되더라도 트래픽 가중치를 동적으로 조정해 대상 서비스 전반의 부하 균형을 유지합니다.
- **[Amazon ECS Express Mode, 사용자 정의 태스크 정의 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/07/amazon-ecs-express-mode-custom-task-def/)** — Amazon ECS Express Mode가 사용자 정의 태스크 정의를 지원하여, 기존 CI/CD 파이프라인 및 IaC 워크플로에서 사용하던 태스크 정의를 Express Mode의 간소화된 배포 환경에서 그대로 재사용할 수 있습니다. 이를 통해 기존 운영 방식을 유지하면서도 Express Mode의 인프라 자동화 이점을 함께 활용할 수 있습니다.
- **[AWS Network Firewall, Amazon EKS 및 Amazon ECS 컨테이너 속성 기반 검사 지원](https://aws.amazon.com/about-aws/whats-new/2026/06/aws-network-firewall-container-attributes-referencing)** — AWS Network Firewall이 컨테이너 속성 기반 규칙을 지원하여, Amazon EKS의 네임스페이스·클러스터 이름·레이블, Amazon ECS의 클러스터 이름·컨테이너 인스턴스 속성 등 네이티브 컨테이너 구성 요소로 방화벽 정책을 작성할 수 있습니다. 파드 스케일링이나 재시작 시마다 IP 기반 규칙을 갱신해야 하는 복잡성이 해소되어 컨테이너화된 워크로드 보안 관리가 간소화됩니다.
- **[AWS Interconnect - last mile, AT&T와의 신규 파트너십 게이티드 프리뷰 발표](https://aws.amazon.com/about-aws/whats-new/2026/06/aws-announces-AWS-interconnect-last-mile-ATT-gated-preview/)** — AWS가 지사, 데이터 센터, 원격 거점을 AWS에 간편하게 연결할 수 있는 완전 관리형 연결 서비스인 AWS Interconnect - last mile을 AT&T와의 파트너십으로 게이티드 프리뷰에서 제공합니다. 고객은 선호하는 AWS 리전, 대역폭, Direct Connect Gateway를 선택하는 것만으로 프라이빗 고속 연결을 즉시 구성할 수 있어 네트워크 설정의 복잡성이 크게 줄어듭니다.

## 2026-07-01 · 전일 업데이트

- **[AWS CloudFormation 및 CDK 익스프레스 모드로 인프라 배포 속도 최대 4배 향상](https://aws.amazon.com/about-aws/whats-new/2026/06/aws-cloudformation-cdk/)** — AWS CloudFormation과 CDK의 익스프레스 모드는 트래픽 준비 상태 확인·리전 전파 등 확장된 안정화 대기 과정을 생략하고 리소스 구성 적용 시점에 스택 작업을 완료하여 배포 시간을 최대 4배 단축합니다. 개발 환경에서 빠른 반복 주기가 필요한 개발자와 AI 에이전트의 인프라 구축 속도를 크게 개선합니다.
- **[AWS Parallel Computing Service, Slurm 메이저 버전 인플레이스 업그레이드 지원](https://aws.amazon.com/about-aws/whats-new/2026/06/aws-parallel-computing-service-upgrade/)** — AWS Parallel Computing Service(PCS)가 기존 클러스터에 대한 관리형 인플레이스 Slurm 메이저 버전 업그레이드를 지원합니다. 실행 중인 작업을 중단하지 않고 최대 3개의 Slurm 메이저 버전을 한 번에 올릴 수 있으며, 컨트롤러·회계 데이터베이스·REST API 등 모든 관리형 Slurm 구성 요소의 업그레이드를 PCS가 처리합니다.
- **[AWS 리전 역량 데이터를 위한 오픈소스 솔루션 Capability Insights 출시](https://aws.amazon.com/about-aws/whats-new/2026/06/capability-insights-aws/)** — AWS가 리전별 역량 데이터를 사용자 소유의 Amazon VPC 내에 직접 배포할 수 있는 오픈소스 셀프 호스팅 대시보드 솔루션 Capability Insights를 출시했습니다. 데이터 레지던시 요구사항이 있는 조직이나 멀티 리전 아키텍처를 계획하는 팀이 자체 네트워크와 거버넌스 하에서 리전 역량 데이터를 관리할 수 있도록 설계되었습니다.
- **[AWS Security Hub CSPM, 31개 자동화 제어 항목을 포함한 AI 보안 모범 사례 표준 출시](https://aws.amazon.com/about-aws/whats-new/2026/06/aws-security-hub-cspm-ai-security/)** — AWS Security Hub CSPM이 Amazon Bedrock, Amazon Bedrock AgentCore, Amazon SageMaker 워크로드를 대상으로 네트워크 격리·암호화 등 주요 보안 영역을 자동 평가하는 31개 제어 항목으로 구성된 AI 보안 모범 사례 표준을 발표했습니다. 수동 평가나 커스텀 규칙 작성 없이 배포된 AI 리소스의 보안 구성을 지속적으로 검사할 수 있습니다.

## 2026-06-30 · 전일 업데이트

- **[Amazon MWAA Serverless, 공유 VPC 구성 지원 추가](https://aws.amazon.com/about-aws/whats-new/2026/06/amazon-mwaa-serverless-vpc/)** — Amazon MWAA Serverless가 AWS RAM을 통해 공유된 VPC 서브넷을 이제 지원합니다. 이로써 멀티 계정 랜딩 존 아키텍처에서 중앙 집중식으로 네트워킹을 관리하는 조직도 MWAA Serverless 워크플로를 공유 서브넷 위에서 오류 없이 생성할 수 있게 되었습니다.

## 2026-06-23 · 전일 업데이트

- **[AWS Network Firewall, 연결 안정성 향상을 위한 기본 드롭 액션 업데이트](https://aws.amazon.com/about-aws/whats-new/2026/06/aws-network-firewall-updates-default-drop-action)** — AWS Network Firewall의 신규 방화벽 정책 기본 상태 저장 액션이 '양방향 Application drop established'에서 '서버 방향 전용 Application drop established'로 변경되었습니다. 이로써 기존 기본값이 정상적인 서버→클라이언트 TCP 트래픽을 자동 차단하던 문제가 해소되어 연결 안정성이 개선됩니다.
