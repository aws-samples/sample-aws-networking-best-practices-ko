# 경계 제어 {#perimeter-controls}

!!! info "사전 요구 사항"
    이 섹션은 [Amazon VPC](../foundation/vpc.md), [서브넷](../foundation/subnets.md), [인터넷 연결](../connectivity/internet.md)에 대한 이해를 전제로 합니다. AWS 네트워킹 기초가 처음이라면 해당 항목을 먼저 검토하세요.

경계 제어는 승인되지 않은 인바운드 액세스로부터 네트워크 경계를 보호합니다. AWS에서 경계는 엣지에 위치한 단일 방화벽이 아니라, 글로벌 엣지 네트워크부터 개별 탄력적 네트워크 인터페이스에 이르기까지 스택의 여러 계층에서 동작하는 일련의 계층형 제어로 구성됩니다. 각 계층은 고유한 역할을 담당하며, 모든 계층의 조합이 심층 방어(defense in depth)를 실현합니다. 단일 계층에만 의존하는 것은 설계 결함입니다. 목표는 한 계층의 잘못된 구성을 다른 계층이 포착할 수 있도록 제어를 중첩하는 것입니다.

핵심 아키텍처 결정은 어떤 경계 제어를 사용할지가 아닙니다. 여러 제어를 동시에 사용하게 됩니다. 중요한 것은 계정과 VPC 전반에 걸쳐 이를 어떻게 구성할지입니다. 멀티 계정 환경에서는 AWS Firewall Manager를 통한 중앙 집중식 정책 관리로 일관된 기준선을 보장하는 한편, 적용 지점 자체는 워크로드 VPC 전반에 분산됩니다. 이처럼 정책 정의와 정책 적용을 분리하는 것이 운영 병목 없이 경계 보안을 확장 가능하게 만드는 핵심입니다.

이 페이지는 인바운드 트래픽을 보호하는 제어를 다룹니다. 아웃바운드 필터링 및 이그레스 제어는 [아웃바운드 제어](outbound.md)를 참조하세요. 워크로드 간 내부 세분화는 [네트워크 세분화](segmentation.md)를 참조하세요.

![엣지(CloudFront, WAF, Shield, Global Accelerator)부터 VPC 경계(Network Firewall, GWLB, NACLs), 서브넷(보안 그룹), 리소스(ENI)까지 심층 방어를 보여주는 경계 제어 계층](../assets/security/perimeter-layers.png)
/// caption
경계 제어 계층 — [Drawio 소스](../assets/security/perimeter-layers.drawio)
///

트래픽은 이 계층들을 순서대로 통과하며 내부로 흐릅니다. 인터넷에서 들어오는 요청은 먼저 엣지(CloudFront, Shield, Global Accelerator)에 도달한 후, VPC로 진입하여 Network Firewall 또는 GWLB 기반 검사를 거치고, 서브넷 경계의 Network ACL을 통과한 뒤, 최종적으로 대상 리소스의 ENI에 연결된 보안 그룹에 도달합니다. 각 계층은 독립적으로 트래픽을 차단할 수 있으며, 어느 계층에서든 차단된 패킷은 그 아래 계층에 도달하지 못합니다.

## 주요 기능 {#key-capabilities}

<div class="grid cards" markdown>

*   :material-shield-lock: **보안 그룹 — 스테이트풀, 인스턴스 수준**

    ---

    VPC 내 모든 ENI에 적용되는 기본 액세스 제어 메커니즘입니다. 스테이트풀 평가 방식으로 인해 반환 트래픽이 자동으로 허용됩니다. 규칙은 CIDR 블록, 접두사 목록, 또는 다른 보안 그룹을 참조하므로 IP 관리 없이 ID 기반 액세스 패턴을 구현할 수 있습니다.

*   :material-wall: **네트워크 ACL — 스테이트리스, 서브넷 수준**

    ---

    서브넷 경계에서 적용되는 심층 방어(defense-in-depth) 계층입니다. 스테이트리스 평가 방식이므로 인바운드 및 아웃바운드 트래픽 모두를 명시적으로 허용해야 합니다. 네트워크 ACL은 기본 액세스 제어 수단이 아닌, 광범위한 거부 규칙을 위한 안전망으로 활용하세요.

*   :material-web: **AWS WAF — L7 애플리케이션 보호**

    ---

    CloudFront, ALB, API Gateway, AppSync에서 HTTP/HTTPS 요청을 검사합니다. 관리형 규칙 그룹은 OWASP Top 10, 봇 제어, IP 평판을 다룹니다. 커스텀 규칙으로 애플리케이션별 로직과 속도 제한을 처리할 수 있습니다.

*   :material-shield-alert: **AWS Shield — DDoS 보호**

    ---

    Shield Standard는 모든 공개 AWS 엔드포인트에 자동으로 무료 적용됩니다. Shield Advanced는 실시간 가시성, DDoS 대응팀(DDoS Response Team) 액세스, 비용 보호, 그리고 고가용성 워크로드를 위한 사전 대응 지원을 추가로 제공합니다.

*   :material-fire: **AWS Network Firewall — 관리형 VPC 검사**

    ---

    VPC 수준에서 스테이트풀 및 스테이트리스 패킷 검사를 수행합니다. Suricata 호환 IPS 규칙, 도메인 필터링, 프로토콜 탐지를 지원합니다. 전용 서브넷에 방화벽 엔드포인트로 배포되며 VPC 라우팅 테이블과 통합됩니다.

*   :material-server-network: **Gateway Load Balancer — 서드파티 어플라이언스 삽입**

    ---

    GENEVE 캡슐화를 사용하여 서드파티 방화벽 어플라이언스(Palo Alto, Fortinet, Check Point)를 트래픽 경로에 투명하게 삽입합니다. 조직에서 특정 벤더 기능이 필요하거나 기존 어플라이언스 투자 자산이 있는 경우에 활용하세요.

</div>

## 모범 사례 {#best-practices}

### 보안 그룹 {#security-groups}

#### 워크로드 ID를 기준으로 보안 그룹을 설계하세요. IP 주소 기준이 아닙니다 {#design-security-groups-around-workload-identity-not-ip-addresses}

보안 그룹은 다른 보안 그룹을 소스로 참조하는 기능을 지원합니다. 이것이 보안 그룹의 가장 강력한 기능이며, 동시에 가장 많이 활용되지 않는 기능이기도 합니다. `10.0.1.0/24`(무엇이든 포함할 수 있는 서브넷 CIDR)를 허용하는 대신, `sg-frontend` 보안 그룹을 허용하세요. 이렇게 하면 ID 기반 액세스 모델이 만들어집니다. "이 IP 범위가 저 IP 범위에 접근할 수 있다"가 아니라 "프론트엔드 계층이 백엔드 계층에 접근할 수 있다"는 방식입니다. 인스턴스가 확장되거나, 이동하거나, 교체되더라도 규칙을 업데이트하지 않고도 액세스 모델이 유지됩니다.

실제로 이는 목적별 보안 그룹(`sg-web-alb`, `sg-app-tier`, `sg-database`, `sg-cache`)을 만들고, 서로를 참조하는 규칙을 작성하는 것을 의미합니다. ALB 보안 그룹은 인터넷으로부터의 인바운드 HTTPS를 허용하고, 앱 계층 보안 그룹은 `sg-web-alb`에서 오는 인바운드 트래픽만 허용하며, 데이터베이스 보안 그룹은 `sg-app-tier`에서 오는 인바운드만 허용합니다. CIDR 관리도 없고, 인스턴스가 변경될 때 규칙을 업데이트할 필요도 없습니다.

#### 최소 권한을 적용하세요 — 기본적으로 거부하고, 명시적으로 허용하세요 {#apply-least-privilege-deny-by-default-allow-explicitly}

보안 그룹은 기본적으로 모든 인바운드 트래픽을 거부합니다(규칙 없음 = 액세스 없음). 추가하는 모든 규칙은 명시적 허용입니다. 이것이 올바른 사고 방식입니다. 액세스를 0에서 시작하여 워크로드에 필요한 것만 열어두세요. 일반적인 위반 사례로는 퍼블릭 로드 밸런서에서 80/443 이외의 포트에 `0.0.0.0/0`을 허용하는 것, 특정 보안 그룹만 액세스하면 되는데 전체 VPC CIDR을 허용하는 것, 그리고 Systems Manager Session Manager를 사용하는 대신 SSH/RDP를 광범위한 범위에 열어두는 것이 있습니다.

***핵심 인사이트:*** *보안 그룹이 기본 액세스 제어입니다. NACL도, Network Firewall도 아닙니다. 보안 그룹 설계를 올바르게 하면 다른 계층은 보완 제어가 아닌 안전망이 됩니다.*

#### 애플리케이션 간에 보안 그룹을 공유하지 말고, 워크로드별로 별도의 보안 그룹을 만드세요 {#create-separate-security-groups-per-workload-not-shared-groups-across-applications}

모든 리소스에 적용되는 단일 "내부 모두 허용" 보안 그룹은 마이크로 세분화의 목적을 무력화합니다. 각 워크로드(또는 워크로드 계층)는 해당 계층에 필요한 것만 정확히 범위를 지정한 규칙을 가진 자체 보안 그룹을 가져야 합니다. 공유 보안 그룹은 관련 없는 워크로드 간에 암묵적인 신뢰 관계를 만듭니다. 하나의 워크로드가 침해되면, 공격자는 해당 그룹을 공유하는 모든 것에 대한 액세스를 상속받게 됩니다.

예외는 공통 인프라입니다. VPC 엔드포인트용 공유 보안 그룹(VPC CIDR에서 HTTPS 허용) 또는 모니터링 에이전트용 공유 보안 그룹(모니터링 시스템이 지표를 수집하도록 허용)은 액세스 패턴이 진정으로 공유되기 때문에 합리적입니다.

