# AWS 내부 연결 {#connectivity-within-aws}

!!! info "사전 요구 사항"
    이 섹션은 [Amazon VPC](../foundation/vpc.md), [CIDR 계획](../foundation/cidr.md), [AWS Organizations](../foundation/organizations.md)에 대한 이해를 전제로 합니다. AWS 네트워킹 기초가 처음이라면 해당 항목을 먼저 검토하세요.

AWS 내에서 VPC와 서비스를 연결하는 것은 단일 서비스만으로 결정되는 경우가 거의 없습니다. AWS는 서로 다른 계층에서 동작하는 6가지 연결 서비스를 제공합니다. 단일 선언적 정책으로 30개 이상의 리전에 걸친 글로벌 토폴로지를 관리하는 AWS Cloud WAN부터, CIDR 조율 없이 IAM 기반 인증으로 서비스 간 HTTP/gRPC 통신을 처리하는 Amazon VPC Lattice, 특정 VPC 쌍 간에 비용 없이 동일 리전 내 데이터 전송을 제공하는 VPC Peering까지 다양합니다. 성숙한 AWS 네트워크는 이러한 서비스를 동시에 조합하여 각 서비스가 가장 큰 가치를 제공하는 계층에서 활용합니다. 즉, 네트워크 수준 연결(VPC 간 트래픽 라우팅 방식), 애플리케이션 수준 서비스 통신(서비스 간 디스커버리 및 통신 방식), 프라이빗 리소스 액세스(워크로드가 데이터베이스 등 특정 네트워크 리소스에 접근하는 방식)가 각각의 역할을 담당합니다.

![애플리케이션 및 리소스 연결(VPC Lattice, VPC Resources, PrivateLink)과 네트워크 연결(Cloud WAN, Transit Gateway, VPC Peering)을 보여주는 AWS 내부 연결 계층](../assets/connectivity/within-aws-layers.png)
/// caption
AWS 내부 연결 계층 — [Drawio 소스](../assets/connectivity/within-aws-layers.drawio)
///