#### 명시적인 IPv6 규칙을 추가하세요 — 보안 그룹은 IPv6 트래픽에 IPv4 규칙을 상속하지 않습니다 {#add-explicit-ipv6-rules-security-groups-do-not-inherit-ipv4-rules-for-ipv6-traffic}

보안 그룹은 IPv4와 IPv6를 완전히 별개의 규칙 세트로 처리합니다. 포트 443에서 `0.0.0.0/0`을 허용하는 규칙은 포트 443에서 `::0/0`을 허용하지 **않습니다**. VPC가 듀얼 스택이고 워크로드가 IPv6 트래픽을 수락하는 경우, 명시적인 IPv6 규칙을 추가해야 합니다. 이것이 가장 흔한 IPv6 보안 취약점입니다. 팀이 서브넷에서 듀얼 스택을 활성화하고, 리소스가 IPv6 주소를 받지만, 보안 그룹에 IPv6 인바운드 규칙이 없는 경우 — IPv6 트래픽은 자동으로 차단되고, 팀은 연결 문제를 디버깅하는 데 몇 시간을 소비하게 됩니다.

반대로, 워크로드가 IPv6 트래픽을 수락해서는 **안 되는** 경우, 보안 그룹에 IPv6 규칙이 없는 것이 보호 수단이 됩니다. 규칙의 우연한 부재에 의존하지 말고 이를 의도적으로 확인하세요.

#### 공유 CIDR 세트에는 관리형 접두사 목록을 사용하세요 {#use-managed-prefix-lists-for-shared-cidr-sets}

여러 보안 그룹이 동일한 CIDR 세트(회사 사무실 범위, 파트너 네트워크, 모니터링 인프라)를 참조해야 하는 경우, 그룹 간에 CIDR 항목을 중복하는 대신 [관리형 접두사 목록](https://docs.aws.amazon.com/vpc/latest/userguide/managed-prefix-lists.html)을 사용하세요. 접두사 목록은 RAM을 통해 계정 간에 공유할 수 있고, 원자적으로 업데이트되며(목록을 참조하는 모든 보안 그룹이 동시에 변경 사항을 받음), 목록에 포함된 CIDR 수에 관계없이 단일 규칙 항목으로 계산됩니다.

### 네트워크 ACL {#network-acls}

#### NACL을 기본 액세스 제어가 아닌 광범위한 안전망으로 사용하세요 {#use-nacls-as-a-coarse-safety-net-not-as-primary-access-control}

NACL은 스테이트리스입니다. 반환 트래픽을 위한 임시 포트 범위를 포함하여 인바운드와 아웃바운드 규칙을 모두 작성해야 합니다. 이로 인해 세밀한 액세스 제어를 위해 유지 관리하는 데 운영 비용이 많이 듭니다. NACL의 가치는 광범위한 거부 계층으로서입니다. 서브넷과 절대 통신해서는 안 된다고 알고 있는 전체 CIDR 범위(알려진 불량 IP 범위, 금수 조치 국가, 퍼블릭 서브넷에 절대 도달해서는 안 되는 내부 범위)를 차단하는 것입니다.

기본 NACL은 양방향으로 모든 트래픽을 허용합니다. 이는 의도적인 것입니다. 보안 그룹이 기본 제어입니다. 보안 그룹이 표현할 수 없는 서브넷 수준의 거부 규칙이 필요한 경우에만 NACL을 수정하세요(보안 그룹에는 거부 기능이 없습니다).

#### IPv6 NACL 항목을 명시적으로 추가하세요 {#add-ipv6-nacl-entries-explicitly}

보안 그룹과 마찬가지로, NACL도 IPv4와 IPv6를 별개의 규칙 세트로 처리합니다. 기본 NACL에는 `0.0.0.0/0`과 `::/0` 모두에 대한 전체 허용 규칙이 포함되어 있지만, 사용자 지정 NACL은 두 주소 패밀리 모두에 대해 비어 있는 상태로 시작합니다. 듀얼 스택 서브넷에 대한 사용자 지정 NACL을 만드는 경우, 두 주소 패밀리 모두에서 반환 트래픽을 위한 임시 포트 범위를 포함하여 IPv4와 IPv6 트래픽 모두에 대한 규칙을 추가해야 합니다. IPv6 NACL 규칙 누락은 보안 그룹 규칙 누락 다음으로 두 번째로 흔한 IPv6 연결 문제입니다.

#### NACL 규칙 세트를 작고 감사 가능하게 유지하세요 {#keep-nacl-rule-sets-small-and-auditable}

NACL은 규칙 번호 순서로 평가되며, 첫 번째 일치가 우선합니다. 수십 개의 규칙이 있는 복잡한 NACL 구성은 추론하고 감사하기 어려워집니다. NACL에 10-15개 이상의 사용자 지정 규칙이 있다면, 보안 그룹이나 Network Firewall에 속하는 액세스 제어에 NACL을 사용하고 있을 가능성이 높습니다. NACL을 광범위한 거부 패턴에 집중하세요. 알려진 불량 범위를 거부하고, 서브넷에 절대 나타나서는 안 되는 프로토콜을 거부하고, 세밀한 허용 로직은 보안 그룹이 처리하도록 하세요.

***핵심 인사이트:*** *NACL은 한 가지 이유로 존재합니다. 보안 그룹이 거부할 수 없는 트래픽을 거부하기 위해서입니다. 보안 그룹은 허용만 가능합니다. 더 광범위한 규칙에 의해 허용될 특정 IP를 차단할 수 없습니다. NACL이 그 공백을 채웁니다. NACL에 허용 규칙을 작성하고 있다면, 잘못된 도구를 사용하고 있는 것입니다.*

### AWS WAF {#aws-waf}

#### 인터넷에 노출된 모든 L7 엔드포인트에 AWS WAF를 배포하세요 {#deploy-aws-waf-on-every-internet-facing-l7-endpoint}

AWS WAF는 모든 CloudFront 배포, 퍼블릭 ALB, API Gateway 스테이지에 연결되어야 합니다. AWS WAF WebACL의 비용(WebACL당 월별 요금 + 백만 요청당 요금 — [AWS WAF 요금](https://aws.amazon.com/waf/pricing/) 참조)은 애플리케이션 계층 공격이 오리진에 도달하는 비용에 비하면 미미합니다. AWS Firewall Manager를 사용하여 모든 계정에 기준 WebACL을 자동으로 배포하세요. 이렇게 하면 애플리케이션 팀이 기억하지 않아도 새 리소스가 보호를 받을 수 있습니다.

#### AWS 관리형 규칙 그룹으로 시작한 다음 사용자 지정 규칙을 계층화하세요 {#start-with-aws-managed-rule-groups-then-layer-custom-rules}

AWS 관리형 규칙은 일반적인 위협에 대한 즉각적인 커버리지를 제공합니다. 핵심 규칙 세트(CRS)는 OWASP Top 10을 다루고, 알려진 불량 입력 규칙 그룹은 일반적인 익스플로잇 패턴을 차단하며, IP 평판 목록은 알려진 악성 소스의 트래픽을 차단합니다. 이것들은 AWS가 유지 관리하며 자동으로 업데이트됩니다. 이것들을 기준으로 시작하고, 1-2주 동안 카운트 모드에서 오탐을 모니터링한 다음, 차단 모드로 전환하세요.

사용자 지정 규칙은 애플리케이션별 로직을 위해 그 위에 계층화됩니다. IP 또는 세션별 속도 제한, 서비스하지 않는 리전에 대한 지역 차단, 예상 패턴에 대한 헤더 유효성 검사, 그리고 애플리케이션의 실제 요구 사항에 맞는 요청 크기 제약이 여기에 해당합니다.

#### 대용량 애플리케이션 계층 공격에 대한 첫 번째 방어선으로 속도 기반 규칙을 사용하세요 {#use-rate-based-rules-as-your-first-line-against-volumetric-application-layer-attacks}

속도 기반 규칙은 5분 창 내에서 임계값을 초과하는 단일 IP(또는 다른 키)의 요청을 제한합니다. 애플리케이션의 합법적인 트래픽 패턴을 반영하는 속도 제한을 설정하세요. 단일 클라이언트가 5분에 2,000개 이상의 요청을 보내서는 안 된다면, 그 임계값을 설정하세요. 이렇게 하면 자격 증명 스터핑, 스크래핑, 그리고 백엔드 리소스를 소비하기 전에 애플리케이션 계층 DDoS를 잡을 수 있습니다.

속도 기반 규칙은 IP 이외의 사용자 지정 키를 지원합니다. 헤더 값, 쿼리 문자열, 쿠키, 또는 레이블 네임스페이스로 속도를 제한할 수 있습니다. 이는 단일 IP가 임계값 아래에 머물지만 봇넷의 집계가 압도적인 분산 공격을 처리합니다.

#### AWS WAF는 IPv4와 IPv6를 투명하게 처리합니다 {#aws-waf-handles-both-ipv4-and-ipv6-transparently}

IP 주소에서 일치하는 AWS WAF 규칙은 IP 세트에서 IPv4 CIDR과 IPv6 CIDR을 모두 허용합니다. 속도 기반 규칙은 IPv4와 IPv6 소스를 독립적으로 추적합니다. IPv6에 대한 별도의 구성이 필요하지 않습니다. AWS WAF는 기본 IP 버전에 관계없이 모든 HTTP/HTTPS 트래픽을 평가합니다. 이것은 보안 그룹 및 NACL과 달리 IPv6에 추가 구성이 필요하지 않은 영역 중 하나입니다.

### AWS Shield {#aws-shield}

#### Shield Standard가 자동으로 제공하는 것을 이해하세요 {#understand-what-shield-standard-gives-you-automatically}

Shield Standard는 모든 AWS 계정에서 무료로 활성화됩니다. 모든 퍼블릭 엔드포인트(CloudFront, Route 53, Global Accelerator, ALB, NLB, Elastic IP)를 일반적인 L3/L4 DDoS 공격(SYN 플러드, UDP 반사, DNS 증폭)으로부터 보호합니다. 아무것도 구성할 필요가 없습니다. 이 기준 보호가 대부분의 AWS 워크로드가 성공적인 대용량 DDoS 공격을 경험하지 않는 이유입니다.

#### 비즈니스 크리티컬한 인터넷 노출 워크로드에는 Shield Advanced로 업그레이드하세요 {#upgrade-to-shield-advanced-for-business-critical-internet-facing-workloads}

Shield Advanced(조직당 월별 구독료 + 공격 중 데이터 전송 요금 — [Shield 요금](https://aws.amazon.com/shield/pricing/) 참조)는 고가치 대상에 중요한 기능을 추가합니다. Shield 콘솔에서의 실시간 공격 가시성, 복잡한 공격 중 수동 완화를 위한 AWS DDoS 대응 팀(DRT) 액세스, 비용 보호(공격 중 발생한 스케일링 요금에 대한 크레딧), 그리고 공격이 감지되면 AWS가 연락하는 사전 예방적 참여가 포함됩니다. DRT는 활성 인시던트 중에 사용자를 대신하여 AWS WAF 규칙을 작성하고 배포할 수도 있습니다.

Shield Advanced는 다운타임 비용이 구독 비용을 초과할 때 정당화됩니다. 일반적으로 수익을 창출하는 웹 애플리케이션, 금융 서비스 API, 그리고 몇 분의 사용 불가가 측정 가능한 비즈니스 영향을 미치는 SaaS 플랫폼이 해당됩니다.

#### Shield Advanced를 모든 관련 리소스와 연결하세요 {#associate-shield-advanced-with-all-related-resources}

Shield Advanced 보호는 리소스별입니다. 애플리케이션이 CloudFront → ALB → EC2를 사용하는 경우, CloudFront 배포와 ALB 모두에 Shield Advanced를 연결하세요. CloudFront만 보호하면 DNS 이름이 발견 가능한 경우 ALB가 직접 공격에 노출됩니다. Firewall Manager를 사용하여 모든 계정에서 기준에 맞는 새 리소스에 Shield Advanced를 자동으로 연결하세요.

***핵심 인사이트:*** *Shield Standard는 대부분의 DDoS 공격을 자동으로 처리합니다. Shield Advanced는 DDoS 보호를 받기 위한 것이 아닙니다. 이미 보호받고 있습니다. 자동화된 완화만으로는 처리하기 어려운 정교하거나 지속적인 공격 중에 가시성, 전문가 대응, 그리고 비용 보호를 받기 위한 것입니다.*

### AWS Network Firewall {#aws-network-firewall}

#### VPC 경계에서 스테이트풀 L3/L4 검사를 위해 Network Firewall을 배포하세요 {#deploy-network-firewall-for-stateful-l3l4-inspection-at-the-vpc-boundary}

AWS Network Firewall은 인터넷 게이트웨이와 워크로드 서브넷 사이에서 관리형 스테이트풀 및 스테이트리스 검사를 제공합니다. Suricata 호환 IPS/IDS 규칙, 도메인 기반 필터링(특정 FQDN으로의 트래픽 허용/거부), TLS 서버 이름 표시(SNI) 검사, 그리고 프로토콜 감지를 지원합니다. 전용 서브넷에 방화벽 엔드포인트를 배포하고 VPC 인그레스 라우팅을 사용하여 트래픽을 통과시키세요.

인바운드 검사를 위한 일반적인 배포는 인터넷 게이트웨이와 로드 밸런서를 호스팅하는 퍼블릭 서브넷 사이에 방화벽 엔드포인트를 배치합니다. IGW 엣지 라우팅 테이블은 들어오는 트래픽을 동일한 가용 영역의 방화벽 엔드포인트로 보내고, 방화벽 엔드포인트의 서브넷 라우팅 테이블은 검사된 트래픽을 워크로드 서브넷으로 전달합니다. Network Firewall이 인그레스 및 이그레스 경로에서 어디에 적합한지에 대한 전체 아키텍처 컨텍스트(중앙 집중식 대 VPC별 배치, 비용 절충, Transit Gateway 또는 AWS Cloud WAN과의 통합)는 [인터넷 연결](../connectivity/internet.md)을 참조하세요.

이그레스의 경우, Network Firewall 도메인 필터링은 올바른 기본 작업이 있을 때만 기본 거부 제어가 됩니다. Next Generation 정책에서 방화벽 엔진의 드롭 기본값, 또는 Classic 정책에서 established-only 기본 드롭 작업이 있는 strict-order 정책이 필요합니다. [도메인 허용 목록으로 이그레스 기본 거부 설정](outbound.md#make-egress-default-deny-with-a-domain-allow-list)을 참조하세요.

#### 중앙 집중식 검사와 VPC별 검사 중 신중하게 선택하세요 {#choose-between-centralized-and-per-vpc-inspection-deliberately}

두 가지 배포 모델이 있으며, 올바른 선택은 트래픽 패턴과 운영 모델에 따라 다릅니다.

| 요소 | 중앙 집중식 검사 | VPC별 검사 |
| --- | --- | --- |
| **트래픽 경로** | 모든 트래픽이 Transit Gateway 또는 Cloud WAN을 사용하여 하나의 중앙 방화벽을 통해 라우팅됨 | 각 VPC에 자체 방화벽 엔드포인트가 있음 |
| **메커니즘** | 네트워크 함수 어태치먼트(Network Firewall 또는 GWLB)에 대한 Transit Gateway 정적 경로, 또는 검사 VPC에 대한 Cloud WAN [서비스 삽입](segmentation.md#service-insertion-for-inter-segment-inspection) | VPC 인그레스 라우팅이 각 VPC의 방화벽 엔드포인트로 트래픽을 보냄 |
| **비용 모델** | 방화벽 엔드포인트 세트 하나 + 모든 흐름에 대한 데이터 처리(Transit Gateway 또는 Cloud WAN 모두 GB당 요금 부과) | VPC당 방화벽 엔드포인트 시간(전송/코어 네트워크 데이터 처리 없음) |
| **정책 관리** | 중앙 네트워킹 또는 보안 계정에서 관리되는 하나의 방화벽 정책; Firewall Manager 선택 사항 | Firewall Manager를 통해 범위 내 VPC에 배포된 동일한 방화벽 정책 |
| **장애 반경** | 중앙 방화벽 잘못된 구성이 모든 VPC에 영향을 미침 | VPC별 잘못된 구성이 해당 워크로드에만 영향을 미침 |
| **적합한 경우** | 높은 VPC 간 트래픽이 있는 소수의 VPC, 또는 Transit Gateway 또는 Cloud WAN이 이미 경로에 있는 경우 | 독립적인 트래픽 패턴을 가진 많은 VPC, 또는 데이터 처리 비용을 최소화하려는 경우 |

분산형 VPC별 검사의 경우, [AWS Firewall Manager](https://docs.aws.amazon.com/waf/latest/developerguide/fms-chapter.html)를 사용하여 워크로드 VPC 및 계정 전반에 걸쳐 Network Firewall 정책을 중앙에서 정의하고 적용하세요. 이렇게 하면 정책 드리프트를 방지하고 정책 범위에 들어오는 새 VPC에 조직의 검사 기준을 자동으로 확장하면서 분산 적용을 유지할 수 있습니다. 중앙 집중식 검사의 경우, Firewall Manager는 선택 사항입니다. 네트워킹 또는 보안 팀이 방화벽과 정책을 직접 관리하거나, 거버넌스 및 수명 주기 관리를 위해 Firewall Manager를 사용할 수 있습니다. Firewall Manager는 두 모델 모두에서 관리를 중앙 집중화합니다. 검사가 발생하는 위치를 결정하지는 않습니다.

많은 워크로드 VPC가 있는 대부분의 멀티 계정 환경에서는 Firewall Manager를 통해 관리되는 VPC별 검사가 기본값으로 유지됩니다. 모든 흐름에 대한 데이터 처리 요금을 피하고 장애 반경을 워크로드별로 유지합니다. 소수의 VPC가 높은 VPC 간 트래픽을 처리하거나 Transit Gateway 또는 Cloud WAN이 이미 경로에 있는 경우 중앙 집중식 검사를 선택하세요.

#### 모든 흐름이 아닌 신뢰 경계를 넘는 흐름을 검사하세요 {#inspect-flows-that-cross-trust-boundaries-not-every-flow}

먼저 신뢰 경계를 정의한 다음, 그것을 넘는 흐름만 검사로 보내세요. 모든 VPC 간 및 서비스 간 트래픽을 중앙 검사 VPC를 통해 헤어핀하는 "모든 것을 검사" 설계는 비용과 지연 시간을 추가하고 방화벽 잘못된 구성의 장애 반경을 넓힙니다. 신뢰 영역을 벗어나지 않는 흐름에는 보안이 거의 추가되지 않습니다. 보안 그룹과 ID 기반 정책이 이미 어떤 워크로드가 서로 통신할 수 있는지 결정하며, 이러한 흐름은 침입 방지나 도메인 필터링이 거의 필요하지 않습니다.

* **검사 후보.** 서로 다른 신뢰 수준의 세그먼트 간, 온프레미스 네트워크와 AWS 간, AWS와 다른 클라우드 간의 흐름. [Cloud WAN 세그먼트](segmentation.md#cloud-wan-segments-policy-driven-network-segmentation) 또는 별도의 Transit Gateway 라우팅 테이블로 경계를 표현하고, [서비스 삽입](segmentation.md#service-insertion-for-inter-segment-inspection) 또는 Transit Gateway 라우팅을 통해 세그먼트 간 트래픽만 검사로 보내세요.
* **검사 경로에서 제외할 흐름.** 하나의 세그먼트 내 트래픽. 보안 그룹으로 제어하고, 서비스 간 트래픽의 경우 네트워크 위치와 무관하게 ID 기반 액세스를 적용하는 [VPC Lattice 인증 정책](segmentation.md#identity-based-segmentation-with-vpc-lattice)으로 제어하세요.
* **심층 검사.** 신뢰할 수 없거나 규제된 트래픽과 같이 필요한 흐름에만 심층 패킷 검사와 침입 방지를 예약하여 GB당 처리 요금이 해당 흐름에만 적용되도록 하세요.
* **방화벽 선택.** 중앙에서 검사할 때는 기본적으로 Transit Gateway [네트워크 함수 어태치먼트](../connectivity/within-aws.md#attach-inspection-using-a-network-function-attachment)에서 Network Firewall을 사용하고, Network Firewall이 충족할 수 없는 검증된 요구 사항이 있을 때만 Gateway Load Balancer 뒤의 서드파티 어플라이언스를 선택하세요. 선호도만으로 선택하지 마세요. [중앙 집중식 검사와 VPC별 검사 중 신중하게 선택하세요](#choose-between-centralized-and-per-vpc-inspection-deliberately)에서 설명한 대로, 독립적인 VPC가 많은 환경에서는 Firewall Manager를 통한 VPC별 검사가 기본값으로 유지됩니다.

각 검사 경로의 비용을 라우팅하기 전에 모델링하세요. 허브는 모든 통과에 요금을 부과하기 때문입니다. 두 VPC 간의 흐름은 소스 VPC에서 들어올 때 한 번, 방화벽에서 돌아올 때 한 번 허브에서 처리됩니다. 방화벽이 Transit Gateway 또는 Cloud WAN 뒤의 검사 VPC에 있든 Transit Gateway 네트워크 함수 어태치먼트에 있든 마찬가지이며, 방화벽은 처리된 GB당 추가 요금을 부과합니다([Transit Gateway 요금](https://aws.amazon.com/transit-gateway/pricing/), [Cloud WAN 요금](https://aws.amazon.com/cloud-wan/pricing/)). 고용량 경로에 대해 VPC별 검사와 비교하세요. VPC별 검사는 두 번째 허브 요금을 피하지만 엔드포인트 시간과 정책 표면을 곱하며, Firewall Manager가 이를 일관되게 유지합니다.

컴플라이언스 의무가 요구하는 경우에만 모든 것을 중앙에서 검사하세요. 추론하기는 더 간단하지만, 가장 비싸고 장애 반경이 가장 큰 옵션입니다.

***핵심 인사이트:*** *신뢰 경계를 넘는 흐름을 검사하고, 그렇지 않은 흐름은 ID와 보안 그룹이 제어하도록 하세요. 중앙 검사를 통해 보내는 모든 흐름은 허브에 두 번, 방화벽에 한 번 요금을 지불합니다.*

#### Transit Gateway 네트워크 함수 어태치먼트에서 리소스 컨텍스트를 기반으로 방화벽 규칙을 작성하세요 {#write-firewall-rules-against-resource-context-on-transit-gateway-network-function-attachments}

리소스 컨텍스트는 Transit Gateway [네트워크 함수 어태치먼트](../connectivity/within-aws.md#attach-inspection-using-a-network-function-attachment)의 방화벽에만 도달합니다. 검사 VPC 어태치먼트, VPC별 방화벽, Cloud WAN 서비스 삽입은 IP 기반 규칙을 유지합니다. [컨텍스트 스토어](https://docs.aws.amazon.com/network-manager/latest/tgwnm/context-stores.html)는 각 연결된 Transit Gateway 뒤의 VPC, 서브넷, 보안 그룹, 어태치먼트를 추적하고, Transit Gateway는 네트워크 함수 어태치먼트로 보내는 모든 패킷에 발신자의 컨텍스트를 추가합니다. AWS Network Firewall [컨텍스트 인식 규칙](https://docs.aws.amazon.com/network-firewall/latest/developerguide/context-aware-rules.html)은 해당 ID에서 일치하므로, 워크로드가 이동할 때 IP 변경에 따라 규칙을 다시 작성하는 대신 규칙이 계정과 IP 변경에 걸쳐 워크로드를 따라갑니다. Gateway Load Balancer 네트워크 함수 어태치먼트는 동일한 컨텍스트 ID를 서드파티 방화벽에 전달하지만, 어플라이언스는 [Network Manager API를 통해 이를 해석](https://docs.aws.amazon.com/network-manager/latest/tgwnm/consume-context-store.html)해야 하므로, 벤더의 통합이 이를 수행하는 경우에만 규칙이 일치합니다.

* **기본 드롭 아래 허용 규칙에서 컨텍스트를 사용하세요.** 해석되지 않은 컨텍스트 ID는 아무것도 일치하지 않으므로, 허용 규칙은 실패 시 닫히고 드롭 규칙은 실패 시 열립니다. 방화벽의 [컨텍스트 스토어 동기화 상태](https://docs.aws.amazon.com/network-firewall/latest/developerguide/troubleshooting-context-aware-rules.html#troubleshoot-context-sync-state)를 모니터링하세요. `SYNC_FAILED` 또는 `UNRESOLVED` 상태에서는 컨텍스트 규칙이 일치하지 않고, `PARTIALLY_RESOLVED` 상태에서는 해석되지 않은 리소스를 명명하는 규칙이 일치하지 않습니다.
* **소스 컨텍스트를 선호하고, 대상 컨텍스트에 대해 핸드셰이크를 별도로 허용하세요.** [대상 컨텍스트](https://docs.aws.amazon.com/network-firewall/latest/developerguide/context-aware-rules-destination.html)는 반환 트래픽에서 오므로 TCP에서만 작동하며 핸드셰이크와 절대 일치하지 않습니다. 기본 드롭 아래에서 대상 컨텍스트를 명명하는 허용 규칙은 핸드셰이크를 허용하는 다른 규칙이 필요하며, 그렇지 않으면 연결이 완료되지 않습니다. 대상 컨텍스트를 명명하는 드롭 규칙은 핸드셰이크 이후 첫 번째 패킷부터만 작동합니다.
* **컨텍스트가 없는 트래픽에는 IP 기반 규칙을 유지하세요.** 리전 간 피어링은 컨텍스트를 전달하지 않으며, VPN 및 Direct Connect 어태치먼트는 어태치먼트 컨텍스트만 전달합니다. [컨텍스트가 전달할 수 있는 것](https://docs.aws.amazon.com/network-firewall/latest/developerguide/troubleshooting-context-aware-rules.html#troubleshoot-context-security-groups)보다 더 많은 보안 그룹이 있는 인터페이스(할당량 증가 후에만 가능)는 아무것도 전달하지 않습니다. 해당 트래픽은 VPC, 서브넷, 또는 어태치먼트에서 일치시키세요.
* **흐름 로그에서 규칙을 시드하세요.** 흐름 로그는 일치 여부에 관계없이 모든 흐름에서 소스 및 대상 컨텍스트를 기록합니다.
* **컨텍스트 스토어와 읽기 역할을 네트워킹 계정에 유지하고, 변경할 수 있는 사람을 제한하세요.** Network Firewall은 스토어 소유자의 계정에 존재해야 하는 `NetworkFirewallContextStoreReadOnly`라는 역할을 통해 스토어를 읽습니다([설정](https://docs.aws.amazon.com/network-firewall/latest/developerguide/context-aware-rules-setup.html)). 이 역할이 없으면 동기화 상태가 `SYNC_FAILED`이고 컨텍스트 규칙이 일치하지 않습니다. Transit Gateway를 분리하면 그 뒤의 리소스에 대한 일치가 중지됩니다. [다른 세분화 제어](segmentation.md#use-scps-to-prevent-segmentation-bypass)와 마찬가지로, 네트워킹 계정의 배포 역할만 스토어, 연결, 역할을 변경할 수 있도록 하세요.

#### 고용량 단순 필터링에는 스테이트리스 규칙을, 프로토콜 인식 검사에는 스테이트풀 규칙을 사용하세요 {#use-stateless-rules-for-high-volume-simple-filtering-and-stateful-rules-for-protocol-aware-inspection}

Network Firewall은 먼저 스테이트리스 규칙(빠름, 패킷별, 연결 추적 없음)을 평가한 다음 스테이트풀 엔진(연결 인식, 프로토콜 인식, Suricata 규칙)으로 트래픽을 전달합니다. 광범위한 거부 패턴(전체 CIDR 범위 차단, 잘못된 패킷 드롭, 프로토콜별 속도 제한)에는 스테이트리스 규칙을 사용하고, 프로토콜 인식 검사(HTTP 호스트 헤더 일치, TLS SNI 필터링, IPS 시그니처)에는 스테이트풀 규칙을 사용하세요.

이 구분은 검사 동작과 규칙 설계에 관한 것이지, 표준 트래픽 처리 가격에 관한 것이 아닙니다. AWS Network Firewall은 스테이트리스 또는 스테이트풀 규칙이 트래픽을 평가하는지 여부에 관계없이 프로비저닝된 엔드포인트 시간과 처리된 기가바이트에 대해 요금을 부과합니다. TLS 검사 또는 활성 위협 방어와 같은 기능에는 추가 요금이 적용될 수 있습니다. [AWS Network Firewall 요금](https://aws.amazon.com/network-firewall/pricing/)을 참조하세요.

#### 새로운 스테이트풀 드롭 규칙을 먼저 알림 작업으로 롤아웃하세요 {#roll-out-new-stateful-drop-rules-in-the-alert-action-first}

새로운 스테이트풀 드롭 규칙을 먼저 알림 작업으로 배포하고, 허용 목록 정책의 경우 스테이트풀 기본 작업을 드롭으로 변경하기 전에 알림 형태로 시작하세요. 알림 및 흐름 로그에서 합법적인 트래픽이 일치하지 않는 것을 확인한 후에만 적용하세요. 문서화되지 않은 종속성과 일치하는 드롭은 즉시 중단되기 때문입니다. 기간, 로그, 예외에 대해서는 [새로운 차단 규칙을 먼저 비적용 작업으로 롤아웃하세요](outbound.md#roll-out-new-blocking-rules-in-a-non-enforcing-action-first)를 참조하세요.

#### 차원별로 Network Firewall 용량을 계획하세요 {#plan-network-firewall-capacity-by-dimension}

Network Firewall 용량에는 다섯 가지 차원이 있으며, 그 중 하나는 리소스를 생성한 후 변경할 수 없습니다. 공유 방화벽에 VPC를 온보딩하기 전에 계획하세요. 공유 검사 계층은 모든 소비자의 규칙과 트래픽을 하나의 제한 세트에 집중시키기 때문입니다. AWS는 가용 영역당 대역폭 제한을 포함한 할당량 차원을 게시하지만, 방화벽이 버스트를 처리하는 방법이나 해당 제한을 향해 얼마나 빨리 확장되는지는 설명하지 않으므로, 설계는 두 가지 모두를 커버해야 합니다.

| 차원 | 설계를 제약하는 것 | 나중에 변경 가능? | 해야 할 일 |
| --- | --- | --- | --- |
| **규칙 그룹 용량** | 각 규칙 그룹은 이를 참조하는 정책에서 용량을 예약합니다. 예약된 용량은 정책의 총 용량에도 포함됩니다 | **아니요.** 규칙 그룹을 생성할 때 고정되며, 업데이트는 이를 초과할 수 없습니다 | 그룹의 수명 동안 여유를 두고 설정하거나, 그룹을 교체할 계획을 세우세요. [규칙 그룹 용량 설정](https://docs.aws.amazon.com/network-firewall/latest/developerguide/nwfw-rule-group-capacity.html) 참조 |
| **정책 및 계정 제한** | 정책당 규칙 그룹, 정책당 소비된 용량, 계정 및 리전당 방화벽, 정책, 규칙 그룹 | 일부는 할당량 요청을 통해 조정 가능 | [Network Firewall 할당량](https://docs.aws.amazon.com/network-firewall/latest/developerguide/quotas.html)을 읽고, 변경이 거부되기 전에 알람이 울리도록 일정에 따라 규칙 그룹과 정책의 소비된 용량을 확인하세요 |
| **가용 영역당 엔드포인트** | 사용 중인 가용 영역당 하나의 방화벽 엔드포인트, 각각 시간당 요금 부과, 그리고 다른 VPC가 해당 영역의 방화벽에 대해 생성하는 VPC 엔드포인트 연결(각 영역의 방화벽당 자체 할당량 있음) | 예, 서브넷 및 연결을 추가하거나 제거하여 | [VPC 경계에서 스테이트풀 L3/L4 검사를 위해 Network Firewall을 배포하세요](#deploy-network-firewall-for-stateful-l3l4-inspection-at-the-vpc-boundary)에서 설명한 대로, 워크로드 트래픽을 처리하는 모든 가용 영역에 하나의 엔드포인트를 배치하세요 |
| **가용 영역당 대역폭** | 하나의 가용 영역에 있는 방화벽의 엔드포인트는 VPC 엔드포인트 연결을 통해 생성된 엔드포인트를 포함하여 하나의 대역폭 제한을 공유합니다. Network Firewall은 제한을 초과하는 트래픽을 드롭하므로, 공유 방화벽에 온보딩하는 모든 VPC는 동일한 풀을 사용합니다 | **아니요.** 할당량을 변경할 수 없습니다. 소비자를 여러 방화벽으로 분할하면 용량이 추가됩니다 | 각 영역의 모든 소비자의 예상 피크를 [할당량](https://docs.aws.amazon.com/network-firewall/latest/developerguide/quotas.html)과 비교하고, 여유를 유지하세요 |
| **트래픽 확장** | Network Firewall은 트래픽에 따라 확장되지만, 문서에는 버스트 처리 방법이나 방화벽이 대역폭 제한을 향해 얼마나 빨리 확장되는지 설명되어 있지 않습니다 | 해당 없음 | CloudWatch 지표를 기준으로 설정하고, 부하 테스트를 수행하고, 여유를 유지하세요(아래 참조) |

규칙 그룹 용량은 [의사 결정 프레임워크](../decision-framework.md)의 의미에서 단방향 문입니다. 용량이 너무 적게 생성된 그룹은 인시던트가 요구하는 규칙을 수용할 수 없으며, 수정은 비상 편집이 아닌 변경 창에서 새 그룹을 만들고 정책에서 이전 그룹을 교체하는 것입니다. 활성 위협 방어 관리형 규칙 그룹은 다른 규칙 그룹과 다른 자체 용량 제한이 있으므로 별도로 확인하세요.

트래픽의 경우, 소비자를 추가하기 전에 각 가용 영역에 대한 [CloudWatch 지표](https://docs.aws.amazon.com/network-firewall/latest/developerguide/monitoring-cloudwatch.html)에서 수신된 패킷 및 바이트, 드롭된 패킷, 기타 이유로 드롭된 패킷을 기준으로 설정하세요. Classic 및 Next Generation 정책 모두에서, 기타 드롭된 패킷 지표에는 트래픽 버스트로 인해 제한된 패킷이 포함되므로, 이 지표의 상승은 방화벽이 제한에 가까워지고 있다는 신호입니다. 공유 방화벽에 더 많은 VPC를 온보딩하기 전에 함께 시작하는 배치 작업과 같은 버스트 패턴을 포함한 대표적인 흐름 혼합으로 부하 테스트를 수행하세요. 문서는 제한된 패킷을 계산하지만 버스트 수준이나 확장 시간을 설명하지 않으므로, 대역폭 제한 아래에서도 버스트가 흡수된다고 가정하고 설계하지 마세요. 소비자의 피크가 불확실한 경우, 해당 소비자에게 자체 방화벽 또는 VPC별 검사를 제공하세요. 이렇게 하면 해당 소비자의 버스트가 다른 모든 사람으로부터 격리되고 공유 영역 대역폭을 소비하지 않습니다.

Next Generation 정책은 용량 모델을 변경하며, 두 가지 [정책 유형](https://docs.aws.amazon.com/network-firewall/latest/developerguide/firewall-policy-versions.html)은 하나의 방화벽에서 결합할 수 없습니다. 방화벽 엔진과 IPS 엔진은 별도의 규칙 용량을 가지므로, 하나의 규칙이 다른 것의 용량을 줄이지 않습니다. 반면 Classic 정책의 모든 스테이트풀 규칙은 하나의 풀을 공유합니다. 정책에 직접 작성한 규칙(임베디드 규칙 그룹)은 미리 예약하는 대신 필요에 따라 용량을 사용하는 반면, 정책 간에 공유된 규칙 그룹은 여전히 고정 용량을 예약합니다. [Next Generation 정책에서 규칙 그룹 용량 설정](https://docs.aws.amazon.com/network-firewall/latest/developerguide/rule-group-capacity-v2.html)을 참조하세요.

***핵심 인사이트:*** *규칙 그룹 용량은 생성 후 변경할 수 없는 유일한 Network Firewall 차원이므로, 그룹의 수명에 맞게 크기를 설정하세요. 가용 영역당 대역폭 제한은 방화벽의 모든 VPC가 공유하며, 버스트 동작이 설명되어 있지 않으므로 가정하는 대신 측정하고 여유를 유지하세요.*

### Gateway Load Balancer 및 서드파티 방화벽 {#gateway-load-balancer-and-third-party-firewalls}

#### 조직에 특정 벤더 기능이 필요한 경우 GWLB를 사용하세요 {#use-gwlb-when-your-organization-requires-specific-vendor-capabilities}

Gateway Load Balancer는 GENEVE 캡슐화를 사용하여 서드파티 방화벽 어플라이언스(Palo Alto Networks, Fortinet, Check Point, Cisco)를 VPC 트래픽 경로에 투명하게 삽입합니다. 어플라이언스는 NAT 없이 원본 패킷 헤더(소스 IP, 대상 IP, 프로토콜)를 보고, 트래픽을 검사하거나 수정하고, 전달을 위해 GWLB로 반환합니다. 이것은 조직에 기존 벤더 관계, 특정 제품을 의무화하는 컴플라이언스 요구 사항, 또는 Network Firewall이 제공하지 않는 기능(고급 위협 인텔리전스 피드, 애플리케이션 ID 기반 정책, 온프레미스 방화벽과의 통합 관리)이 필요한 경우에 올바른 선택입니다.

#### Network Firewall 엔드포인트와 동일한 패턴으로 GWLB 엔드포인트를 배포하세요 {#deploy-gwlb-endpoints-in-the-same-pattern-as-network-firewall-endpoints}

VPC 라우팅 통합은 동일합니다. GWLB 엔드포인트는 전용 서브넷에 위치하고, VPC 라우팅 테이블이 트래픽을 통과시킵니다. 차이점은 GWLB가 트래픽을 AWS 관리형 검사 엔진이 아닌 어플라이언스 인스턴스의 대상 그룹(사용자가 관리)으로 전달한다는 것입니다. 즉, 어플라이언스 플릿의 가용성, 패치, 확장, 라이선싱을 직접 관리해야 합니다. Network Firewall이 제거하는 운영 오버헤드입니다.

#### 비용 모델을 신중하게 고려하세요 {#consider-the-cost-model-carefully}

GWLB는 엔드포인트당 시간당 요금과 GB당 데이터 처리 요금을 부과합니다. 그 위에 방화벽 어플라이언스를 실행하는 EC2 인스턴스(또는 마켓플레이스 AMI), 라이선싱, 그리고 플릿 관리의 운영 비용을 지불합니다. 이미 벤더에 투자하고 온프레미스에서 해당 어플라이언스를 실행하는 조직의 경우, GWLB는 그 투자를 AWS로 확장합니다. 기존 벤더 투자가 없는 조직의 경우, Network Firewall이 거의 항상 더 비용 효율적이고 운영적으로 더 간단합니다.

***핵심 인사이트:*** *GWLB는 Network Firewall의 경쟁자가 아닙니다. 서드파티 어플라이언스를 위한 배포 메커니즘입니다. AWS 관리형 검사(Network Firewall)가 필요한지 벤더별 검사(GWLB + 어플라이언스)가 필요한지에 따라 선택하세요. 많은 조직이 두 가지를 모두 사용합니다. 표준 VPC 검사에는 Network Firewall을, 벤더별 기능이 필요한 특수 워크로드에는 GWLB를 사용합니다.*

#### 방화벽 어플라이언스 플릿에서 Network Firewall로 이전하거나 유지하세요 {#move-from-a-firewall-appliance-fleet-to-network-firewall-or-stay}

현재 정책에 필요한 기능을 기준으로 결정하세요. 제품이 아닙니다. Gateway Load Balancer(GWLB) 뒤에서 서드파티 방화벽 플릿을 이미 운영하는 팀에는 세 가지 일반적인 실패 지점이 있습니다. 정책이 일대일로 변환된다고 가정하는 것, 모든 VPC를 한 번에 이전하는 것, 그리고 검사 커버리지가 손실되는 것을 알아채지 못하는 것입니다. 이 지침은 벤더 중립적입니다.

| 결정 요소 | 어플라이언스와 함께 GWLB 유지 | Network Firewall로 이전 |
| --- | --- | --- |
| **필요한 기능** | 정책이 애플리케이션 식별, URL 카테고리, 특정 위협 피드, 또는 복호화 모델과 같이 Network Firewall이 제공하지 않는 기능에 의존함 | 정책이 의존하는 모든 기능이 [Next Generation 정책](https://docs.aws.amazon.com/network-firewall/latest/developerguide/firewall-policy-versions.html)을 포함하여 Network Firewall에 동등한 기능이 있음 |
| **관리** | 정책이 온프레미스와 AWS에 걸쳐 벤더의 중앙 콘솔에서 관리되며, 그 일관성이 요구 사항임 | 정책이 AWS 도구와 [Firewall Manager](#use-firewall-manager-as-the-single-pane-for-cross-account-perimeter-policy)를 사용하여 방화벽별로 관리됨 |
| **운영 모델** | 팀이 벤더 기술을 보유하고 플릿을 잘 운영함 | 인스턴스 패치, 확장, 어플라이언스 라이선싱 없이 AWS가 데이터 플레인을 운영하기를 원함 |
| **비용** | 어플라이언스 라이선싱, 인스턴스, GWLB 엔드포인트 시간 및 GB당 처리, 그리고 플릿을 운영하는 팀 | Network Firewall 엔드포인트 시간 및 GB당 처리, 라이선싱 또는 인스턴스 없음 |

다음 순서로 결정을 진행하세요.

1. **필요한 기능을 나열하세요.** 애플리케이션 식별, URL 카테고리, 위협 피드, 복호화, 중앙 관리와 같이 현재 정책이 사용하는 것에서 가져와 Network Firewall 및 Next Generation 정책과 각각 비교하세요. 동등한 기능이 없는 필수 기능이 GWLB를 유지하는 이유입니다. 아무도 사용하지 않는 기능은 유지하는 이유가 아닙니다.
2. **정책 번역을 변환이 아닌 설계 작업으로 취급하세요.** 벤더 규칙 베이스는 Network Firewall 규칙에 일대일 매핑이 없는 영역, 애플리케이션 식별자, 사용자 ID와 같은 구성 요소를 중심으로 구축됩니다. 현재 플릿의 히트 카운트와 트래픽 로그를 사용하여 트래픽을 처리하는 규칙을 찾고, 나머지는 포팅하는 대신 폐기하고, 도메인과 Suricata 호환 규칙을 중심으로 허용 목록을 재구축하세요. 이그레스 정책의 경우, [아웃바운드 제어](outbound.md)에서 도메인 필터링 및 기본 거부 설계를 다룹니다. 규칙 순서와 기본 작업은 Network Firewall에서 다르게 동작하므로 새 규칙으로 테스트하세요.
3. **운영 모델과 비용을 비교하세요.** 검사할 경로에 대해 어플라이언스 라이선싱, 인스턴스 및 GWLB 엔드포인트 비용, 플릿 운영을 Network Firewall 엔드포인트 시간 및 GB당 처리와 비교하여 모델링하세요. [비용 영향](#cost-implications)을 참조하세요. 검사가 필요한 트래픽만 계산하세요. 즉, 세그먼트, 온프레미스 네트워크, 또는 다른 클라우드 간의 신뢰 경계를 넘는 흐름만 계산하세요. 하나의 신뢰 영역 내의 흐름을 검사하면 두 설계 모두에서 보호를 추가하지 않고 비용이 추가됩니다.
4. **단계적으로 마이그레이션하세요.** [모니터 모드](https://docs.aws.amazon.com/network-firewall/latest/developerguide/firewall-policy-v2-policy-mode.html)에서 하나의 저위험 VPC에 Network Firewall을 파일럿하고, 이전 전에 해당 VPC에 대해 어플라이언스가 차단한 것과 알림을 비교하세요. 모니터 모드는 아무것도 차단하지 않으므로 파일럿 VPC는 실행 중에 차단이 없습니다. 트래픽을 모니터 전용으로 수락할 수 있는 VPC를 선택하고, 파일럿을 짧게 유지하고, 모니터 로그가 흐름별로 일치하지 않고 적용 모드를 근사화하기 때문에 일부 차이를 예상하세요. 알림이 일치하면 파일럿을 적용 모드로 전환하세요. 그런 다음 라우팅 테이블을 변경하여 한 번에 하나의 VPC 또는 세그먼트를 이전하고, GWLB 엔드포인트로 다시 라우팅 테이블을 변경하는 것으로 롤백을 유지하세요. [다른 방화벽 경로로 트래픽을 이전](../connectivity/within-aws.md#attach-inspection-using-a-network-function-attachment)하면 진행 중인 연결이 중단될 수 있으므로 변경 창에서 각 이전을 예약하세요. 마지막 세그먼트가 트래픽 주기를 커버하기에 충분히 오래 Network Firewall에서 실행될 때까지 어플라이언스와 라이선스를 유지하세요.
5. **로깅 및 보안 모니터링이 작동하도록 유지하세요.** Network Firewall 로그는 자체 형식과 대상을 가지므로, 첫 번째 이전 전에 SIEM 파서와 알림이 사용하는 필드를 매핑하고, 전환 중에 두 로그 스트림을 SIEM으로 보내세요. 로그 수집을 자동으로 중단하는 마이그레이션은 그에 의존하는 탐지도 중단합니다.

새 설계가 플릿이 했던 것처럼 두 주소 패밀리를 모두 검사하는지 확인하세요. IPv6를 검사하는 플릿과 그렇지 않은 방화벽, 또는 그 반대의 경우, 이전 후 한 패밀리가 검사 없이 남게 됩니다.

***핵심 인사이트:*** *정책이 실제로 사용하는 모든 기능에 동등한 기능이 있을 때 Network Firewall로 이전하고, 그렇지 않을 때는 GWLB를 유지하세요. 어느 쪽이든 정책을 번역하고, 한 번에 하나의 세그먼트를 마이그레이션하고, 롤백을 라우팅 테이블 변경으로 유지하세요.*

### AWS Firewall Manager {#aws-firewall-manager}

#### 계정 간 경계 정책을 위한 단일 창으로 Firewall Manager를 사용하세요 {#use-firewall-manager-as-the-single-pane-for-cross-account-perimeter-policy}

Firewall Manager는 방화벽이 아닙니다. 조직의 모든 계정에 걸쳐 보안 그룹 규칙, AWS WAF WebACL, Shield Advanced 연결, Network Firewall 정책, DNS Firewall 규칙을 배포하고 적용하는 정책 관리 서비스입니다. Firewall Manager 없이는 각 계정 팀이 이러한 제어를 독립적으로 구성해야 하며, 드리프트, 공백, 일관성 없는 기준이 발생합니다.

Firewall Manager는 모든 기능이 활성화된 AWS Organizations와 위임된 관리자 계정(일반적으로 보안 또는 네트워킹 계정)이 필요합니다. 구성되면 정책이 새 계정과 새 리소스가 생성될 때 자동으로 적용됩니다. 수동 온보딩 단계가 없습니다.

#### 애플리케이션 팀이 약화시킬 수 없는 기준 정책을 정의하세요 {#define-baseline-policies-that-application-teams-cannot-weaken}

Firewall Manager는 보안 그룹에 대해 두 가지 적용 모드를 지원합니다. **감사**(비준수 그룹을 보고하지만 변경하지 않음)와 **자동 수정**(비준수 그룹을 자동으로 준수 상태로 만듦). 기준 규칙(예: "어떤 보안 그룹도 0.0.0.0/0에서 SSH를 허용해서는 안 됨")에는 자동 수정을 사용하세요. AWS WAF의 경우, 애플리케이션 팀이 제거할 수 없는 기준 WebACL을 배포하되, 그 위에 자체 규칙을 추가할 수 있도록 허용하세요.

이렇게 하면 계층화된 소유권 모델이 만들어집니다. 보안 팀은 기준을 소유하고(Firewall Manager를 통해 관리), 애플리케이션 팀은 기준이 설정한 가드레일 내에서 워크로드별 규칙을 소유합니다.

#### 보안 예산에 Firewall Manager 비용을 반영하세요 {#account-for-firewall-manager-costs-in-your-security-budget}

Firewall Manager는 리전당 정책당 요금을 부과합니다([Firewall Manager 요금](https://aws.amazon.com/firewall-manager/pricing/) 참조). 4개 리전에 5개 정책이 있는 경우, Firewall Manager만으로도 상당한 비용이 발생하며, 기본 서비스(AWS WAF WebACL, Network Firewall 엔드포인트, Shield Advanced 구독) 비용은 별도입니다. 이 비용은 수동 정책 관리가 비실용적인 10개 이상의 계정을 가진 조직에는 정당화되지만, 수동 구성이 관리 가능한 2-3개 계정을 가진 소규모 조직에는 비용 효율적이지 않을 수 있습니다.

### IPv6 경계 고려 사항 {#ipv6-perimeter-considerations}

#### IPv6 보안을 IPv4의 확장이 아닌 별도의 명시적 구성으로 취급하세요 {#treat-ipv6-security-as-a-separate-explicit-configuration-not-an-extension-of-ipv4}

가장 위험한 IPv6 보안 태세는 우연한 것입니다. VPC가 듀얼 스택이고, 리소스가 IPv6 주소를 받지만, 보안 그룹, NACL, 방화벽 규칙이 IPv4만 커버하는 경우입니다. 이 상태에서 IPv6 트래픽은 구성한 모든 제어를 우회합니다. 수정은 간단하지만 규율이 필요합니다.

* **보안 그룹**: 명시적인 IPv6 규칙을 추가하세요(퍼블릭의 경우 `::/0`, 내부의 경우 특정 IPv6 접두사). IPv4 규칙은 IPv6 트래픽에 적용되지 않습니다.
* **NACL**: 임시 포트 범위를 포함하여 인바운드와 아웃바운드 모두에 IPv6 항목을 추가하세요. 사용자 지정 NACL은 IPv6 규칙 없이 시작합니다.
* **Network Firewall**: IP 주소를 참조하는 스테이트풀 규칙에는 IPv4와 IPv6 변형이 모두 필요합니다. 도메인 기반 규칙(SNI, HTTP 호스트)은 IP 버전에 관계없이 작동합니다.
* **AWS WAF**: 두 주소 패밀리를 투명하게 처리합니다. 별도의 구성이 필요하지 않습니다.

#### 듀얼 스택 VPC에서 의도하지 않은 IPv6 노출을 감사하세요 {#audit-for-unintended-ipv6-exposure-in-dual-stack-vpcs}

서브넷에서 IPv6를 활성화하면 해당 서브넷의 모든 ENI가 IPv6 주소를 받을 수 있습니다(서브넷 설정에 따라 다름). 보안 그룹에 IPv6 인바운드 규칙이 없으면 트래픽이 차단됩니다. 하지만 누군가가 영향을 이해하지 못하고 `::/0` 규칙을 추가하면, 해당 리소스는 이제 전체 IPv6 인터넷에서 접근 가능해집니다. Firewall Manager의 보안 그룹 감사 정책을 사용하여 조직 전체에서 과도하게 허용적인 IPv6 규칙을 탐지하세요.

## 각 경계 제어를 사용해야 하는 경우 {#when-to-use-each-perimeter-control}

각 제어는 서로 다른 계층에서 동작하며 서로 다른 목적을 수행합니다. 이들은 서로의 대안이 아니라 상호 보완적인 관계입니다. 다만, 어떤 제어가 주요 방어 수단인지 이해하면 구성 노력을 가장 중요한 곳에 집중할 수 있습니다.

**보안 그룹(Security Groups)**이 주요 제어 수단으로 적합한 경우:

* 리소스별 액세스 제어가 필요한 경우 (항상 해당)
* 트래픽 패턴을 "소스 ID X가 포트 Y의 대상에 도달할 수 있다"는 형태로 표현할 수 있는 경우
* 리턴 트래픽 규칙을 별도로 관리하지 않고 스테이트풀 평가를 원하는 경우

보안 그룹은 **항상 필수**입니다. 어떤 아키텍처에서도 선택 사항이 아닙니다.

**네트워크 ACL(Network ACLs)**을 추가로 사용하기에 적합한 경우:

* 서브넷 수준에서 특정 CIDR 범위를 명시적으로 차단해야 하는 경우
* 컴플라이언스 요건상 보안 그룹 외에 독립적인 두 번째 제어 계층이 필요한 경우
* 보안 그룹이 허용하는 침해된 내부 리소스의 트래픽을 차단해야 하는 경우

NACL은 세밀한 액세스 제어(보안 그룹 사용)나 애플리케이션 계층 필터링(AWS WAF 사용)에는 **적합하지 않습니다**.

**AWS WAF**가 적합한 경우:

* HTTP/HTTPS 요청 콘텐츠(헤더, 본문, URI, 쿼리 문자열)를 검사해야 하는 경우
* 속도 제한, 봇 탐지, 또는 지역 차단이 필요한 경우
* 워크로드가 CloudFront, ALB, API Gateway, 또는 AppSync 앞에 위치하는 경우

AWS WAF는 L3/L4 트래픽 검사(Network Firewall 사용)나 HTTP 이외의 프로토콜에는 **적합하지 않습니다**.

**AWS Network Firewall**이 적합한 경우:

* IPS/IDS 기능을 포함한 스테이트풀 L3/L4 검사가 필요한 경우
* HTTP 이외의 트래픽에 대한 도메인 기반 필터링(TLS SNI 검사)이 필요한 경우
* VPC 경계에서 프로토콜 탐지 및 심층 패킷 검사가 필요한 경우

Network Firewall은 HTTP 특화 로직(AWS WAF 사용)이나 벤더별 어플라이언스 기능이 필요한 경우(GWLB 사용)에는 **적합하지 않습니다**.

**Gateway Load Balancer + 서드파티 방화벽**이 적합한 경우:

* 조직의 컴플라이언스 또는 운영 일관성을 위해 특정 방화벽 벤더를 의무적으로 사용해야 하는 경우
* Network Firewall에서 제공하지 않는 기능이 필요한 경우 (애플리케이션 ID 정책, 고급 위협 피드, 온프레미스와의 통합 관리)
* 기존 벤더 라이선스 및 운영 전문성을 보유하고 있는 경우

GWLB는 기존 벤더 요건이 없는 경우에는 **적합하지 않습니다**. 이 경우 Network Firewall이 더 간단하고 저렴하게 운영할 수 있습니다.

**AWS Shield Advanced**가 적합한 경우:

* 인터넷 연결 워크로드가 수익을 창출하며, 몇 분간의 다운타임도 측정 가능한 비용 손실로 이어지는 경우
* 복잡한 공격 완화를 위해 DDoS 대응 팀(DDoS Response Team) 액세스가 필요한 경우
* 공격 중 스케일링 비용에 대한 비용 보호가 필요한 경우
* 사전 예방적 대응(탐지된 공격 발생 시 AWS가 먼저 연락)이 필요한 경우

Shield Standard의 자동 L3/L4 보호로 충분하고 간헐적인 성능 저하 비용이 허용 가능한 수준인 워크로드에는 Shield Advanced가 **필요하지 않습니다**.

## 경계 제어와 다른 서비스의 결합 {#combining-perimeter-controls-with-other-services}

| 조합 | 경계 제어가 제공하는 기능 | 다른 서비스가 제공하는 기능 | 함께 사용하는 경우 |
| --- | --- | --- | --- |
| **Security Groups + VPC Lattice** | 대상 ENI별 액세스 제어 | IAM 인증 정책을 통한 서비스 수준 인증 및 권한 부여 | 항상 — Lattice가 서비스 간 인증을 처리하는 경우에도 Security Groups는 계속 활성 상태 유지 |
| **AWS WAF + CloudFront** | L7 요청 검사, 속도 제한, 지역 차단 | 글로벌 엣지 배포, TLS 종료, 캐싱, VPC Origins를 통한 오리진 격리 | 모든 인터넷 연결 L7 워크로드 — CloudFront의 AWS WAF가 트래픽이 리전에 도달하기 전에 검사 수행 |
| **AWS WAF + API Gateway** | 요청 필터링, IP 차단, 속도 제한 | API 관리, 스로틀링, 요청 유효성 검사, 권한 부여 | CloudFront 대신 API Gateway가 진입점인 API 우선 워크로드 |
| **Network Firewall + Transit Gateway** | 스테이트풀/스테이트리스 VPC 트래픽 검사 | VPC 간 및 하이브리드 라우팅 | 방화벽을 네트워크 기능 어태치먼트로 Transit Gateway에 직접 연결하고 정적 경로로 트래픽을 전달하는 중앙 집중식 검사 |
| **Network Firewall + Cloud WAN** | 스테이트풀/스테이트리스 VPC 트래픽 검사 | 네트워크 정책에 정의된 서비스 삽입을 통한 세그먼트 간 및 리전 간 라우팅 | Cloud WAN 코어 네트워크의 중앙 집중식 검사 — 수동 라우팅 테이블 대신 정책 변경으로 세그먼트 간 트래픽을 검사 VPC를 통해 라우팅 |
| **Network Firewall + VPC 인그레스 라우팅** | 워크로드 서브넷에 도달하기 전 인바운드 트래픽 검사 | IGW 엣지 라우팅 테이블이 트래픽을 방화벽 엔드포인트로 전달 | 인터넷 인바운드 트래픽의 VPC별 검사 |
| **Shield Advanced + AWS WAF** | DDoS 방어, DRT 액세스, 비용 보호 | 애플리케이션 계층 공격 완화, 자동 속도 제한 | Shield Advanced가 공격 중 DRT를 통해 AWS WAF에 긴급 규칙 배포 지시 가능 |
| **GWLB + Network Firewall** | 특수 워크로드를 위한 서드파티 어플라이언스 검사 | 표준 워크로드를 위한 AWS 관리형 검사 | 일부 트래픽에는 벤더별 기능이 필요하고 나머지에는 AWS 네이티브가 필요한 조직 |
| **Firewall Manager + 모든 경계 제어** | 중앙 집중식 정책 배포 및 규정 준수 모니터링 | 각 리소스에서의 개별 제어 적용 | 수동 정책 관리로 드리프트가 발생하는 모든 멀티 계정 환경(계정 10개 이상) |
| **Security Groups + 관리형 접두사 목록** | ENI별 액세스 제어 | RAM을 통한 공유 중앙 관리형 CIDR 집합 | 계정 간 여러 Security Groups에 동일한 소스/대상 CIDR이 필요한 경우 |
| **NACLs + Security Groups** | 서브넷 수준의 광범위한 거부 규칙 | 리소스별 세분화된 허용 규칙 | 심층 방어 — NACLs는 서브넷에 절대 도달해서는 안 되는 트래픽을 차단하고, Security Groups는 각 리소스에 도달해야 하는 트래픽을 허용 |

## 비용 영향 {#cost-implications}

경계 제어는 비용 면에서 상당한 차이가 있으며, 비용 모델을 이해하면 중복 검사에 과도한 비용을 지출하지 않고 적절하게 계층화할 수 있습니다.

| 서비스 | 비용 모델 | 일반적인 월별 비용 (리전당) | 비용 최적화 방법 |
| --- | --- | --- | --- |
| **Security Groups** | 무료 | 무료 | 불필요 — 항상 사용 |
| **Network ACLs** | 무료 | 무료 | 불필요 — 적절한 경우 항상 사용 |
| **AWS WAF** | WebACL당 + 규칙당 + 백만 요청당 ([요금](https://aws.amazon.com/waf/pricing/)) | 일반적인 워크로드에서 낮음~보통 | 규칙 통합; 다수의 사용자 지정 규칙 대신 관리형 규칙 그룹(정액제) 사용 |
| **AWS Shield Standard** | 무료 (자동) | 무료 | 불필요 — 항상 활성화 |
| **AWS Shield Advanced** | 조직당 월정액 구독 + 공격 중 데이터 전송 ([요금](https://aws.amazon.com/shield/pricing/)) | 상당한 고정 비용 | 단일 구독으로 조직 내 모든 계정 적용 |
| **AWS Network Firewall** | 엔드포인트 시간당 + GB당 처리 ([요금](https://aws.amazon.com/network-firewall/pricing/)) | VPC당 보통~높음 | 대용량 단순 필터링에는 스테이트리스 규칙 사용; 다중 AZ를 효율적으로 활용하여 엔드포인트 최소화 |
| **Gateway Load Balancer** | 엔드포인트 시간당 + GB당 처리 + 어플라이언스 비용 ([요금](https://aws.amazon.com/elasticloadbalancing/pricing/)) | 배포당 높음 | 어플라이언스 플릿 적정 규모 유지; 대상 어플라이언스에 Auto Scaling 그룹 사용 |
| **AWS Firewall Manager** | 리전당 정책당 ([요금](https://aws.amazon.com/firewall-manager/pricing/)) | 정책 수 및 리전에 따라 증가 | 가능한 경우 정책 통합; 소규모 조직의 경우 수동 관리가 더 저렴한지 평가 |

검사 경로의 처리 비용은 허브 요금과 방화벽 요금의 합산이므로, 신뢰 경계를 넘는 트래픽 흐름에만 검사 범위를 한정하세요. [모든 흐름이 아닌 신뢰 경계를 넘는 흐름 검사](#inspect-flows-that-cross-trust-boundaries-not-every-flow)를 참조하세요.

***핵심 인사이트:*** *Security Groups와 NACL은 무료입니다. AWS WAF는 제공하는 보호 수준에 비해 저렴합니다. Network Firewall과 GWLB는 비용이 높은 계층으로, GB당 처리 비용 대비 검사 가치가 정당화되는 곳에만 배포해야 하며, "모든 것을 검사"하는 방식으로 일괄 적용해서는 안 됩니다. L7에는 AWS WAF를, L3/L4에는 Security Groups를 비용 효율적인 기준선으로 사용하고, 더 깊은 검사가 필요한 경우에만 Network Firewall 또는 GWLB를 추가하세요.*

## 문서 {#documentation}

<div class="grid cards" markdown>

*   :material-file-document: **보안 그룹 문서**

    ---

    스테이트풀 추적 및 연결 추적 타임아웃을 포함한 보안 그룹 규칙, 제한 및 동작에 대한 전체 참조 문서입니다.

    [:octicons-arrow-right-24: 보안 그룹](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)

*   :material-file-document: **AWS WAF 개발자 가이드**

    ---

    WebACL, 규칙 그룹, 관리형 규칙, CloudFront·ALB·API Gateway와의 통합을 다루는 AWS WAF 전체 문서입니다.

    [:octicons-arrow-right-24: AWS WAF](https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html)

*   :material-file-document: **AWS Network Firewall 개발자 가이드**

    ---

    관리형 방화벽 검사를 위한 아키텍처, 배포 패턴, 규칙 그룹 구성 및 VPC 라우팅 통합에 대한 문서입니다.

    [:octicons-arrow-right-24: Network Firewall](https://docs.aws.amazon.com/network-firewall/latest/developerguide/what-is-aws-network-firewall.html)

*   :material-file-document: **Network Firewall 컨텍스트 인식 규칙**

    ---

    컨텍스트 스토어 설정, VPC·서브넷·보안 그룹·어태치먼트 ID에 대한 규칙 작성, 대상 매칭, 로깅 및 동기화 문제 해결에 대한 문서입니다.

    [:octicons-arrow-right-24: 컨텍스트 인식 규칙](https://docs.aws.amazon.com/network-firewall/latest/developerguide/context-aware-rules.html)

*   :material-file-document: **Network Firewall 규칙 그룹 용량 및 할당량**

    ---

    정책에서 규칙 그룹 용량을 설정하고 예약하는 방법, 그리고 규칙 그룹·정책·방화벽을 제한하는 할당량에 대한 문서입니다.

    [:octicons-arrow-right-24: 규칙 그룹 용량](https://docs.aws.amazon.com/network-firewall/latest/developerguide/nwfw-rule-group-capacity.html)

*   :material-shield-check: **AWS Shield 문서**

    ---

    Shield Standard 자동 보호 기능과 DRT 참여 및 비용 보호를 포함한 Shield Advanced 기능에 대한 문서입니다.

    [:octicons-arrow-right-24: AWS Shield](https://docs.aws.amazon.com/waf/latest/developerguide/shield-chapter.html)

*   :material-file-document: **AWS Firewall Manager 문서**

    ---

    AWS WAF, Shield, 보안 그룹, Network Firewall 및 DNS Firewall에 대한 계정 간 정책 관리 문서입니다.

    [:octicons-arrow-right-24: Firewall Manager](https://docs.aws.amazon.com/waf/latest/developerguide/fms-chapter.html)

*   :material-currency-usd: **AWS Network Firewall 요금**

    ---

    Network Firewall 배포 비용 계획을 위한 엔드포인트 시간당 요금 및 GB당 데이터 처리 요금에 대한 문서입니다.

    [:octicons-arrow-right-24: 요금](https://aws.amazon.com/network-firewall/pricing/)

</div>

## 관련 페이지 {#related-pages}

**다른 보안 주제와의 관계:**

* **[아웃바운드 제어](outbound.md)**: 경계 제어는 인바운드 경계를 보호하고, 아웃바운드 제어는 네트워크에서 나가는 트래픽을 관리합니다. 많은 서비스(Network Firewall, 보안 그룹)가 양방향을 모두 적용하며, 이 페이지는 인바운드 관점을 다룹니다.
* **[네트워크 세분화](segmentation.md)**: 경계 제어는 외부 경계를 보호하고, 세분화는 내부 워크로드 간 트래픽을 제어합니다. 보안 그룹은 두 가지 목적 모두에 활용됩니다. 경계 제어(인터넷 트래픽을 로드 밸런서에 허용)와 세분화 제어(백엔드-데이터베이스 간 통신 제한) 역할을 동시에 수행합니다.

**기반 주제와의 관계:**

* **[Amazon VPC](../foundation/vpc.md)**: VPC는 대부분의 경계 제어가 적용되는 네트워크 경계입니다. VPC 설계(서브넷 계층, 라우팅 테이블)는 Network Firewall 엔드포인트와 GWLB 엔드포인트를 배치할 수 있는 위치를 직접 결정합니다.
* **[서브넷](../foundation/subnets.md)**: 서브넷 계층 설계 시 전용 방화벽 서브넷을 고려해야 합니다. NACL은 서브넷 수준에서 적용되므로, 서브넷 경계가 스테이트리스 거부 규칙의 적용 지점이 됩니다.

**연결 주제와의 관계:**

* **[인터넷 연결](../connectivity/internet.md)**: 인터넷 연결은 인그레스 및 이그레스 패턴을 다루고, 이 페이지는 해당 패턴을 보호하는 보안 제어를 다룹니다. 두 페이지는 상호 보완적입니다. 아키텍처는 인터넷 연결 페이지를, 그 위에 적용되는 보안 제어는 이 페이지를 참고하세요.

**애플리케이션 네트워킹 주제와의 관계:**

* **[로드 밸런싱](../application-networking/load-balancing.md)**: 로드 밸런서는 경계 제어의 주요 대상입니다. ALB/NLB의 보안 그룹, ALB의 AWS WAF, 로드 밸런서 서브넷 앞단의 Network Firewall 검사가 이에 해당합니다.