가장 단순한 형태로는 두 VPC를 연결할 때 [VPC Peering](https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html) 연결을 사용할 수 있습니다. 직접적이고 저렴하며 지점 간 통신에 효과적입니다. VPC와 계정 수가 증가함에 따라 [AWS Transit Gateway](https://aws.amazon.com/transit-gateway/)를 활용한 허브 앤 스포크 모델이 리전 내 라우팅을 중앙 집중화하고 관리를 단순화합니다. 일관된 세분화 정책, 자동화된 어태치먼트 운영, 중앙 집중식 거버넌스가 필요한 경우 [AWS Cloud WAN](https://aws.amazon.com/cloud-wan/)이 단일 정책 기반 컨트롤 플레인으로 이를 통합합니다. 이는 단일 리전에서 운영하든 여러 리전에서 운영하든 동일하게 적용됩니다. AWS Cloud WAN의 네트워크 정책은 토폴로지를 선언적으로 정의하므로, VPC 추가, 세그먼트 격리 적용, 라우팅 관리가 개별 Transit Gateway에 대한 수동 구성이 아닌 정책 변경을 통해 이루어집니다.

애플리케이션 측면에서 [AWS PrivateLink](https://aws.amazon.com/privatelink/)는 AWS 서비스에 대한 프라이빗 액세스를 제공하고, ENI 기반 엔드포인트를 통해 자체 서비스를 다른 계정에 노출할 수 있게 합니다. 자체 워크로드 간 통신을 위해 [Amazon VPC Lattice](https://aws.amazon.com/vpc/lattice/)는 팀 간 네트워크 수준 조율 없이 HTTP, HTTPS, gRPC 서비스에 대한 서비스 디스커버리, IAM 기반 액세스 제어, 트래픽 관리를 처리하는 고수준 추상화를 제공합니다. 데이터베이스, 온프레미스 엔드포인트, 서드파티 TCP 서비스 등 특정 네트워크 리소스에 대한 프라이빗 액세스를 위해 [VPC Lattice VPC Resources](https://docs.aws.amazon.com/vpc-lattice/latest/ug/resource-configuration.html)는 동일한 서비스 네트워크 모델을 TCP 리소스까지 확장합니다.

대부분의 조직은 이러한 서비스 중 둘 이상을 동시에 사용합니다. 목표는 각 서비스가 가장 큰 가치를 제공하는 곳에 활용하는 것입니다. 이러한 서비스를 결합한 권장 아키텍처는 이 페이지 하단의 [연결 스택 구축](#building-your-connectivity-stack)을 참조하세요.

## AWS Cloud WAN을 활용한 정책 기반 네트워크 관리 {#policy-driven-network-management-with-aws-cloud-wan}

[AWS Cloud WAN](https://docs.aws.amazon.com/vpc/latest/cloudwan/what-is-cloudwan.html)을 사용하면 단일 선언적 정책을 통해 네트워크를 구축, 관리, 모니터링할 수 있습니다. 리전과 계정 전반에 걸쳐 개별 Transit Gateway, 피어링 연결, 라우팅 테이블을 각각 구성하는 대신, AWS Cloud WAN은 전체 네트워크 토폴로지를 JSON 정책 문서 하나로 중앙 집중화합니다. 네트워크 정책은 전체 토폴로지를 정의합니다. 즉, 어떤 리전이 참여하는지, 어태치먼트가 어떻게 세분화되어 네트워크에 자동으로 연결되는지, 세그먼트 간 트래픽이 어떻게 라우팅되는지를 모두 선언합니다. 정책 변경 사항은 버전 관리되며 변경 세트 프로세스를 통해 적용되고, 서비스가 기반 인프라의 구축 및 업데이트를 처리합니다.

**주요 기능**:

<div class="grid cards" markdown>

*   :material-file-code: **정책 기반 토폴로지**

    ---

    네트워크를 코드로 정의합니다. 세그먼트, 라우팅, 어태치먼트 규칙, 리전 간 연결이 모두 네트워크 정책에 선언됩니다.

*   :material-chart-pie: **세그먼트**

    ---

    어떤 VPC가 통신할 수 있는지를 제어하는 논리적 격리 경계입니다. 세그먼트 간 트래픽에는 명시적인 라우팅 규칙이 필요합니다.

*   :material-tag-check: **자동화된 어태치먼트 수락**

    ---

    어태치먼트(VPC, Direct Connect, Site-to-Site VPN, Connect, 또는 Transit Gateway 라우팅 테이블)가 어태치먼트 메타데이터(태그, 어태치먼트 유형, AWS 계정 멤버십, AWS 리전)를 기반으로 수동 승인 여부와 관계없이 올바른 세그먼트에 자동으로 연결됩니다.

*   :material-shield-check: **서비스 삽입**

    ---

    정책에서 검사 규칙을 정의하여 세그먼트 간 트래픽을 Inspection VPC를 통해 라우팅합니다.

*   :material-earth: **멀티 리전 및 단일 리전**

    ---

    AWS Cloud WAN은 여러 리전에 걸친 글로벌 네트워크와 정책 기반 관리 및 세분화가 주요 가치인 단일 리전 배포 모두에 적합합니다.

*   :material-routes: **라우팅 정책**

    ---

    멀티패스 환경에서의 트래픽 엔지니어링을 위한 경로 필터링, 경로 요약, BGP 속성 조작을 포함한 경로 전파에 대한 세밀한 제어가 가능합니다.

*   :material-ip-network: **듀얼 스택 지원**

    ---

    동일한 네트워크 정책에서 IPv4 및 IPv6 라우팅을 구성합니다.

*   :material-transit-connection-variant: **Transit Gateway 통합**

    ---

    기존 Transit Gateway를 AWS Cloud WAN과 피어링하여 점진적인 도입이 가능합니다.

</div>

### AWS Cloud WAN 모범 사례 {#aws-cloud-wan-best-practices}

#### 세그먼트를 환경이 아닌 라우팅 도메인으로 생각하세요 {#think-of-segments-as-routing-domains-not-environments}

세그먼트는 환경 이름이 아닌 신뢰 경계와 트래픽 흐름을 기준으로 설계하세요. 처음에는 "프로덕션"과 "개발" 세그먼트를 만들려는 경향이 있습니다. 이 방식도 작동하지만, 세분화가 계정 구조의 복사본으로 제한됩니다. 세그먼트는 라우팅 도메인입니다. 즉, 어떤 어태치먼트가 어떤 경로를 학습하는지, 검사 및 라우팅 정책이 어디에 적용되는지를 결정합니다. 환경별로 세그먼트를 가질 수 있지만, 실제로 필요한 라우팅 및 보안 경계에서 시작하세요.

이 방식으로 구성된 세그먼트의 예시:

| 세그먼트 | 그룹화 대상 | 별도 라우팅 도메인인 이유 |
| --- | --- | --- |
| `pci` | 프로덕션 및 스테이징 전반에 걸쳐 카드 소지자 데이터를 처리하는 VPC | 환경에 관계없이 세그먼트에 진입하거나 나가는 모든 트래픽에 대한 엄격한 검사 |
| `sharedservices` | DNS, 모니터링, ID 서비스 | 해당 세그먼트들을 서로 연결하지 않고 다른 여러 세그먼트에서 제어된 액세스 제공 |
| `hybrid` | 온프레미스로의 Direct Connect, VPN, Connect 어태치먼트 | 서비스 삽입을 통해 다른 세그먼트와의 트래픽이 Inspection VPC를 통과하도록 강제. 온프레미스에 대한 필터링, 경로 요약, 경로 선호도는 VPC 간 라우팅과 별도로 세그먼트 공유 또는 하이브리드 어태치먼트에 적용 |
| `external` | 서드파티 인터넷 보안 공급자로의 VPN 또는 Connect 터널 | 인터넷 바운드 트래픽은 온프레미스와 다른 신뢰 경계. 워크로드 세그먼트는 공급자 방향의 기본 경로를 학습하고, 공급자는 온프레미스 경로가 아닌 자신이 서비스하는 VPC의 반환 경로만 필요 |

하이브리드 또는 외부 어태치먼트를 VPC와 동일한 세그먼트에 배치하는 것은 흔한 지름길이지만, 네트워크가 성장하면서 문제가 발생합니다. 각 연결이 모든 VPC 프리픽스를 수신할 수 있어 경로 허용량을 소진하고, 해당 광고를 줄일 수 있는 단일 정책 경계가 없어집니다. 별도의 세그먼트에서는 세그먼트 공유와 라우팅 정책이 각 하이브리드 또는 외부 연결이 수신하는 프리픽스를 제어합니다. 리전 수가 적고 경로 수가 낮으며 경계별 정책이 없는 소규모 네트워크의 경우 단일 세그먼트도 합리적입니다. 분리하면 공유 구성 비용이 더 많이 듭니다.

#### AWS Organizations SCP로 어태치먼트 수락 자동화 {#automate-attachment-acceptance-with-aws-organizations-scps}

AWS Cloud WAN 어태치먼트 수락 정책은 어태치먼트의 메타데이터를 기반으로 어떤 어태치먼트가 어떤 세그먼트에 연결될 수 있는지를 결정하며, 주요 메타데이터는 태그입니다. 수동 승인 없이 대규모로 이를 작동시키는 핵심은 소스에서 해당 태그를 제어하는 것입니다.

[AWS Organizations Service Control Policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html)(SCP)를 사용하여 계정 전반에 걸쳐 리소스에 대한 태깅 요구 사항을 적용하세요. 특정 OU의 계정이 필요한 태그(예: `segment:production` 또는 `segment:sharedservices`)로 VPC를 생성하면, Cloud WAN이 자동으로 어태치먼트를 올바른 세그먼트에 수락합니다. 티켓도, 네트워킹 팀의 수동 검토도 필요 없습니다.

태그 거버넌스를 위한 SCP와 자동화된 수락을 위한 어태치먼트 정책의 이 조합은 어떤 트래픽이 어떤 세그먼트에 배치되는지에 대한 제어를 유지하면서 어태치먼트 온보딩의 병목 지점으로서의 네트워킹 팀을 제거합니다.

#### 민첩한 보안 적용을 위한 서비스 삽입 활용 {#use-service-insertion-for-agile-security-enforcement}

AWS Cloud WAN의 서비스 삽입 기능을 사용하면 [AWS Network Firewall](https://aws.amazon.com/network-firewall/) 또는 서드파티 어플라이언스를 실행하는 Inspection VPC를 통해 세그먼트 내부 또는 세그먼트 간 트래픽을 라우팅할 수 있습니다. 검사 규칙은 네트워크 정책에 정의되므로, 어떤 트래픽이 검사를 받는지 변경하거나 다른 Inspection VPC를 통해 라우팅하는 것이 여러 Transit Gateway에 걸친 수동 라우팅 업데이트가 아닌 정책 변경으로 처리됩니다. 네트워크 함수 그룹은 `send-to`만 사용하는 [Amazon VPC SSE connect](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-sse-attachment.html) 어태치먼트를 보유할 수도 있으며, 이는 SSE 공급자를 네트워크 함수로 만듭니다. [파트너 SSE 솔루션](remote-access.md#partner-sse-solutions)을 참조하세요.

이것이 중요한 이유는 보안 및 검사 요구 사항이 변경되기 때문입니다. 새로운 컴플라이언스 요구 사항으로 인해 이전에 직접 통신하던 두 세그먼트 간의 트래픽 검사가 의무화될 수 있으며, 다른 보안 메커니즘으로 보호되는 환경에서 검사를 제거하는 비용 최적화 전략을 적용할 수도 있습니다. 서비스 삽입을 사용하면 이는 영향을 받는 모든 리전과 세그먼트에 적용되는 정책 업데이트입니다.

#### 네트워크 경계에서 라우팅 정책 적용 {#apply-routing-policies-at-network-boundaries}

경로가 어태치먼트, 세그먼트 공유, 또는 코어 네트워크 엣지를 교차하는 지점에 AWS Cloud WAN [라우팅 정책](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-routing-policies.html)을 적용하세요. 각 경계에서 어떤 경로가 전파될 수 있는지, 요약되어야 하는지, 어떤 경로가 선호되어야 하는지를 정의하세요. 계층적 주소 계획은 정책을 보완합니다. 리전별로 연속적인 블록을 사용하면 모든 VPC 프리픽스 목록을 유지하지 않고도 하나의 규칙으로 의도를 표현할 수 있습니다.

| 목표 | 정책 패턴 | 확장 가능한 이유 |
| --- | --- | --- |
| 온프레미스에 광고되는 경로 제한 | 각 리전의 VPN, Direct Connect, 또는 Connect 어태치먼트에서 IPv4 및 IPv6 리전 블록을 별도로 매칭. 개별 프리픽스를 광고할 때는 캐치올 드롭 전에 허용하거나, 집계만 광고해야 할 때는 요약 | 리전 블록 및 주소 패밀리당 하나의 규칙이 모든 VPC 프리픽스 목록을 대체하고 전파를 의도한 경계로 제한 |
| 세그먼트 간 전파 제어 | 세그먼트 공유에서 경로 필터링. 공유 정책은 어태치먼트 정책 이후에 실행됨. VPC 어태치먼트에서 로컬로 유지되어야 하는 `100.64.0.0/10`과 같은 보조 범위에 대해 인바운드 드롭 규칙 사용 | 공유가 두 세그먼트의 모든 어태치먼트에 대한 단일 경계가 되는 반면, 로컬 또는 겹치는 보조 범위는 코어 네트워크 밖에 유지 |
| 리전 이그레스 전파 제어 | 어태치먼트, 세그먼트 공유, 코어 네트워크 엣지 경계를 교차하는 기본 경로 필터링. 트래픽을 검사를 통해 스티어링하려면 라우팅 정책이 아닌 서비스 삽입 사용 | 워크로드 리전은 의도된 이그레스 기본값만 학습하고, 경로 전파는 검사 경로와 별도로 유지 |
| 여러 하이브리드 연결에서 경로 선택 | BGP 지원 어태치먼트에서 로컬 선호도, MED, 또는 AS 경로 설정 | 정책이 별도의 라우팅 어플라이언스 없이 액티브/액티브 또는 액티브/스탠바이 라우팅을 표현 |

!!! note "고려 사항"

    * VPC 어태치먼트는 인바운드 허용 및 드롭 작업만 지원합니다. 인그레스에서 VPC 경로에 BGP 커뮤니티 태그를 지정하거나, 요약하거나, BGP 속성을 변경할 수 없습니다. 대신 주소 계획의 연속적인 프리픽스로 출처를 분류하세요.
    * BGP 커뮤니티는 Site-to-Site VPN, Connect, Direct Connect 어태치먼트에서 작동합니다. Transit Gateway 라우팅 테이블 어태치먼트는 BGP 커뮤니티를 지원하지 않습니다.
    * 정책의 커뮤니티 ASN은 코어 네트워크 ASN 범위와 겹칠 수 없으며, 온프레미스 라우터는 코어 네트워크가 사용하는 ASN을 포함하는 커뮤니티를 광고할 수 없습니다([ASN 제약 조건](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-routing-policies.html#cloudwan-routing-policies-considerations-bgp-asn-constraints)).
    * Direct Connect를 통해서는 표준 커뮤니티만 Cloud WAN에 도달하며, 두 위치가 동일한 프리픽스를 광고할 때는 최적 경로의 커뮤니티만 유지됩니다([제한 사항](https://docs.aws.amazon.com/directconnect/latest/UserGuide/direct-connect-cloud-wan.html#bgp-community-support-cloudwan)).
    * 요약은 BGP 지원 어태치먼트에서 아웃바운드로만 작동하며 MED, 로컬 선호도, AS 경로, 커뮤니티를 초기화합니다. 생성된 요약에 대한 경로 선호도는 별도로 계획하세요.
    * 허용 및 드롭은 평가를 종료하지만, 요약 및 설정 작업은 그렇지 않습니다. 터미널 작업 전에 수정 사항을 순서대로 배치하고, 각 정책이 지원하는 규칙 수가 제한되어 있으므로 리전별로 집계하세요.
    * 라우팅 정책은 네트워크 함수 그룹에 적용되지 않습니다. 검사에는 서비스 삽입을 사용하세요. 라우팅 정보 API는 정책이 적용되기 전에 학습된 경로와 광고된 경로 및 BGP 속성을 노출하므로, 수신 피어에서 최종 광고를 확인하세요.

#### 처음부터 IPv6 계획 수립 {#plan-ipv6-from-the-start}

AWS Cloud WAN은 듀얼 스택 라우팅을 지원합니다. 오늘날 모든 워크로드가 IPv6를 사용하지 않더라도 처음부터 네트워크 정책에서 IPv4와 함께 IPv6를 구성하세요. 기존 네트워크 정책에 IPv6를 나중에 추가하는 것은 처음부터 포함하는 것보다 더 많은 중단을 초래하며, AWS 서비스 전반에 걸쳐 IPv6 도입이 가속화되고 있습니다.

#### 네트워크 정책을 코드로 취급하세요 {#treat-the-network-policy-as-code}

AWS Cloud WAN 콘솔은 정책 버전 관리와 변경 세트를 제공하며, 이는 좋은 출발점입니다. 프로덕션 네트워크의 경우 더 나아가세요. 네트워크 정책 문서를 Git 리포지토리에 저장하고, 제안된 변경 사항에 풀 리퀘스트를 사용하며, 적용 전에 유효성 검사를 실행하세요. AWS Cloud WAN은 변경 사항이 승인되고 적용되면 글로벌 네트워크를 구축하므로, 검토 프로세스가 제어 게이트입니다.

IaC(Infrastructure as Code)로 정책을 배포하세요. 그러나 모든 IaC 프레임워크의 코어 네트워크 리소스는 한 단계에서 정책 버전을 생성하고 실행하므로, 변경이 적용되기 전에 변경 세트나 [정책 드라이 런](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-policy-dry-run.html)을 표시하지 않습니다. 파이프라인에 두 검토를 모두 추가하세요.

1. [Network Manager API](https://docs.aws.amazon.com/networkmanager/latest/APIReference/API_PutCoreNetworkPolicy.html)를 통해 제안된 문서에서 정책 버전을 실행하지 않고 생성합니다. 라이브 네트워크는 변경되지 않습니다. 코어 네트워크를 공유하는 계정은 AWS RAM을 통해 드라이 런을 실행할 수 없으므로, 코어 네트워크 소유자의 계정에서 실행하세요.
2. 버전의 변경 세트(변경되는 리전, 세그먼트, 어태치먼트 연결)를 읽은 다음, 드라이 런을 실행하여 각 세그먼트 및 엣지 위치에서 추가, 제거 또는 업데이트되는 경로를 확인합니다.
3. 변경 세트와 드라이 런 결과를 풀 리퀘스트에 첨부합니다. 제거된 경로, 블랙홀 경로, 겹치는 경로, 드라이 런이 예측할 수 없는 결과의 경로에 대해 검토를 위해 중단합니다.
4. 승인 후 결과가 오래되지 않았는지 확인하고, IaC 도구로 동일한 문서를 적용한 다음, [GetNetworkRoutes](https://docs.aws.amazon.com/networkmanager/latest/APIReference/API_GetNetworkRoutes.html) API로 적용 전후의 경로를 비교합니다.

드라이 런은 권고 사항입니다. 경로를 예측하지만, 보안 그룹, 네트워크 ACL, 또는 방화벽이 트래픽을 허용하는지는 예측하지 않습니다. 버전이 적용되면 다른 버전들이 오래되므로, 한 번에 하나의 정책 변경만 진행하세요. 어태치먼트가 생성되거나 삭제되거나 광고하는 경로가 변경되면 결과도 [오래됩니다](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-policy-dry-run.html#cloudwan-policy-dry-run-states). 이러한 변경 사항과 어태치먼트의 라우팅 정책 레이블 변경은 정책 버전을 거치지 않으므로, 변경 세트나 드라이 런에 표시되지 않습니다. 어태치먼트 수락 및 IAM을 통해 제어하고, GetNetworkRoutes API로 효과를 확인하세요.

드라이 런은 [지원되지 않는 구성](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-policy-dry-run.html#cloudwan-policy-dry-run-unsupported)이 있는 코어 네트워크에서는 실행할 수 없습니다. 1:1 NAT, 엣지 위치 쌍의 라우팅 정책, 연결된 Route 53 Global Resolver, 또는 일부 어태치먼트 유형이 해당됩니다. 비프로덕션 코어 네트워크에서 해당 변경 사항을 테스트하고 단계적으로 롤아웃하세요.

이 접근 방식은 감사 추적, 동료 검토, 버전 제어를 통한 롤백 기능, 그리고 프로덕션에 적용하기 전에 비프로덕션 네트워크에서 정책 변경을 테스트하는 기능을 제공합니다. 또한 정책 자체가 문서이므로 네트워크 토폴로지가 정의에 의해 문서화됩니다.

#### 처음부터 Cloud WAN Flow Logs 활성화 {#enable-cloud-wan-flow-logs-from-day-one}

코어 네트워크를 배포할 때 [Cloud WAN Flow Logs](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cwan-flow-logs.html)를 활성화하여 세그먼트와 리전 전반의 트래픽에 대한 중앙 집중식 뷰를 확보하세요. 첫 번째 플로우 로그를 생성하면 코어 네트워크가 업데이트 상태로 전환되므로, 라이브 네트워크보다 배포 시에 더 쉽습니다. 각 플로우는 코어 네트워크에 진입하는 지점과 나가는 지점에서 기록되므로, 바이트를 합산하기 전에 `flow-direction`으로 필터링하세요. 터널리스 Connect 및 Transit Gateway 라우팅 테이블 어태치먼트는 기록되지 않습니다. 해당 플로우는 기반 VPC 어태치먼트 또는 피어링에 표시됩니다.

#### 필요한 리전 쌍으로 멀티패스 복원력 범위 제한 {#scope-multipath-resilience-to-the-region-pairs-that-need-it}

Cloud WAN에서 [멀티패스 복원력](../foundation/regions-azs.md#cross-region-traffic-on-the-aws-backbone)은 리전 쌍별로 작동합니다. 쌍을 커버하면 세그먼트나 애플리케이션에 관계없이 해당 두 리전의 코어 네트워크 엣지 간의 모든 트래픽이 복제되며, 데이터 처리 및 리전 간 데이터 전송 외에도 두 리전 간에 전송된 데이터에 대해 GB당 요금이 추가됩니다([Cloud WAN 요금](https://aws.amazon.com/cloud-wan/pricing/)). 손실에 민감한 트래픽이 해당 리전 간의 다른 모든 트래픽에 대한 비용을 정당화할 때 쌍을 커버하세요. 일부 워크로드만 필요한 경우 쌍을 커버하지 않고 해당 VPC 간에 멀티패스 복원력이 있는 [리전 간 VPC 피어링 연결](#use-peering-for-specific-justified-connections-not-as-a-backbone)을 사용하세요.

커버된 쌍을 명시적으로 지정하세요. 그렇지 않으면 커버리지가 지원되는 리전에 있는 엣지 위치를 따르므로, 엣지 위치를 추가하거나 리전이 지원을 받으면 누군가가 결정하지 않아도 복제되고 청구되는 트래픽이 변경됩니다. 명시적 쌍을 사용하면 커버리지의 모든 변경이 검토하는 정책 버전을 통해 이루어집니다. 구문은 [코어 네트워크 정책에서 멀티패스 복원력 활성화](https://docs.aws.amazon.com/network-manager/latest/cloudwan/enable-multipath-resilience-cloudwan.html)를 참조하세요. [AWS Cloud WAN 블루프린트](https://github.com/aws-samples/aws-cloud-wan-blueprints/blob/main/policy/1-core_network_version_configuration.md#multipath-resilience)는 완전한 코어 네트워크 정책에서 이를 보여줍니다.

복제는 코어 네트워크 엣지에서 시작하고 끝나며, AWS는 리전 간 VPC 간 트래픽에 대해 이를 문서화합니다. Site-to-Site VPN, Connect, 또는 Direct Connect를 통한 온프레미스 경로는 [SLA](https://aws.amazon.com/vpc/features/vpc-multipath-resilience/sla/) 범위 밖이므로, [자체적으로 복원력을 설계](hybrid-multicloud.md#design-resiliency-across-locations-and-devices)하세요.

### AWS Cloud WAN 사용 시기 {#when-to-use-aws-cloud-wan}

AWS Cloud WAN은 AWS에서 새로운 멀티 계정 네트워크를 구축할 때 자연스럽게 적합합니다. 네트워크 정책이 전체 토폴로지를 선언적으로 정의하므로, 성장하면서 개별 Transit Gateway와 피어링 연결을 연결하는 운영 오버헤드를 피할 수 있습니다. 이는 하나의 리전에서 시작하든 여러 리전에서 시작하든 적용됩니다.

Transit Gateway가 있는 기존 환경의 경우 다음과 같은 상황에서 AWS Cloud WAN으로 이전을 고려하세요.

* 네트워크 전반에 일관되게 적용되는 중앙 집중식 세분화 정책이 필요하고, 개별 Transit Gateway 라우팅 테이블 관리가 오류가 발생하기 쉬워진 경우.
* 조직이 수십 또는 수백 개의 계정으로 확장되고 수동 경로 관리가 팀의 속도를 저하시키는 경우.
* 어태치먼트 온보딩의 병목 지점으로서의 네트워킹 팀을 제거하기 위해 정책 기반 어태치먼트 수락을 원하는 경우.
* 여러 리전에서 Transit Gateway를 운영하고 리전 간 라우팅 관리가 복잡해진 경우.

#### Transit Gateway에서 마이그레이션 {#migrating-from-transit-gateway}

AWS Cloud WAN은 Transit Gateway 피어링 어태치먼트를 통해 기존 Transit Gateway 배포와 직접 통합됩니다. 이를 통해 점진적인 마이그레이션이 가능합니다.

1. 기존 Transit Gateway와 함께 AWS Cloud WAN 코어 네트워크를 생성합니다.
2. Transit Gateway를 코어 네트워크 어태치먼트로 AWS Cloud WAN에 피어링합니다. 피어링 어태치먼트를 통해 TGW 라우팅 테이블 어태치먼트를 사용하여 Transit Gateway 라우팅 테이블을 세그먼트로 확장함으로써 세분화를 생성할 수 있습니다.
3. 네트워크에 검사가 필요한 경우 동일한 방화벽 솔루션을 가리키는 Inspection VPC를 AWS Cloud WAN에 연결합니다. 서비스 삽입 규칙이 적용되면 *로컬 Transit Gateway 트래픽*은 기존 Inspection VPC 또는 [네트워크 함수 어태치먼트](#attach-inspection-using-a-network-function-attachment)에 유지되고, 다른 트래픽은 새 Inspection VPC를 통해 이동합니다. Transit Gateway가 Network Firewall 네트워크 함수 어태치먼트를 사용하는 경우 동일한 구성으로 새 방화벽이 필요합니다.
4. VPC 어태치먼트를 Transit Gateway에서 AWS Cloud WAN으로 점진적으로 이동합니다. 코어 네트워크 어태치먼트를 생성하고, 트래픽을 새 코어 네트워크 어태치먼트로 전환한 다음, 트래픽을 검증하면 Transit Gateway 어태치먼트를 제거할 수 있습니다. 어태치먼트가 [Transit Gateway 1:1 NAT](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-nat.html)를 사용하는 경우 트래픽을 전환하기 전에 해당 규칙을 [Cloud WAN 1:1 NAT](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-nat.html) 규칙으로 재생성하세요. Cloud WAN은 Transit Gateway 라우팅 테이블 어태치먼트에서 NAT를 지원하지 않습니다.
5. Transit Gateway가 비어지면 서비스를 종료합니다.

이 접근 방식은 중단적인 일회성 마이그레이션을 피하고 비중요 워크로드로 먼저 새 네트워크 동작을 검증할 수 있게 합니다. 작동 중인 Transit Gateway 설정에서 마이그레이션할 긴급성은 없습니다. AWS Cloud WAN은 기존 Transit Gateway와 피어링하므로 자신의 속도에 맞게 도입할 수 있습니다.

!!! note "마이그레이션 중 멀티패스 복원력"

    Cloud WAN과 피어링하는 Transit Gateway는 단일 리전에 있으며, 멀티패스 복원력은 [리전 간 피어링 어태치먼트](https://docs.aws.amazon.com/vpc/latest/tgw/enable-multipath-resilience-tgw.html)에만 적용되므로 해당 피어링은 이를 지원하지 않습니다. AWS는 리전 간 VPC 간 트래픽에 대해 Cloud WAN에서 복제를 문서화하며, 피어링을 통해 코어 네트워크에 진입하는 플로우가 이를 받는지는 명시하지 않습니다. 예방 조치로, 양쪽 VPC가 동일한 웨이브에서 Cloud WAN으로 이동할 때까지 손실에 민감한 플로우를 멀티패스 복원력이 있는 Transit Gateway 리전 간 피어링에 유지하고, 웨이브가 시작되기 전에 코어 네트워크 정책에서 해당 리전 쌍을 커버하세요.

### AWS Cloud WAN과 다른 네트워킹 서비스 결합 {#combining-aws-cloud-wan-with-other-networking-services}

| 조합 | AWS Cloud WAN이 처리하는 것 | 다른 서비스가 처리하는 것 |
| --- | --- | --- |
| **AWS Cloud WAN + VPC Lattice** | 네트워크 백본 및 세분화 | IAM 기반 인증 정책을 사용한 서비스 간(HTTP/HTTPS/gRPC) 통신 |
| **AWS Cloud WAN + VPC Resources** | 네트워크 백본 및 세분화 | 소비자와 공급자 VPC 간의 네트워크 수준 라우팅 없이 특정 리소스(데이터베이스, 온프레미스 엔드포인트)에 대한 프라이빗 TCP 액세스 |
| **AWS Cloud WAN + PrivateLink** | VPC 간 라우팅 | AWS 서비스(게이트웨이/인터페이스 엔드포인트)에 대한 프라이빗 액세스 |
| **AWS Cloud WAN + Transit Gateway** | 글로벌 정책 기반 네트워크(마이그레이션 중에는 둘 다 나란히 실행) | 아직 마이그레이션되지 않은 VPC를 위한 리전 허브 앤 스포크 라우팅 |
| **AWS Cloud WAN + VPC Peering** | 기본 네트워크 백본 | 특정 VPC 쌍을 위한 직접적인 저지연, 고처리량 연결(예: 데이터베이스 복제) |
| **AWS Cloud WAN + Route 53 Global Resolver** | DNS 액세스 소스 역할을 하는 프라이빗 경로 및 세그먼트 | 하이브리드 및 지사 클라이언트를 위한 DNS 확인. [DNS 아키텍처](../foundation/dns.md#global-resolver-for-clients-outside-vpcs) 참조 |

!!! note "Global Resolver에는 정책 버전 2026.10이 필요합니다"

    Global Resolver의 최근접 리전 라우팅에는 코어 네트워크 [정책 버전](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-policies-json.html#cloudwan-version-json) 2026.10 이상이 필요합니다. 해당 버전은 동등한 리전 간 경로 간의 동점을 기본 MED로 해결하므로, 라우팅 선호도 없이는 업데이트가 적용될 때 해당 목적지로의 트래픽이 한 번 리전을 전환할 수 있습니다. 업데이트 전에 엣지 위치 라우팅 정책으로 선호도를 설정하세요. 드라이 런은 해당 라우팅 정책과 연결된 Global Resolver를 모두 지원하지 않으므로, 먼저 비프로덕션 코어 네트워크에서 업데이트를 테스트하세요.

### 문서 {#documentation}

<div class="grid cards" markdown>

*   :material-file-document: **AWS Cloud WAN 문서**

    ---

    네트워크 정책, 세그먼트, 어태치먼트, 서비스 삽입, 라우팅 정책, 요금을 포함한 완전한 서비스 문서입니다.

    [:octicons-arrow-right-24: 문서](https://docs.aws.amazon.com/vpc/latest/cloudwan/what-is-cloudwan.html)

*   :material-file-document-multiple: **Amazon VPC SSE connect 문서**

    ---

    SSE connect가 공급자와 피어링하는 방법, 계정 연결, 라우팅, 모니터링, 할당량, Transit Gateway 및 Cloud WAN 어태치먼트 페이지입니다.

    [:octicons-arrow-right-24: 사용 설명서](https://docs.aws.amazon.com/network-manager/latest/sse-connect/what-is-sse-connect.html) / [어태치먼트 및 라우팅](https://docs.aws.amazon.com/network-manager/latest/sse-connect/sse-connect-attachments-routing.html) / [Transit Gateway 어태치먼트](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-sse-connect.html) / [Cloud WAN 어태치먼트](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-sse-attachment.html)

*   :material-github: **AWS Cloud WAN 블루프린트**

    ---

    일반적인 AWS Cloud WAN 배포 패턴을 위한 참조 아키텍처 및 IaC 템플릿입니다.

    [:octicons-arrow-right-24: GitHub 리포지토리](https://github.com/aws-samples/aws-cloud-wan-blueprints)

*   :material-school: **AWS Cloud WAN 워크숍**

    ---

    AWS Cloud WAN 네트워크를 구축하고 구성하는 실습 워크숍입니다.

    [:octicons-arrow-right-24: 워크숍](https://catalog.workshops.aws/cloudwan/en-US)

*   :material-post: **AWS Cloud WAN 블로그 게시물**

    ---

    AWS Networking & Content Delivery 블로그의 아키텍처 안내, 기능 발표, 구현 가이드입니다.

    [:octicons-arrow-right-24: 블로그 게시물](https://aws.amazon.com/blogs/networking-and-content-delivery/category/networking-content-delivery/aws-cloud-wan/)

*   :material-domain: **고객 성공 사례**

    ---

    조직이 AWS Cloud WAN을 사용하여 글로벌 네트워크를 단순화하고 확장하는 방법입니다.

    [:octicons-arrow-right-24: 사례 연구](https://aws.amazon.com/solutions/case-studies/browse-customer-success-stories/?ams%23interactive-card-vertical%23pattern-data-524264962.search=Cloud%20WAN)

*   :material-file-document: **AWS Cloud WAN 멀티패스 복원력**

    ---

    코어 네트워크 정책의 `multipath-resilience` 블록, 엣지 세트, 정책 버전별 커버리지 확인 방법입니다.

    [:octicons-arrow-right-24: 문서](https://docs.aws.amazon.com/network-manager/latest/cloudwan/enable-multipath-resilience-cloudwan.html)

</div>

## Amazon VPC Lattice를 활용한 애플리케이션 계층 서비스 통신 {#application-layer-service-communication-with-amazon-vpc-lattice}

[Amazon VPC Lattice](https://docs.aws.amazon.com/vpc-lattice/latest/ug/what-is-vpc-lattice.html)는 애플리케이션 계층에서 동작하며, 기반 네트워크 배관을 직접 관리하지 않아도 서비스 간 통신을 처리합니다. VPC Lattice는 VPC 경계를 추상화하여, 관리형 애플리케이션 네트워킹 계층을 통해 VPC와 계정 간에 서비스가 통신할 수 있도록 합니다. 이는 네트워크 토폴로지와 독립적으로 동작합니다.

이 섹션은 VPC Lattice **서비스**, 즉 팀이 구축하고 서로에게 노출하는 HTTP, HTTPS, gRPC 워크로드에 초점을 맞춥니다. 데이터베이스, 온프레미스 엔드포인트, 서드파티 TCP 서비스와 같은 네트워크 리소스에 대한 프라이빗 액세스는 이어지는 [VPC 리소스](#private-resource-access-with-vpc-lattice-vpc-resources) 섹션을 참조하세요. 두 기능 모두 VPC Lattice의 일부이며 동일한 서비스 네트워크 구성을 공유하므로, 필요에 따라 함께 사용할 수 있습니다.

**주요 기능**:

<div class="grid cards" markdown>

*   :material-swap-horizontal: **서비스 네트워크**

    ---

    연결된 서비스와 VPC 간의 통신을 가능하게 하는 논리적 그룹입니다. 서비스 네트워크 내의 애플리케이션은 서로를 검색하고 통신할 수 있습니다.

*   :material-shield-lock: **IAM 인증 정책**

    ---

    서비스 수준의 ID 기반 액세스 제어입니다. 네트워크 토폴로지에 관계없이 어떤 주체(IAM 역할, 계정, 조직)가 어떤 서비스를 호출할 수 있는지 정의합니다.

*   :material-scale-balance: **트래픽 관리**

    ---

    카나리 배포, 블루/그린 릴리스, 컴퓨팅 유형(EC2, ECS, EKS, Lambda, ALB) 간 점진적 마이그레이션을 위한 대상 그룹 간 가중치 기반 라우팅입니다.

*   :material-account-multiple: **계정 간 공유**

    ---

    AWS RAM을 통해 특정 계정 또는 전체 조직과 VPC Lattice 서비스 네트워크 또는 서비스를 공유합니다. 계정 간 CIDR 조율이 필요하지 않습니다.

*   :material-protocol: **HTTP, HTTPS, gRPC**

    ---

    HTTP, HTTPS, gRPC 서비스를 위한 리스너입니다. 서비스는 프로토콜, 포트, 라우팅 규칙을 정의하고 VPC Lattice가 연결을 처리합니다. 데이터베이스와 같은 TCP 전용 워크로드에는 [VPC 리소스](#private-resource-access-with-vpc-lattice-vpc-resources)를 사용하세요.

*   :material-ip-network: **듀얼 스택 지원**

    ---

    서비스 및 대상 그룹에 대한 IPv4, IPv6, 듀얼 스택 구성을 지원합니다.

</div>

### VPC Lattice가 네트워크 연결을 보완하는 방식 {#how-vpc-lattice-complements-network-connectivity}

VPC Lattice는 AWS Cloud WAN이나 Transit Gateway를 대체하지 않습니다. 서로 다른 계층에서 동작합니다. 네트워크 연결은 VPC 간 IP 수준 라우팅을 처리하고, VPC Lattice는 기존 네트워크 연결과 병행하여, 심지어 네트워크 연결 없이도 애플리케이션 수준의 서비스 통신을 처리합니다.

VPC Lattice를 사용하면 서로 다른 VPC의 서비스가 해당 VPC 간 네트워크 수준 연결 없이도 통신할 수 있습니다. VPC Lattice는 데이터 플레인을 투명하게 관리합니다. 이를 통해 서비스 통신 아키텍처를 네트워크 토폴로지로부터 분리할 수 있습니다.

### VPC Lattice 모범 사례 {#vpc-lattice-best-practices}

#### 각 소비자 VPC를 단일 서비스 네트워크에 연결 {#associate-each-consumer-vpc-with-a-single-service-network}

VPC는 서비스 네트워크 VPC 연결을 통해 한 번에 하나의 서비스 네트워크와 연결할 수 있으며, 이를 통해 VPC Lattice 데이터 플레인이 소비자 VPC 내부에 직접 배치됩니다. 이것이 VPC에 권장되는 소비 모델입니다. 해당 VPC가 VPC Lattice를 통해 소비하는 모든 것에 대한 단일하고 잘 알려진 진입점을 제공합니다.

대안인 서비스 네트워크 VPC 엔드포인트를 사용하여 동일한 VPC에서 추가 서비스 네트워크에 접근하는 방식은 소비 모델을 분산시킵니다. 동일한 VPC의 서로 다른 서비스가 서로 다른 구성을 통해 VPC Lattice에 접근하게 되어, 액세스 로그 상관 관계 파악이 어려워지고, 보안 그룹 및 인증 정책 추론이 복잡해지며, 문제 해결이 느려집니다. 단일 연결 모델은 해당 VPC에서 VPC Lattice로 향하는 모든 요청이 한 곳을 통해 흐르도록 하여, 관측성(일관된 액세스 로그 세트), 인증 정책 귀속(하나의 서비스 네트워크 정책 적용), 그리고 Day-2 운영을 단순화합니다.

특별한 이유가 없는 한 이를 기본값으로 유지하세요. 예외적인 경우도 존재합니다. 예를 들어 평소에는 소비하지 않는 서비스 네트워크에 단기간 액세스가 필요한 공유 툴링 VPC가 그 예입니다. 이러한 경우는 패턴이 아닌 예외로 취급하세요.

#### 환경이나 소비자가 아닌 비즈니스 도메인을 기준으로 서비스 네트워크 구성 {#size-service-networks-around-business-domains-not-environments-or-consumers}

소비자 VPC가 단일 서비스 네트워크와 연결하는 것이 권장 사항이므로, 서비스 네트워크를 어떻게 구분하느냐에 따라 각 소비자가 볼 수 있는 것이 직접적으로 결정됩니다. `production`이나 `staging` 같은 환경 이름이나 계정, VPC 같은 인프라 경계가 아닌, **비즈니스 도메인**(예: `payments`, `inventory`, `identity`)에 맞춰 관련 기능을 서비스 네트워크로 그룹화하세요.

중요한 유연성 포인트: VPC Lattice **서비스 또는 리소스 구성은 둘 이상의 서비스 네트워크와 연결할 수 있습니다**. 서로 다른 소비자 그룹에 노출하기 위해 서비스를 복제할 필요가 없으며, 일부 소비자가 두 도메인 모두 필요하다는 이유만으로 관련 없는 도메인을 하나의 서비스 네트워크로 통합할 필요도 없습니다. 각 서비스 또는 리소스를 한 번 게시한 다음, 해당 서비스에 접근해야 하는 소비자 그룹을 나타내는 서비스 네트워크와 연결하세요.

피해야 할 두 가지 안티패턴:

* **모든 것을 위한 단일 조직 전체 서비스 네트워크**. 모든 서비스와 리소스가 하나의 인증 정책, 하나의 액세스 로그 세트, 하나의 장애 도메인 뒤에 놓이게 됩니다. 소유권이 불분명해지고 잘못된 구성이 넓은 장애 반경을 가집니다.
* **소비자 VPC별 또는 소비 애플리케이션별 서비스 네트워크**. 이는 연결 모델을 역전시킵니다. 모든 공급자가 소비자별로 전용 서비스 네트워크를 게시하면, 소비자는 여러 공급자에 동시에 접근할 수 없습니다. 예외는 서비스 네트워크가 **소비자 자신의 계정**에 있는 경우로, 여러 공급자로부터 공유된 리소스를 소비자가 소유하는 단일 연결 뒤에 집계하는 경우입니다.

#### 처음부터 인증 정책 활성화 {#enable-auth-policies-from-day-one}

VPC Lattice 인증 정책은 서비스 수준에서 IAM 기반 액세스 제어를 제공합니다. 어떤 VPC가 어떤 VPC와 통신할 수 있는지 제어하기 위해 보안 그룹과 NACL을 관리하는 대신, 어떤 주체(IAM 역할, 계정, 조직)가 어떤 서비스를 호출할 수 있는지 지정하는 정책을 정의합니다. 이는 실행 위치에 관계없이 적용됩니다.

완전한 제로 트러스트 보안 태세를 위해서는 소비자 애플리케이션이 AWS SigV4(또는 SigV4A)로 요청에 서명해야 하며, 이를 기존 코드베이스 전반에 걸쳐 롤아웃하는 데는 시간이 걸립니다. 기다릴 필요는 없습니다. 인증 정책은 주체 ID와 함께 요청 속성(소스 VPC, HTTP 메서드, 경로, 헤더)에 대한 조건을 지원하므로, 요청이 이미 전달하는 정보를 사용하여 첫날부터 정책을 활성화한 다음, 소비자가 서명을 채택함에 따라 주체 기반 조건으로 강화할 수 있습니다. 이를 통해 애플리케이션 변경을 기다리지 않고도 즉시 액세스 로그, 명시적 허용/거부 결정, 작동하는 컨트롤 플레인을 확보할 수 있습니다.

정책 없이 배포된 서비스에 인증 정책을 소급 적용하는 것은 처음부터 허용적인 정책으로 시작하는 것보다 어렵습니다. 소비자가 이미 개방된 액세스에 의존하고 있을 수 있으며, 나중에 제한을 추가하려면 모든 소비 팀과 조율이 필요합니다.

#### 안전한 배포를 위한 가중치 기반 라우팅 사용 {#use-weighted-routing-for-safe-deployments}

VPC Lattice 서비스는 대상 그룹에 대한 가중치 기반 라우팅을 지원하여, 서비스 버전 간 또는 컴퓨팅 유형 간에 트래픽을 점진적으로 전환할 수 있습니다. 이는 다음과 같은 경우에 유용합니다:

* 카나리 배포: 새 버전으로 트래픽의 5%를 전송하고, 모니터링한 후 점진적으로 증가시킵니다.
* 컴퓨팅 마이그레이션: 한 번에 전환하지 않고 EC2에서 ECS 또는 Lambda로 트래픽을 점진적으로 전환합니다.
* 인플레이스 업그레이드: 이전 버전과 새 버전을 나란히 실행하면서 신뢰도가 높아짐에 따라 트래픽을 전환합니다.

가중치 기반 라우팅은 대상 유형에 관계없이 작동하므로, 동일한 서비스 내에서 EC2 인스턴스, ECS 태스크, EKS 파드, Lambda 함수의 혼합으로 라우팅할 수 있습니다.

#### 처음부터 다중 계정을 고려한 서비스 네트워크 설계 {#design-service-networks-for-multi-account-from-the-start}

개별 계정이 아닌 조직 단위(OU) 수준에서 AWS RAM을 통해 서비스 네트워크를 공유하세요. 이렇게 하면 OU에 새 계정이 추가될 때 자동으로 확장됩니다. 서비스 소유자는 자신의 서비스와 인증 정책에 대한 제어권을 유지하고, 소비 계정은 공유된 서비스 네트워크에 VPC를 연결합니다.

이 모델을 통해 플랫폼 팀은 조직 전체의 애플리케이션 팀이 네트워크 수준 조율 없이 소비할 수 있는 공유 서비스 네트워크를 생성할 수 있습니다.

#### 각 리전을 셀로 유지하고 리전 간 액세스는 예외로 처리 {#keep-each-region-a-cell-and-treat-cross-region-access-as-an-exception}

Amazon VPC Lattice 서비스 네트워크는 리전 구성이므로, 한 리전의 클라이언트는 다른 리전의 서비스 네트워크에 VPC를 연결할 수 없습니다. 각 리전을 셀로 설계하세요. 소비자 또는 공급자가 있는 모든 리전에서 서비스 네트워크, 리소스 게이트웨이, 인증 정책을 복제하고, 각 VPC를 자신의 리전에 있는 서비스 네트워크와 연결하세요. 리전별 서비스 네트워크는 장애 도메인, 인증 정책, 액세스 로그를 하나의 리전 내에 유지하며, 리전 간 종속성이 데이터 경로에 숨겨지지 않고 가시적으로 유지됩니다.

Amazon Route 53 지연 시간 또는 장애 조치 레코드를 사용하여 클라이언트를 올바른 리전으로 라우팅하고, 복구 목표가 요구하는 경우 Amazon Application Recovery Controller를 사용하세요. 액티브-액티브 설계의 정상 상태 경로에서 리전 간 호출을 제외하여, 다른 리전이 장애 상태일 때 한 리전이 자체 소비자를 서비스할 수 있도록 하세요. 인터페이스 엔드포인트는 가용 영역 간에 장애 조치되며 리전 간에는 장애 조치되지 않으므로, 리전 장애 조치는 DNS에서 구축해야 합니다.

한 리전의 클라이언트가 다른 리전의 서비스에 접근해야 하는 경우, 이를 문서화된 예외로 취급하세요. 두 가지 패턴이 적합합니다:

| 패턴 | 작동 방식 | 선택 시기 |
| --- | --- | --- |
| **VPC 리소스로서의 리전 간 PrivateLink** | 공급자는 서비스 자체를 대상으로 하는 Network Load Balancer 뒤에 [리전 간 액세스](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-share-your-services.html#endpoint-service-cross-region)가 있는 PrivateLink 엔드포인트 서비스로 서비스를 게시합니다. 소비자는 자신의 리전에 리전 간 인터페이스 엔드포인트를 생성하고, [VPC Lattice 엔터프라이즈 네트워크 블로그 게시물](https://aws.amazon.com/blogs/networking-and-content-delivery/amazon-vpc-vattice-modernize-and-simplify-your-enterprise-network-architectures/)에서와 같이 Route 53 프라이빗 호스팅 영역 및 Profiles의 사용자 지정 이름을 사용하여 엔드포인트의 DNS 이름으로 정의된 VPC 리소스로 해당 리전의 서비스 네트워크에 가져옵니다 | 리전 간 라우팅된 백본이 없거나 CIDR이 겹치는 경우(이 패턴이 지원함). 서비스 네트워크 인증 정책은 리소스 구성에 적용되지 않으므로, 액세스 제어는 엔드포인트 서비스의 허용된 주체와 보안 그룹에 의존합니다 |
| **기존 백본을 통한 서비스 네트워크 엔드포인트** | AWS Cloud WAN 또는 Transit Gateway 피어링을 통해 공급자 리전의 서비스 네트워크 엔드포인트에 접근하고, 리전별 프라이빗 호스팅 영역을 사용하여 사용자 지정 도메인 이름으로 서비스를 확인합니다 | 이미 라우팅된 백본을 운영하고 있으며 CIDR이 겹치지 않는 경우. 이 경로의 VPC Lattice 서비스에는 서비스 네트워크 인증 정책이 계속 적용됩니다 |

각각이 종속성을 숨기기 때문에 다음 지름길은 피하세요:

* **AWS 관리형 엔드포인트 주소를 가리키는 NLB IP 대상.** 서비스 네트워크 엔드포인트 또는 기타 AWS 관리형 엔드포인트 네트워크 인터페이스의 주소를 Network Load Balancer IP 대상으로 사용하지 마세요. [VPC Lattice 리소스 구성 문서](https://docs.aws.amazon.com/vpc-lattice/latest/ug/resource-configuration.html)는 해당 주소를 안정적인 것으로 설명하지 않으므로, 해당 주소가 변경될 때 경로가 중단될 수 있습니다. 리소스 구성을 통해 DNS 이름을 사용하세요. 이는 서비스 네트워크 엔드포인트를 Network Load Balancer로 앞에 두는 VPC Lattice 엔터프라이즈 네트워크 블로그 게시물의 리전 간 예시와 다릅니다.
* **모든 리전 및 환경 쌍 간의 기본값으로서 PrivateLink와 NLB 조합.** 이는 홉을 추가하고 엔드포인트를 도처에 분산시킵니다. 필요한 소수의 서비스에만 사용하세요.
* **테스트되지 않은 리전 경계.** 패턴을 표준화하기 전에 리전 경계에서 SigV4 서명, 인증 정책, DNS 장애 조치, 지연 시간 기반 라우팅을 테스트하세요. 이 각각은 리전별로 동작하므로, 한 리전에 대해 서명하는 클라이언트, 다른 리전에 있는 인증 정책, 또는 한 리전에만 존재하는 프라이빗 호스팅 영역은 각각 단일 리전 테스트에서는 나타나지 않는 방식으로 실패할 수 있습니다.

리전 간 VPC Lattice 없이 HTTP 트래픽에 Cloud WAN 또는 Transit Gateway 라우팅을 사용하는 것은 더 단순하지만, 해당 경로에서 ID 기반 인증 정책을 포기하게 됩니다. VPC 리소스로서의 리전 간 PrivateLink도 마찬가지입니다. [서비스 네트워크 인증 정책은 리소스 구성에 적용되지 않기](https://docs.aws.amazon.com/vpc-lattice/latest/ug/auth-policies.html) 때문입니다. 서비스 네트워크 엔드포인트에 직접 접근할 수 없는 소비자를 위한 프록시 플릿은 [Amazon VPC Lattice 외부 연결 블로그 게시물](https://aws.amazon.com/blogs/networking-and-content-delivery/external-connectivity-to-amazon-vpc-lattice/)에서 언급한 바와 같이 서비스 네트워크 엔드포인트로 대부분 대체되었습니다. 리전 간 액세스의 PrivateLink 측면에 대해서는 [리전 간 액세스에 관한 AWS PrivateLink 문서](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-share-your-services.html#endpoint-service-cross-region)를 참조하세요.

비용은 패턴에 따라 다릅니다. VPC 리소스로서의 리전 간 PrivateLink는 인터페이스 엔드포인트의 시간당 및 GB당 요금, 엔드포인트 소유자가 양방향으로 지불하는 리전 간 데이터 전송, 활성 엔드포인트가 있는 각 원격 리전에 대해 공급자가 지불하는 시간당 요금, 그리고 소비자의 서비스 네트워크에서 VPC 리소스에 대한 시간당 및 GB당 요금이 추가됩니다. 백본을 통한 서비스 네트워크 엔드포인트는 리전 간 데이터 전송과 백본의 데이터 처리 비용이 추가됩니다. 서비스 네트워크를 복제하면 복제하는 모든 리전에서 각 VPC Lattice 서비스 및 VPC 리소스의 시간당 요금이 추가되므로, 소비자 또는 공급자가 있는 곳에만 복제하세요. [VPC Lattice 요금](https://aws.amazon.com/vpc/lattice/pricing/) 및 [AWS PrivateLink 요금](https://aws.amazon.com/privatelink/pricing/)을 참조하세요.

***핵심 인사이트:*** *Amazon VPC Lattice 서비스 네트워크는 리전 구성입니다. 리전별로 복제하고, 정상 상태에서 리전 간 호출을 제외하며, 각 리전 간 경로를 테스트되고 문서화된 예외로 취급하세요.*

#### 가시성을 위한 액세스 로그 활성화 {#enable-access-logs-for-visibility}

서비스 네트워크에서 S3, CloudWatch Logs, 또는 Kinesis Data Firehose로의 액세스 로깅을 구성하세요. 액세스 로그는 소스 및 대상 ID, 지연 시간, 응답 코드, 인증 정책 결정을 포함하여 VPC Lattice를 통해 흐르는 모든 요청을 캡처합니다. 이 가시성은 문제 해결, 보안 감사, 서비스 간 트래픽 패턴 이해에 필수적입니다.

#### 처음부터 IPv6 계획 {#plan-ipv6-from-the-start}

VPC Lattice는 IPv4, IPv6, 듀얼 스택 구성을 지원합니다. 서비스 요구 사항에 따라 구성하되, 나중에 소급 적용하는 것을 피하기 위해 처음부터 IPv6를 포함하세요.

### Amazon VPC Lattice 사용 시기 {#when-to-use-amazon-vpc-lattice}

VPC Lattice는 새로운 환경을 구축하든 기존 네트워크에 서비스를 추가하든 관계없이, HTTP, HTTPS, gRPC를 통한 모든 새로운 서비스 간 통신 패턴에 적합합니다. 네트워크 토폴로지와 독립적으로 동작하므로, VPC Lattice를 채택해도 기존 IP 기반 네트워크 설정을 변경할 필요가 없습니다.

다음과 같은 경우 서비스에 VPC Lattice를 고려하세요:

* 애플리케이션 팀이 네트워크 변경 요청을 제출하지 않고도 VPC 및 계정 경계를 넘어 HTTP/HTTPS/gRPC 서비스를 노출하거나 소비해야 하는 경우.
* 연결별로 보안 그룹과 NACL을 관리하는 대신 서비스 통신에 ID 기반 액세스 제어(IAM 인증 정책)를 원하는 경우.
* 혼합 컴퓨팅(EC2, ECS, EKS, Lambda)을 실행하고 있으며 대상 유형에 관계없이 트래픽을 라우팅하는 통합된 방법이 필요한 경우.
* 추가 로드 밸런서를 배포하지 않고 내장 트래픽 관리(가중치 기반 라우팅, 상태 확인)를 원하는 경우.

TCP 전용 워크로드(데이터베이스, 메시지 브로커, 레거시 프로토콜, 온프레미스 리소스)에는 [VPC 리소스](#private-resource-access-with-vpc-lattice-vpc-resources)를 사용하세요. 두 기능 모두 동일한 서비스 네트워크에 공존할 수 있습니다.

#### 기존 연결 패턴에서 서비스 온보딩 {#onboarding-services-from-existing-connectivity-patterns}

서비스가 현재 PrivateLink 엔드포인트 서비스, 내부 로드 밸런서, 또는 직접 IP 기반 연결을 통해 통신하는 경우, 기존 트래픽을 중단하지 않고 점진적으로 VPC Lattice에 온보딩할 수 있습니다.

**PrivateLink 엔드포인트 서비스에서**: 동일한 백엔드 대상으로 VPC Lattice에 서비스를 생성하거나(또는 기존 NLB를 IP 대상 그룹으로 지정), 소비자가 PrivateLink 엔드포인트 DNS 대신 VPC Lattice 서비스 DNS 이름을 사용하도록 업데이트하세요. 전환 중에 두 가지를 병행하여 실행할 수 있습니다. 모든 소비자가 마이그레이션되면 PrivateLink 엔드포인트 서비스를 폐기하세요.

**IP 라우팅 가능 연결에서(내부 ALB/NLB 또는 AWS Cloud WAN / Transit Gateway / VPC 피어링을 통한 직접 IP)**: 오늘날 라우팅 가능한 IP 경로를 통해 접근하는 서비스는, 내부 ALB/NLB로 앞에 두거나 인스턴스 IP로 직접 액세스하든 관계없이, 기반 네트워크 연결을 변경하지 않고 VPC Lattice로 이동할 수 있습니다. 기존 대상을 VPC Lattice 대상 그룹으로 등록하세요. 내부 ALB는 ALB 대상으로, 내부 NLB는 IP 대상 그룹으로, 또는 컴퓨팅 자체(EC2, ECS, EKS, Lambda)를 네이티브 대상으로 등록합니다. 소비자는 기존 DNS 이름이나 IP 주소에서 VPC Lattice 서비스 DNS 이름으로 전환합니다. 현재 IP 기반 네트워크는 다른 트래픽을 위해 그대로 유지할 수 있으며, 시간이 지남에 따라 로드 밸런서 지원 대상에서 컴퓨팅 네이티브 대상으로 마이그레이션하여 로드 밸런서를 완전히 제거할 수 있습니다. 그 대가로 시작한 백엔드에 더하여 VPC Lattice 인증 정책, 액세스 로그, 계정 간 공유를 얻게 됩니다.

모든 경우에 VPC Lattice의 가중치 기반 라우팅이 전환을 더 안전하게 만듭니다. 트래픽의 작은 비율을 VPC Lattice 경로로 전환하고, 동작을 검증한 후, 마이그레이션이 완료될 때까지 점진적으로 증가시킬 수 있습니다.

### VPC Lattice와 다른 네트워킹 서비스의 조합 {#combining-vpc-lattice-with-other-networking-services}

| 조합 | VPC Lattice 처리 | 다른 서비스 처리 |
| --- | --- | --- |
| **VPC Lattice + VPC 리소스** | 인증 정책 및 트래픽 관리를 포함한 서비스 간 통신(HTTP/HTTPS/gRPC) | 동일한 서비스 네트워크를 공유하는 리소스(데이터베이스, 온프레미스 엔드포인트)에 대한 프라이빗 TCP 액세스 |
| **VPC Lattice + AWS Cloud WAN** | 애플리케이션 계층에서의 서비스 디스커버리, 인증 정책, 트래픽 관리 | 네트워크 백본, 세분화, 글로벌 라우팅 |
| **VPC Lattice + Transit Gateway** | 서비스 통신을 위한 애플리케이션 계층 기능(인증, 가중치 기반 라우팅, 액세스 로그) | VPC 간 IP 수준 라우팅 |
| **VPC Lattice + 인터페이스 VPC 엔드포인트** | 자체 워크로드와 서드파티 간의 서비스 간 통신 | AWS 서비스 및 서드파티에 대한 프라이빗 액세스(아직 VPC Lattice에 온보딩되지 않은 경우) |

### 문서 {#documentation}

<div class="grid cards" markdown>

*   :material-file-document: **Amazon VPC Lattice 문서**

    ---

    서비스 네트워크, 인증 정책, 대상 그룹, 리스너, 액세스 로그를 포함한 전체 서비스 문서입니다.

    [:octicons-arrow-right-24: 문서](https://docs.aws.amazon.com/vpc-lattice/latest/ug/what-is-vpc-lattice.html)

*   :material-github: **Amazon VPC Lattice 블루프린트**

    ---

    일반적인 VPC Lattice 배포 패턴을 위한 참조 아키텍처 및 IaC 템플릿입니다.

    [:octicons-arrow-right-24: GitHub 리포지토리](https://github.com/aws-samples/amazon-vpc-lattice-blueprints)

*   :material-school: **Amazon VPC Lattice 워크숍**

    ---

    VPC Lattice 서비스 네트워크를 구축하고 구성하는 실습 워크숍입니다.

    [:octicons-arrow-right-24: 워크숍](https://catalog.workshops.aws/vpc-lattice/en-US)

*   :material-post: **Amazon VPC Lattice 블로그 게시물**

    ---

    AWS Networking & Content Delivery 블로그의 아키텍처 패턴, 기능 발표, 구현 가이드입니다.

    [:octicons-arrow-right-24: 블로그 게시물](https://aws.amazon.com/blogs/networking-and-content-delivery/category/networking-content-delivery/amazon-vpc-lattice/)

*   :material-domain: **고객 성공 사례**

    ---

    조직이 VPC Lattice를 사용하여 서비스 간 연결을 단순화하는 방법입니다.

    [:octicons-arrow-right-24: 사례 연구](https://aws.amazon.com/solutions/case-studies/browse-customer-success-stories/?ams%23interactive-card-vertical%23pattern-data-524264962.search=VPC%20Lattice)

</div>

## VPC Lattice VPC Resources를 활용한 프라이빗 리소스 액세스 {#private-resource-access-with-vpc-lattice-vpc-resources}

[VPC Lattice VPC Resources](https://docs.aws.amazon.com/vpc-lattice/latest/ug/resource-configuration.html)는 VPC Lattice를 네트워크 수준 리소스로 확장합니다. VPC Lattice 서비스가 직접 구축하고 노출하는 HTTP, HTTPS, gRPC 워크로드를 처리하는 반면, VPC Resources는 TCP 리소스(데이터베이스, 온프레미스 엔드포인트, IP 또는 DNS 이름으로 접근 가능한 서드파티 서비스)를 VPC 및 계정 전반에 걸쳐 프라이빗하게 소비할 수 있도록 확장 가능한 방식으로 노출합니다. 소비자는 VPC 피어링, Transit Gateway, AWS Cloud WAN 어태치먼트, 또는 소비자와 공급자 네트워크 간의 비중복 CIDR 없이도 공급자 VPC의 리소스 게이트웨이를 통해 해당 리소스에 접근합니다.

VPC Resources는 일반적인 문제를 해결합니다. 관리형 데이터베이스, 레거시 온프레미스 시스템, 또는 서드파티 SaaS 엔드포인트를 여러 소비자 VPC 및 계정에 노출하려면 기존에는 PrivateLink 엔드포인트 서비스(리소스 앞에 NLB 배치)나 Transit Gateway 또는 피어링을 통한 전체 네트워크 수준 라우팅이 필요했습니다. 리소스 구성은 이를 단일 구성 요소로 통합하여 VPC Lattice 서비스와 함께 AWS RAM을 통해 공유할 수 있습니다.

**주요 기능**:

<div class="grid cards" markdown>

*   :material-database-lock: **리소스 구성**

    ---

    IP 주소, 도메인 이름, ARN(예: RDS DB 인스턴스), 또는 CIDR 주소 범위로 리소스(또는 리소스 그룹)를 표현합니다. 단일 리소스 및 그룹의 경우, 소비자는 실제 IP 대신 사용자가 지정한 커스텀 도메인 이름으로 연결할 수 있습니다. CIDR 범위는 다릅니다. 커스텀 도메인 이름이 없으며, 소비자는 DNS 이름이 아닌 GENEVE 캡슐화를 사용하는 터널 엔드포인트를 통해 접근합니다.

*   :material-gate: **리소스 게이트웨이**

    ---

    공급자 VPC에서 여러 가용 영역에 걸쳐 있는 ENI 기반 수신 지점입니다. 모든 소비자 트래픽은 리소스 게이트웨이에 도달하고 로컬 트래픽처럼 백엔드 리소스로 전달됩니다. VPC Lattice가 트래픽을 VPC로 전달하는 경계 역할을 합니다.

*   :material-account-multiple: **서비스 네트워크 또는 직접 액세스**

    ---

    리소스 구성을 서비스 네트워크와 연결(대규모 환경에서 권장되는 패턴)하거나, 서비스 네트워크 없이 소비자별 직접 액세스를 위한 독립형 리소스 VPC 엔드포인트를 통해 노출합니다.

*   :material-share-variant: **RAM을 통한 계정 간 공유**

    ---

    리소스 구성과 서비스 네트워크는 AWS Resource Access Manager를 통해 공유되므로, 공급자 팀은 게시할 항목을 제어하고 소비자 팀은 자체 일정에 따라 VPC를 연결할 수 있습니다. CIDR 조율이 필요하지 않습니다.

*   :material-arrow-right-bold: **단방향 TCP 액세스**

    ---

    소비자가 리소스에 연결을 시작하고 동일한 연결로 응답을 받습니다. 공급자는 소비자 VPC로 새 연결을 시작할 수 없습니다.

*   :material-swap-horizontal: **중복 CIDR 지원**

    ---

    트래픽이 리소스 게이트웨이의 IP를 통해 NAT되므로, 소비자와 공급자 VPC는 중복 CIDR 블록을 가질 수 있습니다. 이는 단일, 그룹, ARN 구성에 적용됩니다. CIDR 범위 구성에는 적용되지 않으며, 이 경우 소비자는 터널 내부의 실제 공급자 측 IP로 호스트에 접근합니다.

*   :material-lan-connect: **온프레미스 및 서드파티와 연동**

    ---

    리소스 구성은 Direct Connect 또는 VPN을 통해 접근 가능한 온프레미스 리소스 및 서드파티 SaaS 엔드포인트를 포함하여 공급자 VPC에서 접근 가능한 IP 주소 또는 DNS 이름을 가리킬 수 있습니다.

*   :material-ip-network: **듀얼 스택 지원**

    ---

    리소스 게이트웨이는 IPv4, IPv6, 또는 듀얼 스택 주소 지정을 지원하므로, 소비자는 워크로드가 사용하는 IP 패밀리로 리소스에 접근할 수 있습니다.

</div>

### VPC Resources가 네트워크 연결을 보완하는 방식 {#how-vpc-resources-complement-network-connectivity}

VPC Lattice 서비스와 마찬가지로, VPC Resources는 네트워크 토폴로지와 독립적으로 작동합니다. 네트워크 연결은 일반 트래픽을 위한 VPC 간 IP 수준 라우팅을 처리합니다. VPC Resources는 기존 네트워크 연결 위에서, 또는 네트워크 수준 연결 없이도 특정 리소스에 대한 타겟화된 프라이빗 액세스를 처리합니다.

이는 두 가지 일반적인 상황에서 특히 유용합니다.

* **중복 CIDR**: 소비자와 공급자 VPC가 동일한 CIDR 블록을 가질 수 있습니다. 리소스 게이트웨이가 트래픽을 NAT하므로 소비자는 공급자 측 IP를 볼 수 없습니다. 이는 단일, 그룹, ARN 구성에 적용됩니다. CIDR 범위 구성은 NAT하지 않으므로, 소비자와 공급자 간의 중복 주소 공간은 소비자 측에서 호스트별 경로가 필요하며 가급적 피하는 것이 좋습니다.
* **최소 권한 노출**: 두 전체 네트워크가 아닌 특정 리소스 또는 제한된 주소 집합을 노출합니다. 리소스 구성은 전체 VPC를 연결하는 라우팅 테이블보다 추론하기 쉬운 명시적이고 범위가 지정된 진입점입니다. 가장 좁은 노출을 위해 단일 리소스(하나의 IP, DNS 이름, 또는 ARN)로 범위를 지정하거나, 소비자가 한 세그먼트의 여러 호스트에 접근해야 할 때 CIDR 범위를 사용합니다. 여전히 범위가 지정되고 단방향이며, Transit Gateway, Cloud WAN, 또는 VPC 피어링의 전체 도달 가능성은 아닙니다.

VPC Resources는 참여하는 서비스 네트워크와 마찬가지로 리전 단위이며, VPC는 동일한 리전의 서비스 네트워크에만 연결할 수 있습니다. 다른 리전의 소비자는 [각 리전을 셀로 유지하고 리전 간 액세스를 예외로 처리](#keep-each-region-a-cell-and-treat-cross-region-access-as-an-exception)의 패턴 중 하나를 통해 접근합니다.

### VPC Resources 모범 사례 {#vpc-resources-best-practices}

#### 대규모 환경에서는 서비스 네트워크 연결을 선호 {#prefer-service-network-association-for-scale}

리소스 구성을 독립형 리소스 VPC 엔드포인트(소비자별)를 통해 노출하거나 서비스 네트워크와 연결하여 노출할 수 있습니다. 소비자 VPC가 몇 개를 초과하면 서비스 네트워크를 사용하세요. 각 소비자는 VPC를 한 번만 연결하면 공급자가 게시하는 모든 리소스와 서비스에 접근할 수 있으며, 공급자는 소비자가 엔드포인트를 변경하지 않고도 리소스를 추가하거나 제거할 수 있습니다.

도메인의 데이터베이스 및 기타 TCP 리소스는 별도의 "리소스 전용" 서비스 네트워크가 아닌 VPC Lattice 서비스와 동일한 서비스 네트워크에 배치하세요. 서비스 네트워크는 공유 및 인증의 단위이므로, 소비자는 도메인당 하나의 연결과 하나의 인증 정책을 갖습니다([일반적인 패턴: 비즈니스 도메인이 둘 다 노출하는 경우](#typical-pattern-a-business-domain-exposes-both) 참조).

독립형 리소스 엔드포인트는 타겟화되고 단기적이거나 엄격하게 제한된 소비자 시나리오에 사용하세요. 예를 들어, 단일 애플리케이션 VPC에 더 넓은 서비스 네트워크의 일부로 만들지 않고 특정 리소스에 대한 임시 액세스를 부여하는 경우입니다.

!!! info "이 권장 사항은 단일, 그룹, ARN 구성에 적용됩니다"
    CIDR 범위 구성은 서비스 네트워크에 참여할 수 없습니다. 각 소비자 VPC는 자체 터널 엔드포인트를 통해 접근하므로, 서비스 네트워크 확장 패턴이 적용되지 않으며 독립형 엔드포인트와 서비스 네트워크 간의 선택이 발생하지 않습니다.

#### 공유 VPC에서 리소스 게이트웨이 소유권 결정 {#decide-who-owns-resource-gateways-in-shared-vpcs}

AWS RAM을 통해 공유된 VPC에서 VPC 소유자 또는 서브넷이 공유된 참여자 계정은 공유 서브넷에 [리소스 게이트웨이](https://docs.aws.amazon.com/vpc-lattice/latest/ug/resource-gateway.html#resource-gateway-considerations)를 생성할 수 있습니다. 참여자 소유 게이트웨이를 사용하면 애플리케이션 팀이 자체 리소스를 게시할 수 있지만, 각 측이 접근하고 볼 수 있는 것이 변경됩니다.

* **타겟은 참여자의 서브넷으로 제한됩니다.** IP 주소 및 CIDR 타겟은 참여자와 공유된 서브넷 내에 있어야 하며, 각 CIDR 블록은 단일 서브넷 내에 맞아야 합니다. 온프레미스 범위, 피어링된 VPC, 참여자와 공유되지 않은 서브넷은 거부됩니다. 도메인 이름 타겟은 해당 범위 검사를 받지 않으므로, 도메인 이름은 참여자 게이트웨이가 VPC 소유자가 운영하는 데이터베이스와 같이 서브넷 외부의 리소스에 접근하는 방법입니다(라우팅이 연결을 허용하는 경우). ARN으로 지정된 Amazon RDS 타겟은 게이트웨이 소유자의 계정에 있어야 합니다.
* **소유권은 게이트웨이 소유자에게 유지됩니다.** 리소스 게이트웨이를 소유한 계정만 해당 게이트웨이에 리소스 구성을 생성할 수 있으며, 참여자는 자체 보안 그룹을 연결해야 합니다(VPC 기본 보안 그룹 또는 공유된 보안 그룹 불가).
* **VPC 소유자는 할당량을 부담하지만 가시성이 없습니다.** VPC 소유자는 참여자 소유 게이트웨이나 해당 리소스 구성을 보거나 수정할 수 없지만, VPC당 리소스 게이트웨이 할당량은 참여자 소유 게이트웨이를 포함하여 VPC의 모든 게이트웨이를 계산하며, VPC 소유자만 증가를 요청할 수 있습니다. 공유 VPC를 소유한 중앙 네트워킹 팀은 VPC당 게이트웨이 사용량을 추적해야 합니다.
* **지표는 게이트웨이 소유자를 따릅니다.** 리소스 게이트웨이 지표는 참여자 계정으로 전송되므로, [중앙 집중식 모니터링](../observability/service-monitoring.md#deploy-a-centralized-monitoring-account)에 포함하세요.

#### 연결 볼륨에 맞게 리소스 게이트웨이 크기 조정 {#size-the-resource-gateway-for-your-connection-volume}

리소스 게이트웨이는 소비자 트래픽을 백엔드 리소스로 NAT하므로, IPv4 연결 용량이 설계 입력값입니다. 게이트웨이 ENI의 각 IPv4 주소는 대상 IP당 제한된 수의 동시 연결을 지원하므로, 제약 요소는 [ENI당 IPv4 주소](https://docs.aws.amazon.com/vpc-lattice/latest/ug/resource-gateway.html#ipv4-address-type-per-eni), 게이트웨이가 걸쳐 있는 가용 영역 수, 각 리소스 구성 뒤의 대상 IP 수입니다. 고동시성 워크로드(바쁜 데이터베이스, 장기 TCP 세션)의 경우, 각 백엔드 IP에 대한 최대 동시 연결 수에 맞게 ENI당 IPv4 주소를 조정하고, 리소스가 지원하는 만큼 많은 가용 영역에 게이트웨이를 배포하세요.

ENI당 IPv4 주소와 가용 영역은 모두 생성 시 설정되므로, 부하 상태에서 발견하기보다 미리 계획하세요. 너무 작은 게이트웨이는 크기를 조정하는 것이 아니라 교체해야 합니다. 필요한 설정으로 새 게이트웨이를 생성하고, 해당 게이트웨이에 리소스 구성을 다시 생성하고, 소비자가 접근하는 곳에 다시 연결해야 하며, 소비자는 이를 마이그레이션으로 인식합니다. 게이트웨이가 소스 포트가 부족하여 연결을 설정할 수 없는 경우를 계산하는 `PortAllocationErrors`에 알람을 설정하세요.

#### 소비자 엔드포인트를 리소스 게이트웨이가 커버하는 가용 영역에 배치 {#place-consumer-endpoints-in-the-availability-zones-the-resource-gateway-covers}

각 소비자 엔드포인트의 가용 영역 중 하나 이상이 [리소스 게이트웨이](https://docs.aws.amazon.com/vpc-lattice/latest/ug/resource-gateway.html#resource-gateway-considerations)와 겹쳐야 하며, 게이트웨이가 걸쳐 있지 않은 가용 영역에서는 엔드포인트가 게이트웨이의 리소스 구성에 대한 주소를 받지 못합니다. 게이트웨이가 커버하는 가용 영역에 엔드포인트 서브넷을 배치하고, 동일한 이름이 다른 계정에서 다른 물리적 가용 영역에 매핑될 수 있으므로 계정 간에 가용 영역 이름이 아닌 가용 영역 ID를 비교하세요.

**서비스 네트워크 엔드포인트.** [서비스 네트워크 엔드포인트](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-service-networks.html)는 가용 영역당 하나의 서브넷을 사용합니다. 각 서브넷은 VPC Lattice 서비스를 위한 연속적이고 비어 있는 `/28` 블록이 필요하며, 서비스 네트워크에 아직 서비스가 없더라도 엔드포인트 생성 시 예약됩니다. 각 서브넷에 필요한 여유 주소는 서비스 네트워크의 리소스 구성 수에 따라 증가합니다. 서브넷은 기존 엔드포인트에 추가할 수 있지만 제거할 수 없으므로, 잘못된 서브넷은 엔드포인트를 삭제하고 다시 생성해야 합니다. 리소스 게이트웨이가 걸쳐 있지 않은 가용 영역에 추가된 서브넷은 허용되지만, 해당 게이트웨이의 리소스 구성에 대한 주소를 받지 못합니다.

**터널 엔드포인트.** CIDR 범위 구성은 터널 엔드포인트를 통해 접근하며, 이는 별도의 청구 가능한 엔드포인트(리소스 게이트웨이 처리 비용 외에 시간당 및 GB당 청구)로 자체 배치 규칙이 있습니다. 리소스 게이트웨이와의 가용 영역 불일치는 생성 실패의 일반적인 원인입니다.

#### 안정적인 소비자 계약을 위해 커스텀 도메인 이름 사용 {#use-custom-domain-names-for-stable-consumer-contracts}

공급자가 소유한 네임스페이스의 커스텀 도메인 이름(예: `payments-db.internal.example.com`)을 각 리소스 구성에 지정하세요. 소비자는 IP나 ARN이 아닌 이름으로 연결하므로, 공급자는 소비자가 아무것도 변경하지 않고도 백엔드 리소스를 페일오버, 마이그레이션, 또는 업그레이드할 수 있습니다. VPC Lattice는 소비자 VPC에서 프라이빗 호스팅 영역을 관리하여 이름이 로컬에서 확인되도록 할 수 있습니다. 기본적으로 공급자가 확인한 도메인에 대해서만 이 작업을 수행하므로, 공급자는 게시하는 커스텀 도메인 이름을 확인해야 합니다. CIDR 범위 구성에는 커스텀 도메인 이름이 없습니다.

* **이름을 한 번만 선택하세요.** 리소스 구성에는 하나의 커스텀 도메인 이름이 있으며 변경할 수 없습니다. 동일한 VPC의 두 연결이 동일한 이름을 주장하면, 첫 번째가 DNS 레코드를 유지합니다. 두 번째는 첫 번째가 삭제된 후에도 다시 생성될 때까지 해당 리소스에 대해 실패합니다. 하나의 VPC가 리소스 엔드포인트와 서비스 네트워크 엔드포인트 모두를 통해 구성에 접근할 때도 동일한 현상이 발생합니다. 엔드포인트는 충돌을 보고하지만 서비스 네트워크 VPC 연결은 보고하지 않으므로, VPC의 인스턴스에서 이름을 확인하여 확인하세요.
* **소비자가 이미 호스팅하는 도메인을 제외하세요.** 소비자가 VPC와 연결된 동일한 도메인에 대한 프라이빗 호스팅 영역을 가지고 있으면, VPC Lattice는 `PrivateDnsAlreadyExists`를 보고하고 해당 영역을 변경하지 않습니다. 프라이빗 DNS에서 도메인을 제외하세요. 그런 다음 소비자의 영역에서 각 커스텀 도메인 이름을 VPC Lattice가 생성하는 엔드포인트별 도메인 이름으로 지정하세요.
* **프라이빗 DNS를 좁게 유지하세요.** 관리형 영역은 해당 도메인 아래의 모든 이름에 응답하므로, 광범위한 상위 도메인에 대한 영역은 그 아래의 다른 이름이 확인되지 않도록 합니다. 확인된 도메인에 대해서만 영역을 관리하는 기본값을 유지하세요. 지정된 도메인이 있는 그룹 구성의 경우, 그룹 도메인에 대한 와일드카드를 포함하세요. 그렇지 않으면 VPC Lattice가 그룹에 대한 레코드를 생성하지 않습니다.
* **프라이빗 DNS 변경을 재연결로 처리하세요.** 프라이빗 DNS 설정 변경은 이후에 연결된 리소스 구성에만 적용됩니다. 이미 연결된 구성은 재연결될 때까지 이전 동작을 유지하며, 이는 연결을 중단합니다. 단일 리소스 구성에 대한 엔드포인트는 다시 생성해야 합니다. 나중에 프라이빗 DNS를 켜기 전에 VPC의 DNS 호스트 이름 및 DNS 확인 속성을 활성화하세요. 업데이트는 이를 확인하지 않으므로, 둘 다 켜질 때까지 이름이 확인되지 않습니다.

#### Amazon Bedrock AgentCore Gateway에서 프라이빗 MCP 서버 및 내부 API 접근 {#reach-private-mcp-servers-and-internal-apis-from-amazon-bedrock-agentcore-gateway}

Amazon Bedrock AgentCore Gateway는 게이트웨이 타겟에 `privateEndpoint`를 구성할 때 VPC Lattice를 통해 프라이빗 Model Context Protocol(MCP) 서버 및 내부 REST API에 접근합니다. 트래픽은 리소스 게이트웨이와 리소스 구성을 통해 프라이빗하게 유지됩니다. 게이트웨이 계정의 백엔드 또는 AWS RAM을 통해 리소스 구성을 공유하는 다른 계정의 백엔드의 경우, VPC 피어링, AWS Transit Gateway, 또는 퍼블릭 프록시가 필요하지 않습니다. 프라이빗 MCP는 지원되는 패턴입니다. [Gateway 타겟을 위한 VPC 이그레스](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-vpc-egress.html) 및 [VPC Lattice를 사용하여 VPC의 프라이빗 리소스에 연결](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/vpc-egress-private-endpoints.html)을 참조하세요.

VPC Lattice 리소스를 소유해야 하는 주체와 백엔드 위치에 따라 모드를 선택하세요.

| 차원 | 관리형 VPC 리소스 | 자체 관리형 Lattice 리소스 |
| --- | --- | --- |
| **제공하는 것** | VPC, 서브넷, 선택적 보안 그룹. AgentCore가 리소스 게이트웨이와 리소스 구성을 생성 | 리소스 게이트웨이와 리소스 구성을 직접 생성하고 리소스 구성 ID를 타겟에 전달 |
| **계정 간 백엔드** | 지원되지 않음. VPC 피어링, Transit Gateway, 또는 AWS Cloud WAN 사용 | AWS RAM을 통해 리소스 구성을 공유하여 지원 |
| **가시성 및 취소** | 계정의 유일한 리소스는 구성할 수 없는 읽기 전용 리소스 게이트웨이 | 연결된 백엔드, 액세스 권한 보유자를 확인하고 각 백엔드를 개별적으로 취소 가능 |
| **권한** | Amazon EC2 권한 및 AgentCore 서비스 연결 역할. VPC Lattice IAM 권한 또는 SCP 변경 불필요 | 리소스 게이트웨이, 리소스 구성, 서비스 네트워크 연결을 생성하기 위한 VPC Lattice IAM 권한 필요. 조직에서 VPC Lattice를 제한하는 경우 SCP 변경 필요 |
| **선택 시기** | 게이트웨이와 백엔드가 동일한 계정에 있고 가장 간단한 설정을 원할 때 | 백엔드가 다른 계정에 있는 경우(멀티 계정 환경에서 일반적인 경우), 또는 가시성, 백엔드별 취소, 또는 공유 리소스 구성이 필요한 경우 |

두 모드 모두에 적용되는 몇 가지 설계 결정 사항이 있습니다.

* **라우팅 도메인을 사용하여 통합하세요.** `routingDomain`은 요청이 백엔드의 실제 도메인을 TLS 서버 이름으로 유지하면서 중간 VPC 엔드포인트 또는 내부 로드 밸런서를 통해 트래픽을 라우팅합니다. 이를 사용하여 여러 백엔드를 하나의 진입점 뒤에 배치하세요. 예를 들어 VPC 엔드포인트를 통한 프라이빗 API Gateway를 사용하면 더 적은 수의 리소스 구성을 운영할 수 있습니다.
* **인증서 신뢰를 계획하세요.** 기본적으로 게이트웨이는 퍼블릭 인증 기관의 인증서만 신뢰합니다. 프라이빗 인증 기관의 경우, 게이트웨이가 직접 신뢰할 수 있도록 타겟에 CA 인증서를 등록하세요. 그렇게 할 수 없는 경우에만 퍼블릭 ACM 인증서를 사용하는 내부 Application Load Balancer로 서버를 앞에 배치하세요. 등록한 CA 인증서의 만료를 모니터링하세요.
* **ID 공급자도 프라이빗하게 유지하세요.** OAuth ID 공급자가 VPC에서 실행되는 경우, 토큰 트래픽이 프라이빗 경로를 벗어나지 않도록 프라이빗 ID 공급자 지원을 사용하세요.
* **보안 그룹을 백엔드 포트로 범위를 지정하세요.** 항상 리소스 게이트웨이에 전용 보안 그룹을 전달하세요. 관리형 모드에서 보안 그룹이 없는 타겟은 VPC의 기본 보안 그룹을 받습니다. 백엔드가 수신 대기하는 포트(일반적으로 TCP 443)만 허용하세요. 리소스 게이트웨이는 VPC로의 네트워크 진입점이므로, 광범위한 규칙은 하나의 백엔드를 넘어 도달 범위를 확장합니다.
* **주소와 가용 영역을 계획하세요.** 리소스 게이트웨이는 지정한 각 서브넷에서 IP 주소를 소비하므로 공간을 예약하세요. 자체 관리형 모드에서 리소스 게이트웨이의 포트 범위와 IP 주소는 동시 연결 수를 제한하며, 각 포트는 연결이 닫힌 후 350초를 기다린 후 재사용되므로, 트래픽이 많은 백엔드는 연결 변동에 맞게 크기를 조정하세요. 관리형 모드에서 서브넷은 AgentCore Gateway가 지원하는 가용 영역에 있어야 하며, 이름은 계정마다 다르게 매핑되므로 가용 영역 ID로 식별합니다. 리소스 구성의 IPv4 또는 IPv6 주소 유형을 신중하게 선택하고, 선택한 패밀리로 백엔드를 테스트하세요.
* **롤링 배포를 위한 DNS TTL을 설정하세요.** VPC Lattice는 IP 주소로 라우팅하므로, 배포 중 주소가 변경되는 백엔드는 변경이 연결을 끊지 않도록 충분히 짧은 DNS TTL이 필요합니다.
* **인바운드 요청을 인증하세요.** 프라이빗 타겟이 있는 게이트웨이는 인바운드 인증이 필요하며, 인터셉터 함수를 사용하는 게이트웨이에 대해 문서에서 설명하는 좁은 예외가 있습니다.
* **비용을 고려하세요.** 두 모드 모두 VPC Lattice 데이터 처리 비용을 GB당 지불합니다. 자체 관리형 모드는 서비스 네트워크의 VPC 리소스당 시간당 요금도 지불하므로, 여러 백엔드를 하나의 리소스 구성 뒤에 배치하는 라우팅 도메인은 해당 요금을 줄입니다. [Amazon VPC Lattice 요금](https://aws.amazon.com/vpc/lattice/pricing/)을 참조하세요.

프라이빗 타겟을 중심으로 설계하기 전에 타겟 유형 제약 조건을 확인하세요. 프라이빗 엔드포인트는 도메인별로 적용되므로, 여러 프라이빗 백엔드를 참조하는 스키마는 추가 단계가 필요할 수 있으며, 일부 타겟 유형은 프라이빗 연결을 활성화하기 위해 AWS Support 요청이 필요하고, 프라이빗 API Gateway는 기본 타겟 유형이 아니므로 OpenAPI 스키마로 내보내고 VPC 엔드포인트를 가리키는 라우팅 도메인을 사용합니다. 이러한 제약 조건은 서비스가 발전함에 따라 변경되므로, 설계를 확정하기 전에 [VPC 이그레스 문서](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-vpc-egress.html)에서 확인하세요.

계정 배치는 다른 계정의 백엔드에 접근하는 방법을 결정합니다. 관리형 모드는 VPC 피어링, Transit Gateway, 또는 Cloud WAN과 같은 허브 연결을 통해 접근하며, 비중복 CIDR이 필요하고 전체 VPC로의 도달 범위를 넓힙니다. AWS RAM을 사용하는 자체 관리형 모드는 허브 연결 없이 접근하므로, 멀티 계정 환경에서 기본값입니다. 피해야 할 대안은 IP 허용 목록이 있는 퍼블릭 MCP 엔드포인트로, 트래픽을 인터넷 경로에 유지하고 컴플라이언스 범위를 추가합니다. Network Load Balancer가 있는 AWS PrivateLink 엔드포인트 서비스도 작동하지만 운영할 로드 밸런서가 추가되며, [VPC Resources가 대부분의 경우 해당 패턴을 대체합니다](#how-vpc-lattice-relates-to-aws-privatelink). 동일한 패턴의 서비스 측 보기는 [VPC 간 및 계정 간 서비스 액세스](../application-networking/service-to-service.md#cross-vpc-and-cross-account-service-access)를 참조하세요. 더 많은 패턴은 [AgentCore Gateway 타겟을 위한 프라이빗 연결에 관한 AWS 블로그 게시물](https://aws.amazon.com/blogs/networking-and-content-delivery/private-connectivity-patterns-for-amazon-bedrock-agentcore-gateway-targets/)에 있습니다.

***핵심 인사이트:*** *AgentCore Gateway 타겟에 `privateEndpoint`를 구성하여 MCP 및 API 트래픽을 프라이빗하게 유지하세요. 계정 배치가 모드를 결정합니다. 다른 계정의 백엔드에는 AWS RAM 공유를 사용하는 자체 관리형 모드를, 동일 계정 백엔드에는 관리형 모드를 사용하세요.*

#### 처음부터 IPv6 계획 {#plan-for-ipv6-from-the-start}

리소스 게이트웨이를 듀얼 스택으로 생성하세요. 주소 유형은 생성 후 업데이트할 수 없으므로, 나중에 IPv6를 추가하려면 게이트웨이를 다시 생성해야 합니다. 듀얼 스택은 IPv6 전용 게이트웨이의 제한도 피합니다. IPv6 전용 게이트웨이는 IPv6 전용 서브넷과 IPv6 주소가 있는 리소스가 필요하며, Route 53 프라이빗 호스팅 영역 또는 프라이빗 DNS 서버의 도메인 이름 타겟에 필요한 *DNS 확인 설정*으로 `IN_VPC`를 사용할 수 없습니다. 듀얼 스택 게이트웨이는 서브넷에 두 주소 범위가 있는 한 IPv4 또는 IPv6 리소스에 모두 접근할 수 있습니다. 어떤 주소 유형이든 퍼블릭 IPv6 주소로 확인되는 도메인 이름 타겟은 지원되지 않습니다.

소비자와 리소스가 동일한 IP 버전을 사용할 필요는 없습니다. 게이트웨이의 주소 유형은 소비자의 엔드포인트 또는 서비스 네트워크 VPC 연결과 독립적이므로, 각 측은 자체 일정에 따라 IPv6로 이동할 수 있습니다. 터널 엔드포인트는 예외입니다. 소비자의 패킷을 GENEVE 내부에 변경 없이 전달하기 때문입니다. 엔드포인트의 주소 유형은 외부 패킷만 설정합니다. 내부 패킷의 IP 버전은 IPv4 범위, IPv6 범위, 또는 둘 다를 가질 수 있는 공유 네트워크 세그먼트의 주소 범위를 따르므로, CIDR 범위 구성의 소비자는 세그먼트가 사용하는 버전으로 내부 패킷을 전송해야 합니다.

#### 지표에 알람을 설정하고 액세스 로그를 연결 레코드로 유지 {#alarm-on-metrics-and-keep-access-logs-as-the-connection-record}

VPC Lattice는 리소스 게이트웨이, 리소스 구성, 소비자에 대한 [CloudWatch 지표](https://docs.aws.amazon.com/vpc-lattice/latest/ug/monitoring-cloudwatch.html)를 게이트웨이와 소비자 엔드포인트 또는 서비스 네트워크 VPC 연결을 소유한 계정에 자동으로 게시합니다. `PortAllocationErrors`에 알람을 설정하고, 크기를 조정한 용량에 대해 리소스 구성별 및 가용 영역별 `ActiveFlows`를 추적하세요. 게이트웨이 전체 합계는 하나의 백엔드 IP에 대한 집중을 숨기며, 이는 제한이 적용되는 곳입니다. 알람 설계는 [AWS 서비스 모니터링](../observability/service-monitoring.md#vpc-resources)을 참조하세요.

서비스 네트워크 또는 리소스 구성에 액세스 로깅을 구성하세요. 액세스 로그는 연결별 레코드로 유지됩니다. 연결 시도, 소스 ID, 인증 결정을 캡처하며, 이는 보안 감사와 알람이 보여주는 것을 설명하는 데 필수적입니다. 이 없이는 리소스 게이트웨이를 통해 거부된 연결을 진단하기가 훨씬 어렵습니다.

### VPC Resources 사용 시기 {#when-to-use-vpc-resources}

VPC Resources는 소수의 공급자 팀이 특정 네트워크 리소스를 더 많은 수의 소비자 VPC 또는 계정에 노출하는 모든 패턴에 적합한 선택입니다.

다음과 같은 경우 VPC Resources를 고려하세요.

* 여러 소비자 VPC 또는 계정에 특정 데이터베이스, 캐시, 메시지 브로커, 또는 기타 TCP 엔드포인트에 대한 프라이빗 액세스를 제공해야 하는 경우.
* 벤더 또는 파트너 계정에 호스트가 임시적이거나 미리 알 수 없는 네트워크 세그먼트에 대한 프라이빗 액세스를 제공해야 하는 경우. 단일 또는 그룹 구성으로 열거하는 것이 비실용적이며, VPC 간 전체 네트워크 수준 라우팅을 열지 않고 싶은 경우.
* 공급자 VPC에서 Direct Connect 또는 VPN을 통해 접근 가능한 온프레미스 리소스를 모든 소비자 VPC로 기본 하이브리드 연결을 확장하지 않고 AWS 소비자에게 노출하려는 경우.
* 소비자와 공급자 VPC가 중복 CIDR을 가지고 있거나 미래에 그럴 수 있으며, IP 주소 관리 부담을 피하고 싶은 경우.
* 양방향 네트워크 수준 경로를 열지 않고 단방향 액세스(소비자에서 리소스로)를 원하는 경우.
* PrivateLink 엔드포인트 서비스가 기본적으로 제공하지 않는 TCP 리소스에 대한 액세스 로그가 필요한 경우.

라우팅 규칙, 가중치 기반 배포, 여러 컴퓨팅 백엔드가 있는 HTTP/HTTPS/gRPC 서비스의 경우, 대신 [VPC Lattice 서비스](#application-layer-service-communication-with-amazon-vpc-lattice)를 사용하세요. 두 기능 모두 단일 서비스 네트워크를 공유할 수 있습니다.

VPC Resources 내에서 세그먼트의 호스트가 임시적이거나 미리 알 수 없는 경우에만 CIDR 범위 구성을 사용하세요. 다음과 같은 경우 서비스 네트워크를 통한 단일 또는 그룹 구성을 선호하세요. 많은 소비자가 하나의 연결을 공유해야 하는 경우(CIDR 범위는 서비스 네트워크에 참여할 수 없으므로 각 소비자에게 자체 터널 엔드포인트가 필요), 소비자가 운영하는 호스트에서 GENEVE 캡슐화를 실행할 수 없는 경우, 또는 워크로드에 인증 정책, 커스텀 도메인 이름, 또는 비TCP 프로토콜이 필요한 경우(터널 엔드포인트 경로는 이 중 어느 것도 제공하지 않음).

#### PrivateLink 엔드포인트 서비스에서 VPC Resources로 마이그레이션 {#migrating-from-privatelink-endpoint-services-to-vpc-resources}

오늘날 많은 팀이 리소스 앞에 NLB가 있는 PrivateLink 엔드포인트 서비스를 통해 TCP 리소스를 노출합니다. VPC Resources는 해당 패턴의 두 가지 제한 사항을 해결합니다.

* **동적 IP 백엔드**: RDS 페일오버 이벤트, Aurora 클러스터 엔드포인트, 또는 클러스터형 TCP 애플리케이션과 같이 IP가 변경되는 리소스는 NLB 뒤에 유지하기 어렵습니다. 리소스 구성은 RDS ARN 또는 DNS 이름을 직접 가리키고 NLB 및 타겟 그룹 작업 없이 백엔드가 이동함에 따라 따라갈 수 있습니다.
* **소비 확장**: PrivateLink 엔드포인트 서비스는 각 소비자 VPC가 자체 인터페이스 엔드포인트를 생성해야 합니다. 서비스 네트워크와 연결된 리소스 구성은 소비자가 이미 가지고 있는(또는 한 번 생성하는) 서비스 네트워크 연결을 통해 소비되므로, 새 소비자를 추가해도 VPC별 엔드포인트 구성이 필요하지 않습니다.

마이그레이션 경로:

1. 공급자 VPC에 리소스 게이트웨이를 생성하고 백엔드(RDS ARN, DNS 이름, 또는 IP 주소)를 가리키는 리소스 구성을 생성합니다.
2. 리소스 구성을 공급자의 도메인을 나타내는 서비스 네트워크와 연결하고 AWS RAM을 통해 소비자 계정과 공유합니다.
3. 소비자는 커스텀 도메인 이름을 사용하여 서비스 네트워크 연결을 통해 리소스에 접근합니다.
4. 모든 소비자가 마이그레이션되면 PrivateLink 엔드포인트 서비스와 NLB를 폐기합니다.

### VPC Lattice 서비스와 VPC Resources 결합 {#combining-vpc-lattice-services-and-vpc-resources}

서비스와 리소스는 동일한 서비스 네트워크 구성 요소에 존재하며, 서비스 네트워크와 연결된 소비자 VPC는 단일 연결을 통해 둘 다 접근할 수 있습니다. 이로 인해 자연스러운 파트너가 됩니다.

#### 일반적인 패턴: 비즈니스 도메인이 둘 다 노출하는 경우 {#typical-pattern-a-business-domain-exposes-both}

다음을 포함하는 `payments` 서비스 네트워크를 고려하세요.

* 여러 VPC Lattice **서비스** (ECS 및 Lambda로 지원되는 HTTP/HTTPS API): `payments-api`, `refunds-api`, `reporting-api`.
* 여러 VPC Lattice **리소스** (TCP 엔드포인트): `payments-db` (RDS), `payments-cache` (ElastiCache), 공급자 VPC에서 Direct Connect를 통해 접근 가능한 온프레미스 `fraud-detection` 시스템.

다른 계정의 소비자 VPC가 다음을 수행해야 합니다.

1. 트랜잭션 시작을 위해 `payments-api` 호출.
2. 보고를 위해 `payments-db`에서 읽기.
3. 플래그된 트랜잭션을 온프레미스 `fraud-detection` 시스템으로 전달.

단일 서비스 네트워크 연결로 소비자는 세 가지 모두에 접근합니다. 소비자는 공급자 VPC에 대한 네트워크 수준 연결이 필요 없고, 공급자의 데이터베이스 VPC 또는 온프레미스 네트워크와의 CIDR 중복을 걱정할 필요가 없으며, 서비스와 리소스 전반에 걸쳐 통합된 액세스 로깅을 받습니다.

### VPC Resources와 다른 네트워킹 서비스 결합 {#combining-vpc-resources-with-other-networking-services}

| 조합 | VPC Resources가 처리하는 것 | 다른 서비스가 처리하는 것 |
| --- | --- | --- |
| **VPC Resources + VPC Lattice 서비스** | 동일한 서비스 네트워크의 데이터베이스, 캐시, 온프레미스 엔드포인트에 대한 프라이빗 TCP 액세스 | 인증 정책 및 트래픽 관리를 포함한 HTTP/HTTPS/gRPC 서비스 통신 |
| **VPC Resources + AWS Cloud WAN** | 중복 CIDR에서도 특정 리소스에 대한 타겟화된 프라이빗 액세스 | 일반 트래픽, 세분화, 하이브리드 연결을 위한 VPC 간 라우팅 |
| **VPC Resources + Transit Gateway** | 모든 소비자 VPC에 TGW 어태치먼트 없이 소비자에게 특정 리소스 노출 | 전체 네트워크 수준 연결이 필요한 VPC를 위한 허브 앤 스포크 라우팅 |
| **VPC Resources + PrivateLink** | NLB 없이 IAM 인증 정책 및 액세스 로그를 포함한 TCP 리소스에 대한 프라이빗 액세스 | AWS 서비스를 위한 인터페이스 및 게이트웨이 엔드포인트 |
| **VPC Resources + Direct Connect / VPN** | 각 소비자 VPC로 하이브리드 연결을 확장하지 않고 공급자 VPC를 통해 온프레미스 리소스를 AWS 소비자에게 노출 | 공급자 VPC에서 종료되는 하이브리드 연결 |
| **VPC Resources + Amazon Bedrock AgentCore Gateway** | 리소스 게이트웨이를 VPC의 유일한 진입점으로 하여 에이전트 게이트웨이 타겟에서 MCP 서버 및 내부 API로의 프라이빗 액세스 | 에이전트 런타임, 도구 인증, OAuth ID 공급자 |

### 문서 {#documentation}

<div class="grid cards" markdown>

*   :material-file-document: **리소스 구성 문서**

    ---

    리소스 구성, 리소스 게이트웨이, 서비스 네트워크 연결, 커스텀 도메인 이름에 대한 전체 문서입니다.

    [:octicons-arrow-right-24: 문서](https://docs.aws.amazon.com/vpc-lattice/latest/ug/vpc-resources.html)

*   :material-dns: **커스텀 도메인 이름 및 프라이빗 DNS**

    ---

    소비자가 리소스 구성에 대한 프라이빗 DNS를 활성화하는 방법, 생성 후 해당 설정을 업데이트하는 방법, VPC Lattice가 프라이빗 호스팅 영역 재사용 및 이름 충돌을 처리하는 방법입니다.

    [:octicons-arrow-right-24: 문서](https://docs.aws.amazon.com/vpc-lattice/latest/ug/resource-configuration.html)

*   :material-file-document-outline: **리소스 게이트웨이 문서**

    ---

    리소스 게이트웨이 크기 조정, ENI당 IPv4 주소, 가용 영역 배치, 도메인 이름 타겟에 대한 DNS 확인, 공유 VPC 서브넷의 게이트웨이, 리소스 게이트웨이에 대한 CloudWatch 지표입니다.

    [:octicons-arrow-right-24: 문서](https://docs.aws.amazon.com/vpc-lattice/latest/ug/resource-gateway.html)

*   :material-school: **Amazon VPC Lattice 워크샵**

    ---

    리소스 게이트웨이 및 리소스 구성 설정을 포함하여 VPC Lattice 서비스와 VPC Resources를 모두 다루는 실습 워크샵입니다.

    [:octicons-arrow-right-24: 워크샵](https://catalog.workshops.aws/vpc-lattice/en-US)

*   :material-post: **Amazon VPC Lattice 블로그 게시물**

    ---

    서비스와 리소스를 모두 다루는 아키텍처 패턴 및 구현 가이드입니다.

    [:octicons-arrow-right-24: 블로그 게시물](https://aws.amazon.com/blogs/networking-and-content-delivery/category/networking-content-delivery/amazon-vpc-lattice/)

*   :material-file-document: **PrivateLink를 통한 네트워크 세그먼트**

    ---

    GENEVE 캡슐화 요구 사항, 터널을 통한 DNS 확인, 가용 영역 배치를 포함하여 CIDR 범위 구성에 대한 터널 엔드포인트 작동 방식입니다.

    [:octicons-arrow-right-24: 문서](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-cidr-ranges.html)

*   :material-file-document: **AgentCore Gateway VPC 이그레스**

    ---

    관리형 및 자체 관리형 모드, 라우팅 도메인, 프라이빗 인증 기관을 포함하여 Gateway 타겟이 VPC Lattice를 통해 프라이빗 MCP 서버 및 내부 API에 접근하는 방법입니다.

    [:octicons-arrow-right-24: Gateway 타겟을 위한 VPC 이그레스](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-vpc-egress.html)

</div>

## AWS Transit Gateway를 활용한 리전 허브 앤 스포크 {#regional-hub-and-spoke-with-aws-transit-gateway}

[AWS Transit Gateway](https://docs.aws.amazon.com/vpc/latest/tgw/what-is-transit-gateway.html)는 VPC, VPN 연결, Direct Connect 게이트웨이를 중앙 허브를 통해 상호 연결하는 검증된 리전 허브 앤 스포크 서비스입니다. 모든 VPC 쌍 간에 개별 피어링 연결을 생성하면 연결 수가 기하급수적으로 증가하지만, Transit Gateway를 사용하면 각 VPC가 허브에 한 번만 연결하고 Transit Gateway 라우팅 테이블을 통해 라우팅을 상속받습니다. 라우팅 테이블 조회는 목적지 기반으로 이루어지며, [정책 기반 라우팅(Policy-Based Routing)](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-policy-tables.html)은 추가 비용 없이 소스 및 목적지 CIDR, 포트, 프로토콜을 기준으로 플로우를 처리할 라우팅 테이블을 선택하는 선택적 분류 단계를 추가합니다. 조직에서 이미 Transit Gateway를 운영 중이라면 계속해서 견고한 기반으로 활용할 수 있으며, 글로벌 정책 기반 네트워크로 확장할 준비가 되면 AWS Cloud WAN과 통합할 수 있습니다.

**주요 기능**:

<div class="grid cards" markdown>

*   :material-hub: **리전 허브**

    ---

    리전당 단일 Transit Gateway로 최대 5,000개의 어태치먼트(VPC, VPN, Direct Connect, 피어링, Connect)를 상호 연결합니다.

*   :material-routes: **라우팅 테이블 및 정책 테이블**

    ---

    Transit Gateway당 여러 라우팅 테이블을 사용하여 네트워크를 격리된 도메인(예: 프로덕션, 개발, 공유 서비스)으로 분할합니다. 정책 테이블은 소스 및 목적지 CIDR, 포트, 프로토콜을 사용하여 플로우별로 라우팅 테이블을 선택하는 선착순 규칙을 추가합니다.

*   :material-earth: **리전 간 피어링**

    ---

    서로 다른 리전의 Transit Gateway가 AWS 글로벌 백본을 통해 피어링하며, 정적 경로로 피어링 간 전파 대상을 제어합니다.

*   :material-account-multiple: **AWS RAM을 통한 멀티 계정 공유**

    ---

    AWS Resource Access Manager를 사용하여 Transit Gateway를 계정 또는 전체 조직 단위(OU)에 걸쳐 공유합니다. 각 계정은 자체 VPC를 연결하고, 경로 관리는 중앙에서 유지됩니다.

*   :material-lan-connect: **VPN 및 Direct Connect 통합**

    ---

    Site-to-Site VPN과 Direct Connect 게이트웨이를 Transit Gateway에 직접 종료하여 동일한 허브를 통해 연결된 모든 VPC에서 하이브리드 연결에 접근할 수 있습니다.

*   :material-ip-network: **듀얼 스택 지원**

    ---

    VPC, VPN, Direct Connect, 피어링 어태치먼트 전반에 걸쳐 IPv4 및 IPv6 라우팅을 지원합니다.

</div>

### Transit Gateway 모범 사례 {#transit-gateway-best-practices}

#### 목적별 라우팅 테이블로 세분화 구성 {#build-segmentation-with-purpose-specific-route-tables}

Transit Gateway에서 기본 라우팅 테이블 연결 및 전파를 비활성화하고, 공유 어태치먼트의 자동 수락도 비활성화 상태로 유지합니다. 규모가 커지면 중앙 네트워킹 자동화가 각 계정 간 어태치먼트의 유효성을 검사하고, 승인 후 해당 역할에 맞는 라우팅 테이블에 연결하며, 해당 역할에 필요한 목적지만 전파해야 합니다. 분류할 수 없는 어태치먼트는 도달 가능성 없이 보류 중이거나 미연결 상태로 유지되어야 합니다. 이러한 기본값을 활성화된 상태로 두면 새로운 어태치먼트가 의도한 제어 게이트 없이 공유 라우팅 도메인에 합류하게 됩니다.

다음 제어를 함께 적용합니다:

| 제어 | 사용 방법 |
| --- | --- |
| **연결(Association)** | `production`, `non-production`, `shared-services`, `inspection`과 같은 경계에 대한 라우팅 테이블을 생성합니다. 각 어태치먼트를 역할에 따라 하나의 테이블에 연결합니다. 해당 테이블이 어태치먼트에서 도착하는 트래픽의 라우팅 방식을 결정합니다 |
| **선택적 전파(Selective propagation)** | 어태치먼트의 경로를 해당 어태치먼트에 도달해야 하는 소스의 테이블에만 전파합니다. 모든 어태치먼트를 모든 테이블에 전파하면 전체 연결(all-to-all connectivity)이 재현됩니다 |
| **정적 경로(Static routes)** | 선택된 CIDR만 경계를 넘어야 하는 경우 명시적 경로를 사용합니다. VPC 전파는 모든 VPC CIDR을 포함하므로, `100.64.0.0/10`과 같은 보조 범위가 로컬에 유지되거나 다른 곳과 겹칠 수 있는 경우 라우팅 가능한 범위에 정적 경로를 사용합니다. 해당 범위의 워크로드는 프라이빗 NAT 게이트웨이를 통해 다른 네트워크에 접근합니다([라우팅 가능한 공간을 작게 유지하고 라우팅 불가능한 공간을 자유롭게 사용](../foundation/cidr.md#keep-routable-space-small-and-spend-non-routable-space-freely) 참조) |
| **정책 기반 라우팅(Policy-Based Routing)** | 라우팅 테이블은 트래픽이 도착하는 어태치먼트를 기준으로 트래픽을 세분화합니다. 라우팅이 소스, 목적지, 포트, 프로토콜에 따라 달라져야 하는 경우 [정책 기반 라우팅](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-policy-tables.html)을 사용하여 플로우를 동일한 목적별 라우팅 테이블로 분류합니다 |

참여 계정은 VPC 어태치먼트를 요청하고 삭제할 수 있지만, Transit Gateway 소유자가 라우팅 테이블 연결을 제어합니다. [Organizations SCP 가드레일](../security/segmentation.md#use-scps-to-prevent-segmentation-bypass)을 사용하여 워크로드 어태치먼트 변경을 승인된 워크플로 내에서 유지하고, 네트워킹 계정의 라우팅 테이블 및 피어링 변경은 해당 배포 역할로 제한합니다.

#### 네트워크 함수 어태치먼트를 사용하여 검사 연결 {#attach-inspection-using-a-network-function-attachment}

Transit Gateway의 중앙 집중식 검사를 위한 기본 방식으로 [네트워크 함수 어태치먼트(network function attachment)](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-nf-fw.html)를 사용합니다. 이 방식은 Transit Gateway를 AWS Network Firewall 방화벽 또는 Gateway Load Balancer 엔드포인트 서비스에 직접 연결하고, 선택한 가용 영역에 어플라이언스 모드를 활성화한 상태로 엔드포인트를 생성합니다. AZ 간 검사를 방지하려면 Transit Gateway에 어태치먼트가 있는 모든 가용 영역을 선택합니다. 검사 VPC가 없으면 누락된 경로가 트래픽을 방화벽 우회로 보내거나 반환 경로를 끊을 수 있는 엔드포인트 라우팅 테이블이 존재하지 않습니다. Network Firewall과 Gateway Load Balancer 두 유형의 네트워크 함수 어태치먼트 모두 리소스 컨텍스트를 전달하므로, 방화벽 규칙이 IP 주소 대신 [VPC, 서브넷, 보안 그룹을 기준으로 매칭](../security/perimeter-inbound.md#write-firewall-rules-against-resource-context-on-transit-gateway-network-function-attachments)할 수 있습니다. 검사 VPC에 대한 VPC 어태치먼트는 이러한 컨텍스트를 전달하지 않습니다. 시간당 요금은 유형에 따라 다른 계정에 부과됩니다. Network Firewall 소유자는 방화벽 어태치먼트 비용을 부담하고, 어태치먼트 소유자는 Gateway Load Balancer 어태치먼트와 생성되는 엔드포인트 비용을 부담합니다([요금](https://aws.amazon.com/transit-gateway/pricing/)).

어태치먼트는 [정적 경로만 허용](https://docs.aws.amazon.com/vpc/latest/tgw/route-traffic-nf-attachment.html)하므로, 두 가지 라우팅 테이블 역할을 계획합니다. 어태치먼트에 대한 정적 기본 경로가 있는 스포크 라우팅 테이블과, 모든 워크로드 VPC로 돌아가는 경로가 있는 어태치먼트 연결 라우팅 테이블입니다. 듀얼 스택 네트워크에서는 `0.0.0.0/0` 옆에 `::/0`을 추가합니다. 이를 추가하지 않으면 IPv6 트래픽의 경로가 없거나 방화벽을 우회하게 됩니다.

다음의 경우 검사 VPC를 유지합니다:

* **해당 리전이 어태치먼트를 지원하지 않는 경우** ([가용성](https://aws.amazon.com/about-aws/whats-new/2026/11/transit-gateway-gwlb-integration/)).
* **Transit Gateway에 암호화 지원(Encryption Support)이 활성화된 경우**, Gateway Load Balancer 어태치먼트가 거부됩니다.

나머지 사항은 [Network Firewall 고려 사항](https://docs.aws.amazon.com/network-firewall/latest/developerguide/tgw-firewall-considerations.html)과 [Gateway Load Balancer 사전 요구 사항](https://docs.aws.amazon.com/vpc/latest/tgw/manage-nf-attachment-gwlb.html#prereq-nf-attachment-gwlb)을 확인합니다.

마이그레이션 시, 다른 방화벽 경로로 트래픽을 이동하면 진행 중인 연결이 중단될 수 있으므로 유지 관리 창에서 어태치먼트를 생성하고 경로를 이동합니다. 검사 VPC 어태치먼트는 마지막에 삭제합니다. 해당 어태치먼트를 여전히 가리키는 경로는 `blackhole` 상태가 되어 트래픽을 차단합니다.

#### 전용 네트워킹 계정에 배포하고 AWS RAM을 통해 공유 {#deploy-in-a-dedicated-networking-account-and-share-via-aws-ram}

Transit Gateway를 전용 네트워킹 계정에서 소유하고, 개별 계정이 아닌 OU 수준에서 조직 전체에 공유합니다. OU 수준에서 공유하면 OU에 새 계정이 추가될 때 자동으로 확장되며, 소유권을 중앙화하면 라우팅 테이블 변경을 한 곳에서 관리할 수 있습니다. 애플리케이션 계정은 자체 VPC를 연결하고, 네트워킹 팀이 라우팅을 제어합니다.

#### Transit Gateway 어태치먼트에 전용 `/28` 서브넷 사용 {#use-dedicated-28-subnets-for-transit-gateway-attachments}

Transit Gateway ENI 전용으로 각 가용 영역에 소규모 `/28` 서브넷을 생성합니다. 전용 서브넷은 NACL 및 Flow Logs 구성을 위해 어태치먼트 ENI를 예측 가능하게 유지하며, 작은 크기로 VPC CIDR에서 최소한의 주소 공간만 예약합니다.

#### 정책 규칙은 구체적인 것부터 광범위한 것 순으로 정렬하고, 항상 포괄 규칙으로 마무리 {#order-policy-rules-from-specific-to-broad-and-always-end-with-a-catch-all}

규칙은 오름차순으로 평가되며 첫 번째 일치가 적용되므로, 낮은 번호의 광범위한 규칙이 높은 번호의 더 구체적인 규칙을 가릴 수 있습니다. 나중에 번호를 다시 매기지 않고도 규칙을 삽입할 수 있도록 번호에 간격을 두고(100, 200, 300), 모든 것을 매칭하는 포괄 규칙으로 마무리합니다. 매칭되지 않은 트래픽은 차단되므로, 빈 정책 테이블은 전체 어태치먼트에 대한 블랙홀이 됩니다.

항목 할당량이 낮으므로 규칙 세트를 의도적인 예외로만 유지합니다. 정책 테이블을 Site-to-Site VPN 또는 Connect 어태치먼트에 연결하기 전에 라우팅 영향을 확인합니다. 연결하면 해당 BGP 피어에 대한 경로 광고가 중단되며, Direct Connect는 영향을 받지 않습니다. 고객 관리 항목은 Cloud WAN의 세그먼트 격리를 적용하는 읽기 전용 시스템 항목이 사용되는 Transit Gateway-Cloud WAN 피어링 어태치먼트에서는 지원되지 않습니다.

#### 처음부터 IPv6 계획 {#plan-for-ipv6-from-the-start}

Transit Gateway 어태치먼트에서 듀얼 스택을 활성화하고 IPv4 경로와 함께 IPv6 경로를 전파합니다. 어태치먼트가 구성된 후 IPv6를 추가하려면 모든 라우팅 테이블과 정책 규칙을 재검토해야 합니다. IPv4 전용 스티어링 규칙은 IPv6 트래픽과 매칭되지 않으며, 해당 트래픽은 포괄 규칙으로 넘어가 검사 경로를 자동으로 우회하게 됩니다.

#### Amazon CloudWatch 지표 및 Transit Gateway Flow Logs 활성화 {#enable-amazon-cloudwatch-metrics-and-transit-gateway-flow-logs}

최소한 Amazon CloudWatch에서 `BytesIn`, `BytesOut`, `PacketDropCountBlackhole`, `PacketDropCountNoRoute`를 추적합니다. 블랙홀 및 경로 없음 차단은 대부분 누락되거나 잘못된 라우팅 테이블 항목을 직접 가리킵니다. 정책 테이블을 사용하는 경우 `PacketDropCountNoPolicy`를 추가합니다. 이 지표는 트래픽이 정책 규칙과 매칭되지 않을 때 증가하며, 거의 항상 포괄 규칙 누락을 의미합니다. VPC별 Flow Logs뿐만 아니라 Transit Gateway 자체에서 [Transit Gateway Flow Logs](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-flow-logs.html)를 활성화하여 모든 어태치먼트의 트래픽을 단일 중앙 뷰로 확인합니다. 이는 인시던트 발생 시 각 VPC의 로그를 취합하는 것보다 빠르게 쿼리할 수 있습니다.

#### 리전 간 피어링의 Multipath Resilience는 트래픽이 정당화될 때만 활성화 {#turn-on-multipath-resilience-on-inter-region-peering-only-when-its-traffic-justifies-it}

리전 간 피어링 어태치먼트의 [Multipath Resilience](../foundation/regions-azs.md#cross-region-traffic-on-the-aws-backbone)는 모든 라우팅 테이블에서 피어링을 통과하는 모든 것을 복제하며, 데이터 처리 및 리전 간 데이터 전송 비용에 더해 전송된 데이터에 GB당 요금이 추가됩니다([Transit Gateway 요금](https://aws.amazon.com/transit-gateway/pricing/)). 동일한 두 Transit Gateway 간 피어링 어태치먼트의 [할당량](https://docs.aws.amazon.com/vpc/latest/tgw/transit-gateway-quotas.html)은 고정되어 있으므로, 동일한 쌍 간에 중요 트래픽과 대용량 트래픽을 분리할 수 없습니다. 적용 대상 어태치먼트의 대용량 트래픽도 SLA에 영향을 미칩니다. 단일 플로우가 SLA의 플로우당 속도 상한을 초과하는 분은 해당 경로의 모든 트래픽에 대해 측정되지 않습니다. 손실에 민감한 트래픽이 피어링 볼륨의 일부에 불과한 경우, Multipath Resilience가 적용된 [리전 간 VPC 피어링 연결](#use-peering-for-specific-justified-connections-not-as-a-backbone)을 사용하면 해당 VPC 쌍으로 제한할 수 있습니다. 각 측이 개별적으로 활성화하고 어느 쪽이든 비활성화할 수 있으므로, 배포 자동화에서 요청자의 설정만이 아닌 결합된 상태가 활성화되어 있는지 확인합니다.

### AWS Transit Gateway 사용 시기 {#when-to-use-aws-transit-gateway}

Transit Gateway는 적당한 수의 VPC와 계정에 걸쳐 리전 허브 앤 스포크 연결이 필요한 조직에 적합합니다. 설정이 간단하고 하이브리드 연결을 위한 VPN 및 Direct Connect와 통합됩니다.

다음의 경우 Transit Gateway를 고려합니다:

* 단일 리전 또는 소수의 리전 내에서 VPC를 연결하는 경우.
* 라우팅 테이블을 통한 세분화가 포함된 허브 앤 스포크 라우팅이 필요하거나, 목적지만이 아닌 소스, 포트, 프로토콜을 기반으로 포워딩 결정이 필요한 경우.
* 풍부한 참조 아키텍처 생태계와 기존 도구를 갖춘 검증된 서비스를 원하는 경우.
* VPC 어태치먼트와 동일한 허브에서 종료할 VPN 또는 Direct Connect 하이브리드 연결이 있는 경우.

#### AWS Cloud WAN을 검토해야 할 시기 {#when-to-start-looking-at-aws-cloud-wan}

Transit Gateway는 계속 완전히 지원되며 새로운 기능을 제공합니다. 정상적으로 작동하는 설정에서 마이그레이션할 긴급성은 없습니다. 멀티 리전 관리 복잡성이 증가하거나, 리전 전반에 걸쳐 일관되게 적용되는 정책 기반 세분화가 필요하거나, 개별 Transit Gateway 관리가 운영상 부담이 될 때 AWS Cloud WAN을 검토하기 시작합니다.

Cloud WAN은 기존 Transit Gateway와 피어링하므로, 도입은 한 번에 전환하는 방식이 아닌 점진적으로 이루어집니다. 전체 안내는 Cloud WAN 섹션의 [Transit Gateway에서 마이그레이션](#migrating-from-transit-gateway)을 참조합니다.

### AWS Transit Gateway와 다른 네트워킹 서비스 결합 {#combining-aws-transit-gateway-with-other-networking-services}

| 조합 | Transit Gateway 담당 | 다른 서비스 담당 |
| --- | --- | --- |
| **Transit Gateway + AWS Cloud WAN** | 마이그레이션 중 리전 허브 앤 스포크 라우팅(두 서비스가 나란히 실행) | 글로벌 정책 기반 네트워크 백본 |
| **Transit Gateway + VPC Lattice** | VPC 간 IP 수준 라우팅 | 인증 정책 및 트래픽 관리가 포함된 애플리케이션 계층 서비스 간 통신(HTTP/HTTPS/gRPC) |
| **Transit Gateway + VPC Resources** | 일반 트래픽을 위한 허브 앤 스포크 라우팅 | 모든 소비자 VPC에 Transit Gateway 어태치먼트 없이 특정 TCP 리소스에 대한 타겟 프라이빗 액세스 |
| **Transit Gateway + AWS PrivateLink** | VPC 간 라우팅 | AWS 서비스에 대한 프라이빗 액세스(게이트웨이/인터페이스 엔드포인트) 및 현재 프로덕션에서 가장 널리 배포된 조합 |
| **Transit Gateway + VPC Peering** | 대부분의 VPC를 위한 기본 네트워크 백본 | Transit Gateway 데이터 처리 요금을 피하기 위한 대용량 데이터 전송이 있는 특정 VPC 쌍의 직접 연결 |

### 문서 {#documentation}

<div class="grid cards" markdown>

*   :material-file-document: **AWS Transit Gateway 문서**

    ---

    어태치먼트, 라우팅 테이블, 피어링, 공유, 할당량을 다루는 전체 서비스 문서입니다.

    [:octicons-arrow-right-24: 문서](https://docs.aws.amazon.com/vpc/latest/tgw/what-is-transit-gateway.html)

*   :material-file-document-outline: **설계 모범 사례**

    ---

    라우팅 테이블 세분화, 어태치먼트 토폴로지, 운영 사례에 대한 공식 설계 지침입니다.

    [:octicons-arrow-right-24: 문서](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-best-design-practices.html)

*   :material-post: **AWS Transit Gateway 블로그 게시물**

    ---

    AWS Networking & Content Delivery 블로그의 아키텍처 안내, 기능 발표, 구현 가이드입니다.

    [:octicons-arrow-right-24: 블로그 게시물](https://aws.amazon.com/blogs/networking-and-content-delivery/category/networking-content-delivery/aws-transit-gateway/)

*   :material-currency-usd: **Transit Gateway 요금**

    ---

    어태치먼트 시간, GB당 데이터 처리, 리전 간 피어링 데이터 전송에 대한 요금입니다.

    [:octicons-arrow-right-24: 요금](https://aws.amazon.com/transit-gateway/pricing/)

*   :material-file-document: **Transit Gateway 피어링을 위한 Multipath Resilience**

    ---

    기존 리전 간 피어링 어태치먼트의 측별 설정, 상태, 변경 사항입니다.

    [:octicons-arrow-right-24: 문서](https://docs.aws.amazon.com/vpc/latest/tgw/enable-multipath-resilience-tgw.html)

</div>

## AWS PrivateLink를 통한 프라이빗 서비스 액세스 {#private-service-access-with-aws-privatelink}

[AWS PrivateLink](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html)는 소비자와 프로듀서 간에 프라이빗 IP 기반 네트워크를 확장하지 않고도 서비스에 대한 프라이빗 연결을 제공합니다. VPC 내에서 AWS 서비스 및 서드파티 SaaS에 액세스하거나, ENI 기반 엔드포인트를 통해 다른 계정에 자체 서비스를 노출하는 데 널리 사용되는 패턴입니다.

**주요 기능**:

<div class="grid cards" markdown>

*   :material-ethernet: **인터페이스 엔드포인트**

    ---

    VPC 서브넷에 ENI 기반으로 생성되는 엔드포인트로, AWS 서비스, AWS Marketplace의 서드파티 SaaS, 또는 다른 VPC 및 계정에서 호스팅되는 자체 서비스에 대한 프라이빗 액세스를 제공합니다. 각 엔드포인트는 VPC 내부에 프라이빗 IP를 할당받습니다.

*   :material-gate-open: **게이트웨이 엔드포인트**

    ---

    ENI 없이 AWS 네트워크를 통해 Amazon S3 또는 Amazon DynamoDB로 트래픽을 전달하는 라우팅 테이블 항목입니다. 생성 비용이 없으며, 해당 서비스에 대한 NAT 게이트웨이 데이터 처리 요금을 절감할 수 있습니다.

*   :material-server-network: **엔드포인트 서비스**

    ---

    Network Load Balancer 또는 Gateway Load Balancer를 앞단에 배치하여 자체 서비스를 다른 계정에 프라이빗으로 노출합니다. 소비자는 자신의 VPC에 인터페이스 엔드포인트를 생성하여 서비스에 접근합니다.

*   :material-shield-lock: **엔드포인트 정책**

    ---

    엔드포인트를 통해 액세스할 수 있는 IAM 주체, 리소스 또는 작업을 제한하는 리소스 기반 정책으로, 이를 지원하는 AWS 서비스에 적용되며 보안 그룹 외에 추가적인 방어 계층을 제공합니다. Network Load Balancer 뒤에 게시한 엔드포인트 서비스의 엔드포인트는 항상 전체 액세스를 허용합니다.

*   :material-dns: **프라이빗 DNS**

    ---

    인터페이스 엔드포인트는 AWS 서비스의 공개 DNS 이름을 재정의할 수 있어, 코드 변경 없이 애플리케이션이 프라이빗 경로를 투명하게 사용할 수 있습니다.

*   :material-ip-network: **듀얼 스택 지원**

    ---

    인터페이스 및 게이트웨이 엔드포인트는 호환 서비스에 대해 IPv4 및 IPv6 주소 지정을 지원합니다.

</div>

### VPC Lattice와 AWS PrivateLink의 관계 {#how-vpc-lattice-relates-to-aws-privatelink}

VPC Lattice는 PrivateLink 엔드포인트 서비스(VPC 간 및 계정 간 서비스 통신)와 동일한 사용 사례를 많이 다루지만, 더 높은 수준의 추상화를 통해 두 가지 기능으로 분리합니다. VPC Lattice **서비스**는 HTTP, HTTPS, gRPC 워크로드를 대상으로 하며, VPC Lattice **VPC 리소스**는 데이터베이스 및 온프레미스 엔드포인트와 같은 TCP 리소스를 대상으로 합니다.

| 항목 | PrivateLink 엔드포인트 서비스 | VPC Lattice 서비스 | VPC Lattice VPC 리소스 |
| -------- | ------------------------------- | ---------------------- | --------------------------- |
| 주요 사용 사례 | NLB를 통한 모든 TCP 프로토콜 | HTTP, HTTPS, gRPC 서비스 | TCP 리소스(데이터베이스, 온프레미스 엔드포인트, 서드파티 IP/DNS) |
| 추상화 수준 | 네트워크(ENI 기반) | 애플리케이션(서비스 기반) | 리소스(구성 + 리소스 게이트웨이) |
| 서비스 디스커버리 | 엔드포인트별 DNS | 관리형 서비스 디렉터리 | 리소스별 사용자 지정 도메인 이름 |
| 액세스 제어 | 소비자 엔드포인트의 보안 그룹, 공급자의 허용 주체 목록 및 연결 수락. 엔드포인트 정책은 엔드포인트 서비스에 적용되지 않음 | IAM 인증 정책 | IAM 인증 정책(서비스 네트워크 수준) |
| 트래픽 관리 | 없음(패스스루) | 가중치 기반 라우팅, 상태 확인, 라우팅 규칙 | 없음(패스스루) |
| 다중 대상 지원 | 단일 NLB/GWLB 백엔드 | 다중 대상 그룹(EC2, ECS, EKS, Lambda, ALB) | 구성당 단일 리소스 또는 그룹(IP, DNS, ARN) |
| CIDR 중복 | 허용 | 허용 | 허용(리소스 게이트웨이를 통해 NAT 처리) |
| 계정 간 모델 | 소비자 VPC당 엔드포인트 | RAM을 통해 공유되는 서비스 네트워크 | RAM을 통해 공유되는 서비스 네트워크 또는 리소스 구성 |
| 리전 간 | 공급자가 나열한 리전의 엔드포인트 서비스 및 지원되는 AWS 서비스에 대한 네이티브 리전 간 인터페이스 엔드포인트 | 네이티브 리전 간 액세스 없음; 서비스 네트워크는 리전 단위 | 네이티브 리전 간 액세스 없음; 리소스 구성은 리전 단위 |

새로운 HTTP/HTTPS/gRPC 서비스 간 통신에는 VPC Lattice 서비스가 더 완전한 솔루션을 제공합니다. 데이터베이스나 온프레미스 엔드포인트와 같은 TCP 리소스에 대한 새로운 프라이빗 액세스에는 VPC 리소스가 PrivateLink 엔드포인트 서비스 + NLB 패턴을 더 간단하고 정책 중심적인 대안으로 대체합니다. PrivateLink는 AWS 서비스에 프라이빗으로 액세스하는 경우(게이트웨이 및 인터페이스 엔드포인트)와 ENI 수준의 네트워크 통합이 필요하거나 워크로드 앞단에 NLB/GWLB의 완전한 유연성이 필요한 시나리오에서 여전히 적합한 선택입니다.

### AWS PrivateLink 모범 사례 {#aws-privatelink-best-practices}

#### Amazon S3 및 DynamoDB에 대한 게이트웨이 엔드포인트를 항상 배포하세요 {#always-deploy-gateway-endpoints-for-amazon-s3-and-dynamodb}

게이트웨이 엔드포인트는 생성 및 사용이 무료입니다. 규모나 환경에 관계없이 S3 또는 DynamoDB에 액세스하는 모든 VPC에 배포하세요. 라우팅 테이블 항목이 트래픽을 AWS 네트워크를 통해 전달하므로, 트래픽이 많은 이 서비스들에 대한 NAT 게이트웨이 데이터 처리 요금이 발생하지 않습니다. 활성화하는 데 단점이 없습니다.

#### VPC 외부에서의 액세스를 위해 S3 인터페이스 엔드포인트를 추가하세요 {#add-an-s3-interface-endpoint-for-access-from-outside-the-vpc}

Amazon S3용 게이트웨이 엔드포인트는 해당 엔드포인트를 가리키는 라우팅 테이블이 있는 VPC 내부의 리소스에서만 작동합니다. [S3 설명서](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)에 따르면 게이트웨이 엔드포인트는 온프레미스 네트워크, 다른 리전의 피어링된 VPC, 또는 Transit Gateway를 통한 액세스를 허용하지 않습니다. 게이트웨이 엔드포인트 권장 사항만 따르는 팀은 온프레미스, 피어링된 VPC, 또는 Transit Gateway 트래픽에 대한 프라이빗 S3 경로가 없어 해당 트래픽이 인터넷이나 NAT 게이트웨이로 폴백됩니다.

동일한 VPC 내에서 VPC 내부 S3 트래픽에는 게이트웨이 엔드포인트를, 외부에서 VPC로 들어오는 트래픽에는 S3 인터페이스 엔드포인트를 함께 사용하세요. 두 유형은 [하나의 VPC에서 공존](https://docs.aws.amazon.com/AmazonS3/latest/userguide/privatelink-interface-endpoints.html)할 수 있습니다. 인터페이스 엔드포인트를 추가할 때 다음 사항을 결정하세요.

* **이름 확인.** 인터페이스 엔드포인트는 S3 엔드포인트별 DNS 이름을 제공하므로, VPC 외부의 호출자는 해당 이름을 사용하거나 엔드포인트를 통해 표준 S3 이름을 확인해야 합니다. 온프레미스 클라이언트의 경우, Route 53 Resolver는 VPC 외부에서 접근할 수 없으므로 S3 DNS 쿼리를 Amazon Route 53 인바운드 Resolver 엔드포인트로 전달하세요. 인바운드 Resolver 엔드포인트만 인터페이스 엔드포인트의 프라이빗 DNS를 사용하도록 구성하면, VPC 내부 트래픽은 무료 게이트웨이 엔드포인트를 유지하면서 온프레미스 쿼리는 엔드포인트의 프라이빗 주소로 확인됩니다.
* **복원력 및 배치.** 엔드포인트 네트워크 인터페이스를 최소 두 개의 가용 영역에 배치하되, 각 영역의 인터페이스에 시간당 요금이 발생하므로 호출자가 존재하는 영역에만 배치하세요. 영역별 DNS 이름을 사용하면 필요한 경우 트래픽을 한 영역 내에 유지할 수 있습니다.
* **액세스 제어.** 엔드포인트 정책과 버킷 정책을 연결하세요. 엔드포인트 정책은 엔드포인트를 통해 호출자가 수행할 수 있는 작업을 제한하고, 버킷 정책은 [VPC 엔드포인트에 대한 S3 버킷 정책 예시](https://docs.aws.amazon.com/AmazonS3/latest/userguide/example-bucket-policies-vpc-endpoint.html)와 같이 요청이 엔드포인트를 통해 오도록 요구할 수 있습니다.
* **비용.** 인터페이스 엔드포인트는 시간당 및 GB당 요금이 발생하지만 게이트웨이 엔드포인트는 무료입니다. [AWS PrivateLink 요금](https://aws.amazon.com/privatelink/pricing/)을 참조하세요. 엔드포인트를 통해 대용량 트래픽을 라우팅하기 전에 경계를 넘는 데이터를 줄이세요. 온프레미스나 다른 리전에서 동일한 객체를 반복적으로 스트리밍하는 대신 컴퓨팅 근처에 데이터를 스테이징하거나 캐시하세요.
* **IPv6.** 엔드포인트를 사용하는 호출자에 맞게 IP 주소 유형을 선택하고, 듀얼 스택 호출자를 대상으로 테스트하세요.

게이트웨이 엔드포인트 앞에 HTTP 프록시 플릿을 구성하는 방식은 팀들이 대안으로 구축하는 방법이지만, 운영 오버헤드가 추가되고 클라이언트 변경이 필요하며 S3 트래픽을 인터넷이나 NAT 게이트웨이를 통해 라우팅하면 프라이빗 경로의 의미가 없어집니다. 인터페이스 엔드포인트를 사용하세요.

***핵심 인사이트:*** *게이트웨이 엔드포인트는 VPC 내부의 호출자를 위한 것입니다. 온프레미스, 피어링된 VPC, Transit Gateway 트래픽을 위해 동일한 VPC에 S3 인터페이스 엔드포인트를 추가하고, 먼저 경계를 넘는 데이터를 줄이세요.*

#### 자주 액세스하는 AWS 서비스에 인터페이스 엔드포인트를 사용하세요 {#use-interface-endpoints-for-frequently-accessed-aws-services}

NAT 게이트웨이를 통해 AWS API에 접근하는 패턴은 피해야 합니다. 모든 호출에 NAT 데이터 처리 요금이 발생하고, 경로가 프라이빗 네트워크 대신 공개 엔드포인트를 통과합니다. 워크로드가 정기적으로 호출하는 서비스(STS, KMS, ECR, Systems Manager, CloudWatch Logs)에 인터페이스 엔드포인트를 사용하고, 프라이빗 DNS를 활성화하여 코드 변경 없이 애플리케이션이 프라이빗 경로를 사용하도록 하세요.

핵심 설계 결정은 **분산형**(각 VPC가 자체 엔드포인트를 운영) 대 **중앙 집중식**(다른 VPC가 Transit Gateway, AWS Cloud WAN, 또는 피어링을 통해 접근하는 공유 엔드포인트 VPC로, DNS 확인을 위해 프라이빗 DNS 확인이 공유됨)입니다. 분산형이 올바른 기본값입니다. 엔드포인트가 각 VPC에 로컬로 존재하고, VPC 간 의존성이 없으며, 네트워킹이 단순하게 유지됩니다. 많은 소규모 VPC가 동일한 서비스에 소량의 호출을 하여 VPC당 엔드포인트 시간당 비용이 지배적인 경우에만 중앙 집중화하세요. 의미 있는 트래픽이 있는 VPC의 경우 VPC 간 데이터 전송 비용이 절감액을 상쇄하는 경우가 많습니다.

#### 여러 가용 영역에 엔드포인트를 배포하세요 {#deploy-endpoints-in-multiple-availability-zones}

고가용성을 위해 최소 두 개의 가용 영역에 엔드포인트 ENI를 생성하세요. 단일 가용 영역에만 국한된 엔드포인트는 해당 엔드포인트를 사용하는 모든 워크로드의 단일 장애 지점이 되며, 가용 영역에 문제가 발생하기 전까지는 이를 놓치기 쉽습니다.

#### 심층 방어를 위해 엔드포인트 정책을 사용하세요 {#use-endpoint-policies-for-defense-in-depth}

엔드포인트 정책을 지원하는 AWS 서비스의 인터페이스 및 게이트웨이 엔드포인트는 엔드포인트를 통해 액세스할 수 있는 주체, 리소스 또는 작업을 제한하는 리소스 기반 정책을 허용합니다. 호출자 측의 IAM 정책만으로도 원칙적으로 충분하더라도 액세스 범위를 제한하는 데 사용하세요. 일반적인 패턴은 S3 게이트웨이 엔드포인트를 자체 조직의 버킷으로 제한하여 서드파티 버킷으로의 우발적이거나 악의적인 데이터 전송을 차단하는 것입니다.

두 가지 제한 사항이 설계에 영향을 미칩니다. 모든 AWS 서비스가 엔드포인트 정책을 지원하는 것은 아니며, 지원하지 않는 서비스의 엔드포인트는 전체 액세스를 허용합니다. Network Load Balancer 뒤에 게시한 엔드포인트나 서드파티 SaaS 제공과 같이 AWS 서비스가 아닌 엔드포인트 서비스의 엔드포인트도 전체 액세스를 허용하므로, 소비자는 이를 제한하기 위해 엔드포인트 정책을 연결할 수 없습니다. 이러한 엔드포인트의 경우 엔드포인트 네트워크 인터페이스의 보안 그룹, 공급자의 허용 주체 목록 및 연결 수락, 그리고 애플리케이션 자체의 인증을 통해 액세스를 제어하세요. 지원되는 사례는 [엔드포인트 정책을 사용한 VPC 엔드포인트 액세스 제어](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-access.html)를 참조하세요.

#### 동일 리전 액세스를 우선시하고 리전 간 액세스는 신중한 예외로 사용하세요 {#prefer-same-region-access-and-use-cross-region-access-as-a-deliberate-exception}

PrivateLink는 리전 간 피어링, Transit Gateway, 또는 Cloud WAN 없이도 다른 리전의 엔드포인트 서비스에 접근할 수 있습니다. 공급자는 한 리전에서 서비스를 호스팅하고 사용 가능한 리전을 나열하며, 소비자는 인터페이스 엔드포인트를 생성할 때 서비스 리전을 선택합니다. 다른 리전의 소비자가 프라이빗으로 접근해야 하는 소수의 서비스에 이를 활용하세요. AWS 설명서에 따르면 리전 간 액세스보다 지연 시간과 비용이 낮으므로 가능한 경우 동일 리전 액세스를 우선시하세요. 소비자가 있는 각 리전에 서비스를 배포할 수 있는 공급자는 그렇게 해야 하며, 리전 간 액세스는 예외로 취급해야 합니다.

지원되는 리전, 가용 영역 및 설정은 변경될 수 있으므로 설계하기 전에 다음 항목을 확인하세요. [설명서](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-share-your-services.html#endpoint-service-cross-region)에 현재 값이 나열되어 있습니다.

| 확인 항목 | 중요한 이유 |
| --- | --- |
| **옵트인 리전** | 공급자(지원되는 리전의 경우)와 소비자(서비스 리전의 경우) 모두 먼저 옵트인 리전에 옵트인해야 합니다 |
| **가용 영역** | 일부 가용 영역은 리전 간 액세스를 지원하지 않으며, 공급자와 소비자가 동일한 영역을 사용할 필요는 없습니다. 공급자 영역은 Network Load Balancer에서 선택되므로 게시 전에 확인하세요 |
| **로드 밸런서 및 프로토콜 설정** | Network Load Balancer의 사용자 지정 TCP 유휴 타임아웃 또는 UDP 단편화는 리전 간 액세스를 사용할 수 없게 만듭니다 |
| **호스트 리전** | 호스트 리전은 지원되는 리전에서 제거할 수 없으며, 다른 리전을 제거하면 새 엔드포인트는 중단되지만 기존 엔드포인트는 영향을 받지 않습니다 |

PrivateLink는 리전 간이 아닌 가용 영역 간 장애 조치를 관리합니다. 리전 복원력을 위해 여러 리전에 엔드포인트 서비스를 배포하고, 각각에 리전 간 액세스를 활성화한 후 DNS에서 장애 조치를 수행하세요. 예를 들어 Amazon Route 53 상태 확인과 장애 조치 또는 지연 시간 레코드를 사용할 수 있습니다. 하나의 서비스 리전을 가리키는 소비자는 해당 리전이 장애가 발생했을 때 장애 조치가 없습니다.

기본적으로 IAM 엔터티는 엔드포인트 서비스를 여러 리전에서 사용 가능하게 하거나 리전 간으로 액세스할 수 없습니다. 리전 간 서비스를 게시하거나 소비하는 역할에만 `vpce:AllowMultiRegion` 권한 전용 작업을 부여하고, 서비스 제어 정책이 이를 거부하지 않는지 확인하세요. 두 가지 모두 허용해야 합니다. 서비스 제어 정책 또는 권한 경계에서 `ec2:VpceSupportedRegion` 및 `ec2:VpceServiceRegion` 조건 키를 사용하여 공급자가 나열할 수 있는 리전과 소비자가 선택할 수 있는 서비스 리전을 제한함으로써 리전 간 접근이 승인된 예외로 유지되도록 하세요.

인터페이스 엔드포인트는 동일한 권한 및 고려 사항으로 다른 리전의 [지원되는 AWS 서비스](https://docs.aws.amazon.com/vpc/latest/privatelink/aws-services-cross-region-privatelink-support.html)에도 접근할 수 있습니다.

이미 운영 중인 환경에 따라 리전 간 옵션을 선택하세요.

| 옵션 | 선택 시기 | 트레이드오프 |
| --- | --- | --- |
| **네이티브 PrivateLink 리전 간 액세스** | 하나 또는 소수의 TCP 서비스를 다른 리전에서 프라이빗으로 접근해야 하고, 해당 리전 간에 라우팅 백본을 운영하지 않거나 CIDR이 중복되는 경우 | 모든 GB에 리전 간 데이터 전송 요금 발생, 각 원격 리전에 대한 공급자 요금, 리전 간 장애 조치는 직접 구축해야 함 |
| **리전 간 네트워킹을 통한 공급자 리전의 PrivateLink** | 이미 리전 간에 [Cloud WAN](#policy-driven-network-management-with-aws-cloud-wan), [Transit Gateway 피어링](#regional-hub-and-spoke-with-aws-transit-gateway), 또는 [VPC 피어링](#targeted-point-to-point-connectivity-with-vpc-peering)을 운영하고 엔드포인트를 한 곳에 두고 싶은 경우 | 중복되지 않는 CIDR과 라우팅이 필요하며, 라우팅이 허용하는 모든 것으로 접근 범위가 확장됨 |
| **각 리전의 [VPC Lattice](#application-layer-service-communication-with-amazon-vpc-lattice)** | 워크로드가 HTTP, HTTPS, 또는 gRPC이고, ID 기반 인증 정책을 원하며, 소비자가 있는 모든 리전에서 서비스 네트워크를 운영할 수 있는 경우 | 네이티브 리전 간 액세스가 없으므로 다른 리전으로의 호출은 여전히 위의 두 옵션 중 하나를 사용해야 함 |

리전 간 액세스는 표준 엔드포인트 시간당 및 GB당 요금에 두 가지 추가 요금이 발생합니다. 인터페이스 엔드포인트 소유자는 트래픽 방향에 관계없이 모든 GB에 리전 간 데이터 전송 요금을 지불하고, 서비스 공급자는 활성 엔드포인트가 하나 이상 있는 각 원격 리전에 대해 엔드포인트 수에 관계없이 고정 시간당 요금을 지불합니다. 공급자와 소비자가 서로 다른 계정에 있는 일반적인 경우, 각 측은 청구서의 서로 다른 부분을 확인하게 됩니다. [AWS PrivateLink 요금](https://aws.amazon.com/privatelink/pricing/)을 참조하세요.

***핵심 인사이트:*** *리전 간 PrivateLink는 라우팅 백본이 필요 없지만, 동일 리전 액세스보다 비용이 더 들고 지연 시간이 증가하며, 리전 간 장애 조치는 직접 구축해야 합니다. 예외로 사용하고 IAM으로 제어하세요.*

### AWS PrivateLink 사용 시기 {#when-to-use-aws-privatelink}

AWS PrivateLink는 모든 AWS 환경에서 처음부터 관련이 있습니다.

* **Amazon S3 및 DynamoDB용 게이트웨이 엔드포인트**: 모든 VPC의 기본 설정입니다. 무료이며 해당 서비스에 대한 NAT 게이트웨이 데이터 처리를 제거합니다. VPC 내부의 호출자만 지원하므로, 외부에서 들어오는 트래픽에는 [S3 인터페이스 엔드포인트](#add-an-s3-interface-endpoint-for-access-from-outside-the-vpc)를 추가하세요.
* **AWS 서비스용 인터페이스 엔드포인트**: NAT 게이트웨이 없이 AWS API에 접근해야 하는 프라이빗 서브넷이 생기는 즉시 사용하세요.
* **서드파티 SaaS용 인터페이스 엔드포인트**: Marketplace 공급자가 PrivateLink를 통해 서비스를 노출하고 VPC에서 프라이빗 액세스를 원하는 경우.
* **엔드포인트 서비스(자체 서비스 노출)**: 알려진 소비자 계정 집합에 특정 서비스에 대한 프라이빗 액세스가 필요하고, 서비스가 NLB 또는 GWLB로 지원되며, 소비자 VPC에서 ENI 수준 통합이 필요한 경우.

새로운 계정 간 서비스 간 패턴에는 먼저 VPC Lattice를 평가하세요. HTTP/HTTPS/gRPC 서비스의 경우 VPC Lattice 서비스는 PrivateLink 엔드포인트 서비스가 기본적으로 제공하지 않는 인증 정책, 트래픽 관리, 다중 대상 지원을 제공합니다. TCP 리소스에 대한 프라이빗 액세스에는 먼저 VPC 리소스를 평가하여 리소스 앞에 NLB를 실행하고 유지 관리할 필요성을 없애고 서비스 네트워크 수준에서 액세스 로그를 확보하세요.

### AWS PrivateLink와 다른 네트워킹 서비스 결합 {#combining-aws-privatelink-with-other-networking-services}

| 조합 | AWS PrivateLink 담당 | 다른 서비스 담당 |
| --- | --- | --- |
| **AWS PrivateLink + AWS Cloud WAN** | 각 VPC 내에서 AWS 서비스 및 서드파티 SaaS에 대한 프라이빗 액세스 | VPC 간 라우팅 및 세분화 |
| **AWS PrivateLink + Transit Gateway** | AWS 서비스에 대한 프라이빗 액세스 및 공유 내부 서비스 노출; 현재 프로덕션에서 가장 널리 배포된 조합 | VPC 간 허브 앤 스포크 라우팅 |
| **AWS PrivateLink + VPC Lattice** | AWS 서비스 액세스(게이트웨이 및 인터페이스 엔드포인트) | 자체 서비스 간 통신(VPC Lattice 서비스를 통한 HTTP/HTTPS/gRPC, VPC 리소스를 통한 TCP) |
| **AWS PrivateLink + VPC 피어링** | 각 피어링된 VPC에서 독립적으로 유지되는 로컬 AWS 서비스 액세스 | 두 VPC 간의 직접 IP 연결 |

### 설명서 {#documentation}

<div class="grid cards" markdown>

*   :material-file-document: **AWS PrivateLink 설명서**

    ---

    인터페이스 엔드포인트, 게이트웨이 엔드포인트, 엔드포인트 서비스 및 엔드포인트 정책을 다루는 전체 서비스 설명서입니다.

    [:octicons-arrow-right-24: 설명서](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html)

*   :material-post: **AWS PrivateLink 블로그 게시물**

    ---

    AWS Networking & Content Delivery 블로그의 아키텍처 패턴, 기능 발표 및 구현 가이드입니다.

    [:octicons-arrow-right-24: 블로그 게시물](https://aws.amazon.com/blogs/networking-and-content-delivery/category/networking-content-delivery/aws-privatelink/)

*   :material-currency-usd: **AWS PrivateLink 요금**

    ---

    게이트웨이 엔드포인트는 무료입니다. 인터페이스 엔드포인트는 가용 영역당 시간당 요금과 GB당 데이터 처리 요금이 발생합니다. 엔드포인트 서비스는 NLB/GWLB 외에 별도의 PrivateLink 요금이 없습니다.

    [:octicons-arrow-right-24: 요금](https://aws.amazon.com/privatelink/pricing/)

</div>

## VPC Peering을 활용한 특정 지점 간 연결 {#targeted-point-to-point-connectivity-with-vpc-peering}

[VPC Peering](https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html)은 두 VPC 간에 직접 네트워크 연결을 생성하여, 마치 두 VPC가 동일한 네트워크에 속한 것처럼 프라이빗 IPv4 또는 IPv6 주소를 통해 트래픽이 흐르도록 합니다. 이는 가장 단순한 VPC 간 연결 옵션으로, 특정하고 타당한 이유가 있는 VPC 쌍에 적합한 선택입니다. 그러나 기본 연결 전략으로 삼아서는 안 됩니다. 피어링 연결 수는 VPC 수에 따라 기하급수적으로 증가하며, 피어링은 비전이적(non-transitive)이므로 기본 연결 모델로는 확장성이 없습니다.

**주요 기능**:

<div class="grid cards" markdown>

*   :material-arrow-left-right: **VPC 간 직접 연결**

    ---

    동일 계정, 다른 계정, 또는 다른 리전에 있는 두 VPC 간의 일대일 연결입니다. 기존 VPC 인프라를 활용하며, 별도의 게이트웨이나 어플라이언스가 필요하지 않습니다.

*   :material-speedometer: **대역폭 병목 없음**

    ---

    트래픽은 중간 홉 없이 AWS 백본을 통해 전달되며, 인스턴스 자체가 처리할 수 있는 범위 외에 연결별 대역폭 제한이 없습니다. 인스턴스 네트워크 한계에 근접하는 워크로드에 적합합니다.

*   :material-cash-off: **시간당 요금 또는 데이터 처리 요금 없음**

    ---

    동일 리전 피어링은 시간당 연결 요금과 데이터 처리 요금이 없으며, 표준 AZ 간 데이터 전송 요금만 적용됩니다. 리전 간 피어링은 리전 간 데이터 전송 요금만 발생합니다.

*   :material-earth: **동일 리전 또는 리전 간 연결**

    ---

    피어링은 리전 내, 리전 간, 계정 간 모두 지원됩니다. 리전 간 피어링 트래픽은 AWS 글로벌 백본을 통해 전달됩니다.

*   :material-link-variant-off: **비전이적(Non-transitive)**

    ---

    VPC A가 VPC B와 피어링되고, VPC B가 VPC C와 피어링되더라도, VPC A는 VPC B를 통해 VPC C에 도달할 수 없습니다. 통신이 필요한 각 쌍마다 별도의 피어링 연결이 필요합니다.

*   :material-ip-network-outline: **CIDR 중복 불가**

    ---

    피어링된 VPC는 CIDR 블록이 겹쳐서는 안 됩니다. 이로 인해 CIDR 중복을 피하기 어려운 환경에서는 범용 백본으로 피어링을 활용하는 데 제약이 생깁니다.

*   :material-shield-account: **보안 그룹 참조**

    ---

    동일 리전 피어링에서는 피어 VPC의 보안 그룹을 자신의 규칙에서 참조할 수 있습니다. 이를 통해 IP 기반 규칙 없이 ID 방식의 액세스 제어가 가능합니다.

*   :material-ip-network: **듀얼 스택 지원**

    ---

    동일 리전 및 리전 간 연결 모두에서 IPv4와 IPv6 피어링을 지원합니다.

</div>

### VPC Peering 모범 사례 {#vpc-peering-best-practices}

#### 피어링은 특정하고 타당한 연결에만 사용하고, 백본으로 사용하지 않기 {#use-peering-for-specific-justified-connections-not-as-a-backbone}

VPC Peering의 비전이적 특성으로 인해 연결 수는 기하급수적으로 증가합니다. 10개의 VPC를 풀 메시로 연결하려면 45개의 피어링 연결이 필요하며, 각 연결마다 양쪽 VPC에 라우팅 테이블 항목이 추가됩니다. 소수의 VPC를 초과하는 경우에는 Transit Gateway 또는 Cloud WAN이 선형적으로 확장되는 중앙 집중식 관리를 제공합니다.

특정 VPC 쌍에 전용 연결이 정당화될 때 피어링을 선택하세요:

* **비용.** 피어링은 데이터 처리 요금이 없으므로, 데이터베이스 복제와 같이 대용량 트래픽을 주고받는 VPC 쌍의 경우 Transit Gateway나 Cloud WAN에서 발생하는 대용량 플로우에 대한 요금을 피할 수 있습니다.
* **지연 시간.** 트래픽이 Transit Gateway나 Core Network Edge를 거치지 않고 두 VPC 사이를 직접 오갑니다.
* **단일 애플리케이션 쌍을 위한 [멀티패스 복원력](../foundation/regions-azs.md#cross-region-traffic-on-the-aws-backbone).** 리전 간 피어링은 멀티패스 복원력을 적용할 수 있는 가장 좁은 범위이므로, 두 리전 간의 다른 모든 트래픽에 대한 GB당 요금([Amazon VPC 요금](https://aws.amazon.com/vpc/pricing/))을 피할 수 있습니다. 양쪽 모두 이를 활성화하고, IPv4 및 IPv6에 대해 허브 경로보다 더 구체적인 피어 경로를 추가해야 합니다. 그렇지 않으면 트래픽은 보호되지 않는 허브 경로를 통해 전달됩니다. 피어링은 중앙 집중식 검사를 우회하므로, 두 VPC 내부에서 검사를 수행하세요.

VPC를 연결하는 기본 방법으로 피어링을 선택하지 마세요.

#### 모든 피어링 연결 문서화 {#document-every-peering-connection}

각 피어링이 존재하는 이유, 양쪽을 소유한 팀, 전달하는 트래픽을 명확히 기록하세요. 피어링 연결은 시간이 지남에 따라 조용히 누적되며, 문서화가 없으면 안전하게 폐기하기 어려워집니다. 연결별로 간략한 사유를 작성하고 연간 검토하면 메시를 건전하게 유지할 수 있습니다.

#### 필요한 특정 CIDR 범위로만 경로 제한 {#restrict-routes-to-the-specific-cidr-ranges-needed}

피어링 연결에 경로를 추가할 때는 피어 VPC 전체 CIDR이 아닌, 실제로 도달해야 하는 CIDR 범위만 추가하세요. 이렇게 하면 어느 한쪽 네트워크가 변경될 경우 장애 반경을 제한하고, 피어링이 실제로 전달하는 범위를 줄일 수 있습니다.

#### 동일 리전 피어링에서 보안 그룹 참조 활용 {#use-security-group-referencing-in-same-region-peering}

동일 리전 피어링에서는 피어 VPC의 보안 그룹을 자신의 규칙에서 참조할 수 있습니다. 이를 통해 피어 VPC의 CIDR 대신 "VPC A에서 태그 X를 가진 인스턴스"로 액세스 범위를 지정할 수 있으며, 이는 더 좁은 범위이면서 IP 변경에도 안정적입니다.

#### VPC Flow Logs로 모니터링 {#monitor-with-vpc-flow-logs}

피어링 양쪽 끝의 서브넷에 Flow Logs를 활성화하세요. VPC 간 트래픽 패턴은 인시던트 발생 후 재구성하려 할 때보다 로그가 이미 준비되어 있을 때 훨씬 쉽게 조사할 수 있습니다.

#### IPv6 계획 수립 {#plan-for-ipv6}

어느 한쪽 VPC가 IPv6를 사용한다면, 피어링 연결에 IPv4와 함께 IPv6 경로도 구성하세요. 기존 피어링 연결에 IPv6를 활성화하는 것은 간단하지만, 생성 시점에 미리 계획하면 더 쉽게 올바르게 설정할 수 있습니다.

### VPC Peering 사용 시기 {#when-to-use-vpc-peering}

VPC Peering은 소수의 특정하고 타당한 연결에 적합합니다. 다음과 같은 경우에 올바른 선택입니다:

* 두 VPC 간에 대용량 데이터를 교환하며 Transit Gateway 또는 AWS Cloud WAN 데이터 처리 요금을 피하고 싶을 때.
* 중간 홉 없이 두 특정 VPC 간에 가능한 가장 낮은 지연 시간이 필요할 때.
* 메시로 확장되지 않을 소수의 VPC로 구성된 단순한 토폴로지를 가질 때.
* 리전 간에 기본 VPC와 재해 복구 VPC를 연결하면서, 단일 쌍을 위해 Transit Gateway 피어링이나 AWS Cloud WAN의 운영 오버헤드를 원하지 않을 때.
* 단일 애플리케이션 쌍에 리전 간 [멀티패스 복원력](../foundation/regions-azs.md#cross-region-traffic-on-the-aws-backbone)이 필요하고, Transit Gateway 피어링이나 Cloud WAN 리전 쌍에 이를 활성화하면 두 리전 간의 다른 모든 트래픽에도 요금이 부과될 때.

소수 이상의 VPC를 연결할 것으로 예상된다면 VPC Peering을 중심으로 연결 전략을 구성하지 마세요. 관리 오버헤드와 전이적 라우팅 부재로 인해 기본 연결 모델로는 비실용적이며, 대규모로 피어링을 시작한 대부분의 조직은 결국 Transit Gateway 또는 AWS Cloud WAN으로 마이그레이션하게 됩니다.

### VPC Peering과 다른 네트워킹 서비스 조합 {#combining-vpc-peering-with-other-networking-services}

| 조합 | VPC Peering 담당 | 다른 서비스 담당 |
| --- | --- | --- |
| **VPC Peering + AWS Cloud WAN** | 특정 VPC 쌍 간의 직접 연결(예: 백본의 데이터 처리 요금을 피하기 위한 고처리량 데이터베이스 복제) | 정책 기반 세분화를 갖춘 기본 네트워크 백본 |
| **VPC Peering + Transit Gateway** | 대용량 데이터 전송이 있는 특정 VPC 쌍 간의 직접 연결로 Transit Gateway 데이터 처리 우회 | 나머지 네트워크를 위한 허브 앤 스포크 라우팅 |
| **VPC Peering + VPC Lattice** | 두 피어링된 VPC 간의 직접 IP 수준 트래픽 | 피어링과 독립적으로 VPC Lattice 데이터 플레인을 통한 서비스 및 리소스 통신 |
| **VPC Peering + AWS PrivateLink** | 두 VPC 간의 직접 IP 연결 | 각 피어링된 VPC에서 독립적으로 유지되는 로컬 PrivateLink 엔드포인트 |

### 문서 {#documentation}

<div class="grid cards" markdown>

*   :material-file-document: **VPC Peering 문서**

    ---

    피어링 연결 생성, 라우팅 테이블 업데이트, 제한 사항, 보안 그룹 참조를 다루는 전체 문서입니다.

    [:octicons-arrow-right-24: 문서](https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html)

*   :material-file-document: **VPC 피어링을 위한 멀티패스 복원력**

    ---

    리전 간 VPC 피어링 연결에서의 측별 설정, 상태, 계정 간 수락에 대한 내용입니다.

    [:octicons-arrow-right-24: 문서](https://docs.aws.amazon.com/vpc/latest/peering/enable-multipath-resilience-peering.html)

*   :material-file-document-outline: **피어링 제한 사항**

    ---

    비전이성 및 CIDR 중복 규칙을 포함한 VPC Peering의 명시적 한계와 제약 사항입니다.

    [:octicons-arrow-right-24: 문서](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-basics.html#vpc-peering-limitations)

</div>

## 연결 스택 구축 {#building-your-connectivity-stack}

실제 AWS 네트워크는 여러 연결 서비스를 조합하여 구성합니다. 단일 옵션을 선택하는 것이 아니라, 각 서비스가 가장 큰 가치를 제공하는 계층에서 동작하는 연결 스택을 구축하세요.

이 페이지에서 다루는 서비스들은 서로 경쟁하는 대안이 아니라 상호 보완적인 계층입니다.

![세 가지 계층으로 구성된 연결 스택: 애플리케이션 및 리소스 계층(VPC Lattice, VPC Resources, PrivateLink), 네트워크 계층(Cloud WAN, Transit Gateway), 그리고 특정 연결(VPC Peering)](../assets/connectivity/connectivity-stack.png)
/// caption
연결 스택 — [Drawio 소스](../assets/connectivity/connectivity-stack.drawio)
///

### 신규 환경 {#new-environments}

새로운 멀티 계정 AWS 네트워크를 구축하는 조직은 처음부터 확장성을 고려하여 설계된 서비스로 시작할 수 있습니다.

1. **네트워크 백본**: AWS Cloud WAN은 처음부터 리전과 계정 전반에 걸쳐 중앙 집중식 정책 기반 네트워크 관리를 제공하므로, 나중에 개별 Transit Gateway를 연결하는 수고를 덜 수 있습니다.
2. **서비스 통신**: VPC Lattice 서비스를 사용하면 애플리케이션 팀이 네트워크 수준의 변경을 기다리지 않고도 VPC 및 계정 간에 IAM 인증 정책과 트래픽 관리를 적용하여 HTTP/HTTPS/gRPC 워크로드를 연결할 수 있습니다.
3. **프라이빗 리소스 액세스**: VPC Resources는 데이터베이스, 캐시, 온프레미스 엔드포인트를 서비스 네트워크를 통해 소비자 VPC 및 계정에 노출합니다. 중복 CIDR을 지원하며 유지 관리할 NLB가 필요 없습니다(단일, 그룹, ARN 구성의 경우. CIDR 범위 구성은 서비스 네트워크가 아닌 터널 엔드포인트를 통해 직접 연결됩니다).
4. **AWS 서비스 액세스**: 모든 VPC에 S3 및 DynamoDB용 PrivateLink 게이트웨이 엔드포인트(무료)를 구성하고, 프라이빗 서브넷에 자주 사용하는 AWS 서비스용 인터페이스 엔드포인트를 추가합니다. 온프레미스, 피어링된 VPC, 또는 Transit Gateway 트래픽에 프라이빗 S3 경로가 필요한 경우에는 [S3 인터페이스 엔드포인트](#add-an-s3-interface-endpoint-for-access-from-outside-the-vpc)를 사용합니다.
5. **특정 연결**: 직접적인 저지연 또는 고처리량 통신이 필요한 특정 VPC 쌍에는 VPC Peering을 사용합니다.

### 기존 환경 {#existing-environments}

Transit Gateway와 PrivateLink를 운영 중인 조직은 교체할 필요 없이 기존 기반을 그대로 활용할 수 있습니다.

1. **Transit Gateway**는 완전히 지원되며 충분한 기능을 제공합니다. 라우팅 테이블 세분화 및 모니터링 최적화에 집중하고, 어태치먼트를 재구성하지 않고도 선택적 검사나 소스 기반 경로 선택이 필요한 경우 정책 테이블을 검토하세요. 멀티 리전 관리 복잡성이 증가하면 AWS Cloud WAN 도입을 고려하세요. AWS Cloud WAN은 기존 Transit Gateway와 피어링되므로, 현재 연결을 중단하지 않고 점진적으로 도입할 수 있습니다.
2. **PrivateLink** 게이트웨이 및 인터페이스 엔드포인트는 네트워크 연결 방식에 관계없이 AWS 서비스 액세스에 적합한 패턴입니다.
3. **VPC Lattice 서비스**는 기존 PrivateLink 엔드포인트 서비스와 함께 새로운 HTTP/HTTPS/gRPC 서비스 간 통신에 도입할 수 있습니다. 이미 동작 중인 서비스는 마이그레이션이 필요하지 않습니다.
4. **VPC Resources**는 TCP 리소스(데이터베이스, 메시지 브로커, 온프레미스 엔드포인트)를 앞단에 두는 PrivateLink 엔드포인트 서비스의 자연스러운 대체 수단입니다. 기존 엔드포인트 서비스와 함께 리소스 구성을 생성하고, 소비자를 전환한 후 마이그레이션이 완료되면 NLB 기반 엔드포인트 서비스를 폐기하는 방식으로 점진적으로 마이그레이션하세요.
