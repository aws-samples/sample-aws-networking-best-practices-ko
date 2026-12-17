# 아웃바운드 제어 {#outbound-controls}

!!! info "사전 요구 사항"
    이 섹션은 [Amazon VPC](../foundation/vpc.md), [서브넷](../foundation/subnets.md), [인터넷 연결](../connectivity/internet.md), [경계 제어](perimeter-inbound.md)에 대한 이해를 전제로 합니다. AWS 네트워킹 기초가 처음이라면 해당 항목을 먼저 검토하세요.

아웃바운드 제어는 워크로드가 인터넷에서 접근할 수 있는 대상과 트래픽이 환경을 떠나기 전에 어떻게 필터링되는지를 결정합니다. [인터넷 연결](../connectivity/internet.md) 페이지에서는 이그레스가 *어디서* 발생하는지(중앙 집중식 vs. 분산형, IPv4 vs. IPv6)에 대한 아키텍처 선택을 다룹니다. 이 페이지는 보안 관점에 초점을 맞춥니다. 즉, *무엇*이 허용되는지, *어떻게* 이를 적용하는지, 그리고 이그레스에 대한 심층 방어가 인그레스만큼 중요한 *이유*를 설명합니다.

핵심 원칙은 단순합니다. **아웃바운드는 기본 거부, 예외적으로 허용**입니다. 대부분의 프로덕션 워크로드는 소수의 잘 정의된 외부 대상, 즉 특정 AWS 서비스 엔드포인트, 일부 서드파티 API, OS 패키지 저장소에만 접근하면 됩니다. 그 외 모든 것은 불필요한 공격 표면입니다. 제한 없는 이그레스 경로는 데이터 유출, 명령 및 제어(C&C) 콜백, 공급망 침해를 가능하게 하는 가장 일반적인 요인입니다. 아웃바운드 제어는 이러한 경로를 차단하기 위해 존재합니다.

AWS는 이그레스 필터링을 위한 여러 계층을 제공하며, 각 계층은 스택의 서로 다른 수준에서 동작합니다. 올바른 접근 방식은 하나를 선택하는 것이 아니라, 한 제어에서 발생한 허점을 다음 계층이 잡아낼 수 있도록 계층화하는 것입니다.

![워크로드에서 보안 그룹, DNS Firewall, Network Firewall, NAT 게이트웨이를 거쳐 인터넷으로 이어지는 심층 방어 파이프라인을 보여주는 아웃바운드 제어 계층](../assets/security/outbound-layers.png)
/// caption
아웃바운드 제어 계층 — [Drawio 소스](../assets/security/outbound-layers.drawio)
///

각 계층은 고유한 기능을 추가합니다. 보안 그룹은 인스턴스 수준에서 포트 및 프로토콜 제한을 적용하고, DNS Firewall은 연결이 시도되기 전에 승인되지 않은 도메인의 이름 확인을 차단하며, Network Firewall은 실제 트래픽에서 프로토콜 위반 및 알려진 악성 시그니처를 검사하고, 이그레스 경로(NAT 게이트웨이 또는 이그레스 전용 IGW)는 트래픽이 나가는 위치를 결정합니다. 이 계층들이 함께 파이프라인을 형성하여 각 계층이 이전 계층에서 잡아내지 못한 것을 처리합니다.

## 주요 기능 {#key-capabilities}

<div class="grid cards" markdown>

*   :material-shield-lock: **보안 그룹 (아웃바운드 규칙)**

    ---

    이그레스 제어의 첫 번째 방어선입니다. 스테이트풀 규칙을 통해 워크로드가 접근할 수 있는 포트, 프로토콜, 대상 CIDR 또는 접두사 목록을 제한합니다. 비용이 없으며 ENI 수준에서 적용되고, 트래픽이 네트워크에 도달하기 전에 평가됩니다.

*   :material-dns: **Route 53 DNS Firewall**

    ---

    DNS 확인 계층에서의 도메인 기반 아웃바운드 필터링입니다. 도메인 이름으로 차단 또는 허용하여, 워크로드가 알려진 악성 또는 비인가 대상을 확인하지 못하도록 방지하는 가장 저렴하고 빠른 방법입니다. 계정 또는 조직 내 모든 VPC에 적용됩니다.

*   :material-fire: **AWS Network Firewall (이그레스 규칙)**

    ---

    아웃바운드 트래픽에 대한 스테이트풀 딥 패킷 검사를 제공합니다. 도메인 필터링, Suricata 호환 IPS 시그니처, 프로토콜 인식 규칙을 지원합니다. 명시적 프록시 및 NAT 용도로 사용하려면 NAT/프록시 방화벽으로 생성해야 하며, 기존 방화벽을 변환할 수 없고 [기타 설정](https://docs.aws.amazon.com/network-firewall/latest/developerguide/nfw-proxy-considerations.html)도 생성 시 고정됩니다. 전체 트래픽 검사를 위한 고기능 옵션입니다.

*   :material-lan-connect: **VPC 엔드포인트 (AWS PrivateLink)**

    ---

    AWS 서비스 트래픽의 이그레스를 완전히 제거합니다. S3 및 DynamoDB용 게이트웨이 엔드포인트는 무료이며, 인터페이스 엔드포인트는 API 호출을 NAT 경로에서 벗어나 AWS 네트워크 내부로 유지합니다. 필터가 아닌 경로 제거 방식입니다.

*   :material-shield-account: **AWS Firewall Manager**

    ---

    AWS Organization 내 모든 계정에 걸쳐 DNS Firewall 규칙, Network Firewall 정책, 보안 그룹 규칙을 중앙 집중식으로 관리합니다. 다중 계정 이그레스 거버넌스를 실용적으로 구현하는 컨트롤 플레인입니다.

</div>

## 이그레스(Egress)를 위한 심층 방어 {#defense-in-depth-for-egress}

위의 계층들은 서로 대안 관계가 아니라 상호 보완적입니다. 각 계층은 서로 다른 유형의 위협을 차단하며, 올바르게 중첩하면 비용 대비 보호 범위가 크게 향상됩니다.

### 계층 1: 보안 그룹 (무료, 상시 적용) {#layer-1-security-groups-free-always-on}

보안 그룹 아웃바운드 규칙은 기본 기준선입니다. 모든 ENI에 적용되고, 비용이 없으며, 트래픽이 인스턴스를 떠나기 전에 평가됩니다. 단, 도메인 이름이 아닌 IP 주소와 포트를 기준으로 동작한다는 한계가 있습니다. CDN을 앞단에 둔 서비스와 동적 IP가 일반화된 환경에서는 IP 기반 필터링만으로는 아웃바운드 제어가 충분하지 않습니다.

**보안 그룹이 차단하는 것**: 절대 사용해서는 안 되는 포트나 프로토콜에 접근하려는 워크로드(예: 외부로 나가는 SSH, 웹 서버에서 나가는 SMTP, 임의의 고번호 포트). 또한 다른 보안 그룹의 인바운드 규칙과 결합하면 횡적 이동(lateral movement)도 제한할 수 있습니다.

**보안 그룹이 놓치는 것**: 정상적인 HTTPS 트래픽과 동일한 포트 443을 사용하는 C2 서버에 접근하는 침해된 워크로드. 보안 그룹은 `api.legitimate-vendor.com`과 `evil-c2.attacker.com`이 각각 다른 IP로 해석되더라도, 둘 다 포트 443을 사용한다면 구분할 수 없습니다.

### 계층 2: Route 53 DNS Firewall (저비용, 높은 보호 범위) {#layer-2-route-53-dns-firewall-low-cost-high-coverage}

DNS Firewall은 해석(resolution) 계층에서 동작합니다. VPC의 Route 53 Resolver로 들어오는 DNS 쿼리를 가로채어 응답을 반환하기 전에 도메인 목록과 대조합니다. 도메인이 차단되면 워크로드는 연결할 IP 주소 자체를 받지 못하므로, 연결이 시작되기 전에 차단됩니다.

이는 비용 대비 가장 높은 가치를 제공하는 단일 이그레스 제어 수단입니다. DNS Firewall의 요금은 처리된 쿼리 수를 기준으로 책정되며(백만 쿼리당 수 센트 미만), 실제 트래픽을 검사하는 것보다 수십 배 저렴합니다. 공격자는 자신의 인프라에 도달하기 위해 DNS 해석이 필요하므로, 대부분의 데이터 유출 및 C2 패턴을 차단할 수 있습니다.

**DNS Firewall이 차단하는 것**: 알려진 악성 도메인 해석, DNS 터널링(관리형 위협 인텔리전스 도메인 목록 활용), 허용 목록 모드 운영 시 목록에 없는 모든 도메인 해석.

**DNS Firewall이 놓치는 것**: 하드코딩된 IP로의 트래픽(DNS 해석 불필요), VPC 리졸버를 우회하는 DNS-over-HTTPS, 그리고 유출 채널로 악용되는 정상 도메인(예: 정상적인 `s3.amazonaws.com` 엔드포인트를 통해 공격자가 제어하는 S3 버킷으로 데이터를 업로드하는 경우).

***핵심 인사이트:*** *DNS Firewall은 모든 VPC에 가장 먼저 배포해야 할 이그레스 제어 수단입니다. 이그레스가 중앙 집중식이든 분산형이든 관계없이 동작하며, 가장 낮은 비용으로 가장 넓은 위협 표면을 커버합니다.*

### 계층 3: AWS Network Firewall (전체 검사) {#layer-3-aws-network-firewall-full-inspection}

Network Firewall은 데이터 경로에 위치하여 실제 트래픽을 검사합니다. TLS ClientHello의 SNI 필드나 HTTP의 Host 헤더를 기반으로 도메인 이름을 필터링하고, Suricata 호환 IPS 시그니처를 적용하여 알려진 악성 패턴을 탐지하며, 프로토콜 준수 여부를 강제할 수 있습니다. 이 계층은 DNS Firewall이 놓치는 것들을 차단합니다. 즉, 하드코딩된 IP 연결, 프로토콜 수준의 이상 징후, 그리고 패킷 스트림에서만 식별 가능한 트래픽 패턴이 이에 해당합니다.

**Network Firewall이 차단하는 것**: DNS 해석 없이 IP로 직접 연결하는 아웃바운드 연결, TLS를 통한 비인가 도메인(SNI 검사 활용), SFTP·SSH 등 비TLS 프로토콜을 통한 비인가 도메인(해석된 IP 검증 및 해석된 도메인 규칙 활용), 프로토콜 위반, 알려진 익스플로잇 시그니처, 행동 기반 IPS 규칙에 매칭되는 트래픽.

**Network Firewall의 비용**: 엔드포인트 시간당 요금과 GB당 트래픽 처리 요금이 발생합니다. 테라바이트 규모의 아웃바운드 트래픽을 처리하는 중앙 집중식 이그레스 VPC에서는 Network Firewall 비용이 상당할 수 있습니다. 이것이 바로 DNS Firewall을 첫 번째 계층으로 두는 것이 중요한 이유입니다. 비인가 목적지를 트래픽 발생 전에 차단함으로써 전체 검사가 필요한 트래픽 양을 줄일 수 있습니다.

**규칙이 적용되는 워크로드**: 규칙은 목적지뿐만 아니라 소스 워크로드를 기준으로도 범위를 지정할 수 있습니다. Amazon ECS와 Amazon EKS의 경우, 컨테이너 연결(container association)을 통해 규칙의 소스 IP 집합이 실행 중인 태스크 및 파드와 동기화되므로, 동일한 VPC를 공유하는 워크로드에 서로 다른 이그레스 정책을 적용할 수 있습니다([컨테이너 워크로드에 이그레스 규칙 범위 지정](#scope-egress-rules-to-container-workloads) 참조).

### 계층 4: VPC 엔드포인트 (경로 제거) {#layer-4-vpc-endpoints-path-elimination}

VPC 엔드포인트는 트래픽을 필터링하는 것이 아니라, 이그레스 경로에서 트래픽 자체를 제거합니다. VPC 엔드포인트를 통해 S3, DynamoDB 및 기타 AWS 서비스로 향하는 트래픽은 NAT 게이트웨이를 거치지 않고, Network Firewall 이그레스 규칙에도 적용되지 않으며, AWS 네트워크를 벗어나지 않습니다. 이를 통해 비용이 절감되고(NAT 처리 요금 없음), 공격 표면이 줄어들며(가로챌 인터넷 경로 없음), 검사 계층이 처리해야 할 트래픽 양도 감소합니다.

***핵심 인사이트:*** *가장 안전한 아웃바운드 트래픽은 인터넷에 도달하지 않는 트래픽입니다. 이그레스 필터를 조정하기 전에, 워크로드가 사용하는 모든 AWS 서비스에 대해 VPC 엔드포인트를 먼저 배포하세요.*

## 모범 사례 {#best-practices}

### 도메인 기반 필터링 {#domain-based-filtering}

#### 아웃바운드 제어에는 IP 기반 필터링보다 도메인 기반 필터링을 우선 사용 {#prefer-domain-based-filtering-over-ip-based-filtering-for-outbound-controls}

IP 주소는 인터넷 목적지를 식별하는 데 불안정한 식별자입니다. CDN은 IP를 순환하고, SaaS 공급자는 테넌트 간에 IP를 공유하며, 클라우드 서비스는 동적 풀에서 IP를 할당합니다. IP 허용 목록은 지속적인 유지 관리가 필요하며, 공급자가 인프라를 변경하면 조용히 중단됩니다. **도메인 이름이 안정적인 식별자입니다**.

두 계층에서 도메인을 필터링하세요. DNS Firewall이 기본 필터입니다. 가장 저렴하고 가장 이른 시점인 DNS 조회 시점에 차단합니다. Network Firewall은 데이터 경로의 보조 수단입니다. TLS의 SNI 또는 HTTP의 Host 헤더를 매칭하므로, DNS를 건너뛰고 하드코딩된 IP로 직접 연결하는 클라이언트도 잡아냅니다. [Resolved IP validation](https://docs.aws.amazon.com/network-firewall/latest/developerguide/route53-resolved-ip-validation.html)은 이 보조 수단의 남은 허점을 닫습니다. Network Firewall은 각 연결의 목적지 IP가 VPC의 Route 53 Resolver에서 반환된 것인지 확인하므로, 클라이언트가 허용된 SNI 또는 Host 헤더를 다른 IP로 전송할 수 없습니다. SFTP, SSH 등 비 TLS 프로토콜에서 도메인을 필터링하려면 resolved-domain 규칙과 함께 사용하고, 적용하기 전에 [알림 모드로 롤아웃](#roll-out-resolved-ip-validation-in-alert-mode)하세요.

NAT/Proxy 방화벽에서는 클라이언트가 아닌 프록시가 각 목적지를 조회하며, 해당 쿼리도 방화벽을 통과합니다. 기본 차단 정책에서는 각 도메인에 두 개의 허용 규칙을 사용하세요. 프록시가 도메인을 조회하고 `CONNECT` 터널을 열 수 있도록 DNS 규칙을 추가하고, 클라이언트가 허용된 도메인으로 터널을 열고 내부에서 다른 SNI로 전환하지 못하도록 TLS SNI 규칙을 추가합니다. 도메인을 차단할 때 지연이 발생할 수 있습니다. 프록시가 DNS 응답을 캐시하므로, 새 차단 규칙은 캐시된 항목이 만료된 후에만 적용됩니다.

| 필터링 방식 | 장점 | 단점 |
| --- | --- | --- |
| **IP 기반 (보안 그룹, NACL)** | 비용 없음, 항상 사용 가능, 추가 서비스 불필요 | IP가 변경되고, CDN이 IP를 공유하며, SaaS 목적지에 대해 유지 관리 불가 |
| **DNS 기반 도메인 필터링 (DNS Firewall)** | 저렴하고, 연결 시작 전에 차단하며, 모든 프로토콜 커버 | 하드코딩된 IP, DNS-over-HTTPS, 또는 IP 리터럴 URL로 우회 가능 |
| **데이터 경로 기반 도메인 필터링 (Network Firewall, 라우팅 또는 NAT/Proxy)** | IP 조회 방식에 관계없이 연결을 잡아냄; resolved IP validation을 사용하면 비 TLS 프로토콜을 커버하고 SNI 스푸핑에 저항 | 검사 비용 추가; URL 경로에는 [TLS 검사](#decrypt-only-the-flows-that-need-content-inspection) 필요; NAT/Proxy는 클라이언트 프록시 설정 필요; resolved IP validation은 전용 DNS Firewall 규칙 그룹과 영역 정렬 라우팅 필요 ([알림 모드로 resolved IP validation 롤아웃](#roll-out-resolved-ip-validation-in-alert-mode) 참조) |

#### 도메인 허용 목록으로 이그레스를 기본 차단으로 설정 {#make-egress-default-deny-with-a-domain-allow-list}

이그레스를 기본 차단으로 설정하고 워크로드에 필요한 도메인만 허용하세요. 알려진 양호한 도메인 목록은 달성 가능하며 변경이 느립니다. 모든 악성 목적지 목록은 불가능하며, 차단 목록은 임의의 새 호스트로의 데이터 유출을 열어 둡니다. Network Firewall 도메인 필터링이 적용 지점을 제공하지만, 정책이 다음과 같이 구성될 때만 기본 차단 제어가 됩니다. 아래 단계는 AWS가 새 방화벽에 권장하는 Next Generation 정책을 먼저 설명하고, 기존 방화벽을 위한 Classic strict-order 동등 방식을 이어서 설명합니다.

1. **정책 유형과 기본 작업을 선택합니다.**
   * **Next Generation 정책:** 방화벽 엔진이 기본적으로 차단하므로, 허용 규칙과 일치하지 않는 트래픽은 차단되고 [방화벽 기본 작업](https://docs.aws.amazon.com/network-firewall/latest/developerguide/firewall-policy-v2-default-action.html)은 Drop으로 유지됩니다. 도메인에 대한 허용 규칙을 작성하고 나머지는 기본 작업이 처리하도록 합니다.
   * **Classic 정책:** strict 규칙 순서를 사용하고, 도메인 목록 허용 목록의 기본값으로 Drop established와 Alert established를 사용합니다. 이는 [문서](https://docs.aws.amazon.com/network-firewall/latest/developerguide/suricata-rule-evaluation-order.html)에서 strict-order 도메인 목록 규칙 그룹에 권장하는 방식입니다. 콘솔에서 established 변형과 Application 변형을 혼합할 수 없고, 알림 작업 없이는 기본 차단이 로깅되지 않으므로, 각 차단 작업에 일치하는 알림 작업을 쌍으로 사용하세요. 워크로드가 SSH, SMTP, FTP 배너 등 서버 우선 프로토콜을 사용하거나, 애플리케이션 계층 규칙이 여러 패킷에 걸친 데이터를 매칭할 때는 Application drop established (서버 방향 전용) 변형을 사용하세요. TLS SNI 또는 HTTP Host 헤더가 도착할 때까지 결정을 보류합니다.
   * **Drop all을 사용하지 마세요.** SNI가 도착하기 전에 TCP 핸드셰이크를 차단하므로, 도메인 허용 규칙이 절대 매칭되지 않아 허용된 도메인이 타임아웃됩니다.
   * **UDP 및 ICMP 트래픽을 계획하세요.** 모든 established 전용 기본값은 방향에 관계없이 UDP와 ICMP를 차단합니다. 도메인 규칙이 대기할 established 상태가 없기 때문입니다. NTP, Route 53 Resolver 이외의 리졸버로의 DNS, QUIC는 명시적 통과 규칙이나 의도적인 차단이 필요합니다. 이것이 서비스 시작 후 가장 먼저 중단되는 항목입니다.
2. **`tls.sni`와 `http.host` 모두에서 필요한 도메인을 허용하고, 관찰된 트래픽에서 첫 번째 목록을 구성합니다.** [트래픽 분석 모드](https://docs.aws.amazon.com/network-firewall/latest/developerguide/reporting.html)는 HTTP 및 HTTPS 도메인만 보고합니다. 활성화하면 수집이 시작되고, 문서에서는 전체 보고서를 위해 30일을 기다리도록 권장하며, 30일마다 트래픽 유형별로 보고서를 하나씩 생성할 수 있으므로 롤아웃 계획에 해당 주기를 포함하세요. SSH, SFTP, SMTP 등 비 HTTP 이그레스는 VPC Flow Logs에서, DNS 측은 [자동화된 허용 목록 규칙으로 허용 목록 구성](#build-the-allow-list-with-an-automated-allowlist-rule)에서 가져오세요. 관찰된 목록에는 기존 침해가 이미 연결하는 도메인도 포함될 수 있으므로, 각 팀이 필요하다고 말하는 것과 관찰된 도메인을 검토하세요.
3. **먼저 알림 기본값으로 실행한 후 차단을 추가합니다.** 기본 차단 설계에서 관찰할 규칙은 허용 규칙이 아닙니다. 차단 규칙은 기본 작업이므로, 알림 기본 작업(Next Generation 정책의 Alert, 또는 Classic 정책의 alert 변형)으로 정책을 실행하고 차단 기본값 없이 차단될 내용을 검토한 후 차단을 추가하세요. 새 또는 마이그레이션된 Next Generation 정책의 경우, 모니터 모드가 전체 정책 대안입니다. [새 차단 규칙을 비적용 작업으로 먼저 롤아웃](#roll-out-new-blocking-rules-in-a-non-enforcing-action-first)을 참조하세요.
4. **resolved-domain 규칙과 함께 resolved IP validation을 추가합니다.** SNI의 허용된 이름이 클라이언트가 해당 이름의 주소로 연결한다는 것을 보장하지 않습니다. [Resolved IP validation](https://docs.aws.amazon.com/network-firewall/latest/developerguide/route53-resolved-ip-validation.html)은 Route 53 Resolver가 목적지 IP 주소를 반환했는지 확인하며, TLS 검사 없이 작동합니다. 유효성 검사는 가용 영역 범위이며, 클라이언트의 영역을 전달하는 방화벽은 Transit Gateway에 기본으로 연결된 방화벽뿐이므로, 중앙 집중식 설계에는 해당 어태치먼트 유형이나 각 VPC의 분산형 방화벽이 필요합니다. 다른 중앙 집중식 설계에서는 적용하기 전에 알림 모드에서 `DnsAzUnavailableFlows`가 0으로 유지되는지 확인하세요. 다른 영역에서 방화벽에 도달하는 흐름은 유효성 검사를 할 수 없습니다. [알림 모드로 resolved IP validation 롤아웃](#roll-out-resolved-ip-validation-in-alert-mode)을 참조하세요.
5. **DNS Firewall을 첫 번째이자 가장 저렴한 계층으로 유지하되, 유일한 계층으로 사용하지 마세요.** [민감한 워크로드에 DNS Firewall을 허용 목록 모드로 사용](#use-dns-firewall-in-allow-list-mode-for-sensitive-workloads)에서 설명한 대로입니다.
6. **요구 사항이 있는 경우에만 콘텐츠 검사를 추가합니다.** 허용 목록이 기본 제어이며 TLS 검사는 추가 사항입니다. [복호화 없이 도메인 허용 목록을 기본으로 사용](#default-to-domain-allow-listing-without-decryption)과 [콘텐츠 검사가 필요한 흐름만 복호화](#decrypt-only-the-flows-that-need-content-inspection)를 참조하고, AWS 서비스 트래픽에는 VPC 엔드포인트와 데이터 경계를 사용하세요.

| 대안 | 기본값이 아닌 이유 |
| --- | --- |
| **알려진 악성 도메인 차단 목록** | 새 목적지를 따라잡을 수 없으며, 임의의 호스트로의 데이터 유출을 열어 둠 |
| **DNS Firewall만 사용** | 저렴하고 광범위하지만, 하드코딩된 IP 주소나 DNS over HTTPS를 사용하는 클라이언트가 우회 가능 |
| **SNI 전용 허용 목록** | 클라이언트가 SNI에 허용된 이름을 보내고 다른 주소로 연결할 수 있음; resolved IP validation이 복호화 없이 이를 해결 |
| **콘텐츠 검사를 기본 제어로 사용** | Network Firewall에는 분류기 기반 데이터 손실 방지 기능이 없으므로, 콘텐츠 규칙은 허용 목록을 대체하는 것이 아니라 추가됨 ([복호화 없이 도메인 허용 목록을 기본으로 사용](#default-to-domain-allow-listing-without-decryption) 참조) |
| **Drop all을 기본 작업으로 사용** | SNI가 도착하기 전에 핸드셰이크를 차단하므로 허용 규칙이 절대 매칭되지 않음 |

두 주소 패밀리 모두 동일한 정책이 필요합니다. 도메인 규칙은 이름으로 매칭하며 IPv4와 IPv6 트래픽 모두에 적용되지만, 중앙 집중식 NAT/Proxy 설계는 IPv4 NAT를 사용하므로 IPv6 트래픽도 방화벽 엔드포인트에 도달하는지 확인하세요 ([관리형 NAT66이 없음을 이해](#understand-that-there-is-no-managed-nat66) 참조).

***핵심 인사이트:*** *기본 차단 정책과 함께 목적지 허용 목록을 사용하는 것이 기본 이그레스 제어입니다. DNS Firewall, resolved IP validation, 선택적 콘텐츠 검사는 각각 허용 목록이 남기는 허점을 커버하며, 어느 것도 허용 목록을 대체하지 않습니다.*

#### 알림 모드로 resolved IP validation 롤아웃 {#roll-out-resolved-ip-validation-in-alert-mode}

적용 시, resolved IP validation은 Route 53 Resolver가 반환하지 않은 IP 주소로의 연결을 차단합니다. 합법적인 연결도 포함됩니다. 적용 전에 다음을 확인하세요:

* **전용 규칙 그룹** — 이 방화벽 뒤의 VPC에만 연결된 빈 DNS Firewall 규칙 그룹을 사용하세요. 연결된 VPC는 하나의 조회 풀을 공유하므로, 조직 전체 [Firewall Manager](#use-aws-firewall-manager-for-cross-account-dns-firewall-rules) 규칙 그룹은 방화벽이 허용하는 범위를 넓힙니다.
* **먼저 알림** — `DnsUnresolvedFlows`가 안정될 때까지 `ALERT`로 실행하고(일반적으로 약 24시간, 클라이언트 DNS 캐시가 갱신되는 동안), 그 후 `DROP` 또는 `REJECT`로 전환하세요.
* **다른 곳에서 조회하는 클라이언트** — 사용자 지정 DNS 서버, DNS-over-HTTPS, 하드코딩된 IP는 유효성 검사에 실패합니다. 합법적인 경우는 bypass 또는 소스 범위로 제외하세요.
* **가용 영역** — 트래픽을 자체 영역의 방화벽 엔드포인트에 유지하거나, Transit Gateway 연결 방화벽을 사용하세요. resolved-domain 규칙을 추가하기 전에 `DnsAzUnavailableFlows`가 0인지 확인하세요. 지원되지 않는 영역에서는 검사하는 모든 트래픽을 차단합니다.

이 기능은 추가 요금이 없으며, Network Firewall과 DNS Firewall을 모두 제공하는 상용 리전에서 사용 가능하고, IP 버전에 관계없이 작동합니다. 동일한 알림 우선 원칙이 모든 새 차단 규칙에 적용됩니다. [새 차단 규칙을 비적용 작업으로 먼저 롤아웃](#roll-out-new-blocking-rules-in-a-non-enforcing-action-first)을 참조하세요.

#### 민감한 워크로드에 DNS Firewall을 허용 목록 모드로 사용 {#use-dns-firewall-in-allow-list-mode-for-sensitive-workloads}

민감한 데이터를 처리하거나 규제 환경에서 운영되는 워크로드의 경우, 허용된 도메인의 명시적 허용 목록으로 DNS Firewall을 구성하고 나머지는 모두 차단하세요. 이는 기본값을 반전시킵니다. 알려진 악성 도메인을 차단하는 대신(위협 인텔리전스를 지속적으로 업데이트해야 함), 알려진 양호한 도메인만 허용하고 나머지는 거부합니다.

허용 목록 모드는 운영 부담이 더 큽니다. 새로운 외부 의존성마다 규칙 업데이트가 필요합니다. 하지만 전체 범주의 데이터 유출 위험을 제거합니다. 애플리케이션 팀이 변경 관리 시스템을 통해 도메인 추가를 요청할 수 있는 셀프 서비스 프로세스와 함께 사용하세요.

#### 자동화된 허용 목록 규칙으로 허용 목록 구성 {#build-the-allow-list-with-an-automated-allowlist-rule}

워크로드에 필요한 모든 도메인을 미리 알 수 없는 경우, DNS Firewall이 허용 목록의 첫 번째 버전을 구성하도록 하세요. [자동화된 허용 목록 규칙](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/firewall-advanced-automated-allowlists.html)은 `ALLOW` 작업을 가진 DNS Firewall Advanced 규칙입니다. DNS Firewall은 규칙 그룹이 연결된 모든 VPC의 쿼리를 읽습니다. Amazon Route 53 Profiles(Profiles)를 통해 규칙 그룹을 사용하거나 Firewall Manager 또는 AWS Resource Access Manager(AWS RAM)를 통해 수신하는 VPC도 포함됩니다. 1시간에서 1주일까지 선택한 되돌아보기 기간 동안 해당 VPC가 쿼리한 도메인을 관찰된 도메인으로 나열합니다. 검토 후 원하는 도메인을 규칙의 도메인 목록에 추가합니다. 규칙은 모든 DNS 쿼리 유형에 적용되므로, 듀얼 스택 워크로드의 AAAA 쿼리도 관찰 목록에 포함되고 A 쿼리와 마찬가지로 허용 목록에 의해 커버됩니다.

이 규칙은 DNS Firewall Advanced 티어가 필요하며, DNS Firewall Advanced 규칙으로 [청구](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/firewall-advanced-automated-allowlists.html#firewall-advanced-automated-allowlists-pricing)됩니다([Amazon Route 53 요금](https://aws.amazon.com/route53/pricing/) 참조). AWS GovCloud(US) 또는 중국 리전에서는 [사용할 수 없습니다](https://aws.amazon.com/about-aws/whats-new/2026/11/route-53-dns-firewall-auto-allowlists/). 사용할 수 없는 경우 수동으로 유지 관리되는 허용 목록을 유지하고, 계획 전에 현재 리전 가용성을 확인하세요.

우선순위 번호(낮을수록 먼저 실행)를 사용하여 다음 순서로 규칙 그룹을 구성하세요:

1. 선택적으로, 알려진 위협을 차단하는 규칙을 먼저 배치하여 관찰된 도메인을 승인해도 위협 차단을 재정의할 수 없도록 합니다. 동일한 규칙 그룹에서 자동화된 허용 목록 규칙보다 낮은 우선순위 번호를 부여하세요. 다른 규칙 그룹에 있는 경우, 해당 그룹을 자동화된 허용 목록 규칙 그룹보다 낮은 우선순위 번호로 VPC에 연결하세요.
2. 자동화된 허용 목록 규칙.
3. 자동화된 허용 목록 규칙보다 높은 우선순위 번호로, 와일드카드 `*`를 포함하는 도메인 목록을 사용하여 다른 모든 도메인을 차단하는 규칙.

다음 사항을 염두에 두세요:

* **전체 차단 규칙을 마지막에 추가하세요.** 없으면 아무것도 적용되지 않고, 검토를 위한 새 항목도 표시되지 않습니다. DNS Firewall은 규칙이 쿼리를 차단할 때만 도메인을 관찰 목록에 추가하며, 다른 규칙 그룹의 위협 차단 규칙도 포함됩니다. 관찰된 도메인을 검토하고, 워크로드에 필요한 도메인을 추가하고 리디렉션 대상을 확인한 후 전체 차단 규칙을 추가하세요. 도메인 허용이 적용되는 데 최대 약 1시간이 걸릴 수 있으므로, 목록이 완성되기 전에 추가된 전체 차단 규칙은 합법적인 트래픽을 차단합니다.
* **되돌아보기 기간을 정상 활동을 커버하도록 설정하세요.** 규칙을 생성한 후에는 변경할 수 없으므로, 변경하려면 규칙을 삭제하고 다시 생성해야 합니다. 주간 배치 실행 등 주기적인 작업을 포함할 만큼 충분히 긴 기간을 선택하세요.
* **규칙을 생성한 직후 관찰된 도메인을 검토하세요.** VPC가 계속 쿼리하고 어떤 규칙도 차단하지 않는 되돌아보기 기간의 도메인은 약 하루 내에 `ALLOWED`로 이동합니다.
* **시작 전에 Resolver 쿼리 로깅을 활성화하세요.** 관찰 목록은 VPC가 쿼리한 이름을 보여주며, CNAME 대상 등 응답의 대상은 표시하지 않습니다. [쿼리 로그](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-query-logs.html)는 이를 찾을 수 있는 유일한 곳이며, 로깅을 구성한 후에 이루어진 쿼리만 포함합니다. 다른 계정의 VPC의 경우, 응답은 해당 VPC가 사용하는 쿼리 로깅 구성에 있습니다. 전체 차단 규칙을 추가하기 전에 로그를 확인하고 대상 또는 이를 커버하는 와일드카드 도메인을 추가하세요. 그렇지 않으면 해당 도메인에 대한 쿼리가 차단됩니다.
* **VPC 또는 계정이 추가될 때 다시 검토하세요.** 첫 번째 관찰 목록은 규칙을 생성할 때 연결된 VPC만 반영합니다. 나중에 연결된 VPC는 되돌아보기 기록이 없으며, DNS Firewall은 연결 후 쿼리하는 도메인만 추가합니다. Firewall Manager는 새 VPC와 계정을 자동으로 연결하므로, 새 VPC가 목록에 없는 의존성을 가진 전체 차단 규칙에 진입할 수 있어 쿼리가 차단됩니다. 새 VPC 또는 계정이 정책 범위에 추가될 때마다 관찰된 도메인을 검토하세요.
* **승인을 검토 단계로 처리하세요.** 규칙 그룹의 소유자만 관찰된 도메인을 볼 수 있습니다. 공유 규칙 그룹의 경우, DNS Firewall은 모든 VPC의 트래픽을 합산하며 어떤 VPC 또는 계정이 도메인을 쿼리했는지 표시하지 않습니다. 멀티 계정 모델에서 중앙 팀은 어떤 워크로드가 필요한지 모르고 도메인을 승인합니다. 승인은 모든 계정의 이그레스를 넓힐 수 있고, 거부는 단일 계정을 중단시킬 수 있습니다. 관찰된 도메인에는 다른 규칙이 차단한 도메인도 포함될 수 있습니다. 각 승인을 위의 허용 목록 모드에서 설명한 애플리케이션 팀 요청 프로세스에 연결하고, 각 도메인을 신중하게 승인하세요.
* **규칙 외부에 목록 사본을 보관하세요.** 규칙을 삭제하면 도메인 목록도 삭제되며, 새 규칙은 새 목록으로 시작하고 이전 규칙의 관찰되거나 거부된 도메인이 없습니다. 새 규칙을 시드하는 유일한 방법은 생성 시 일회성 가져오기이며, 소스는 소유한 완성된 리전별 도메인 목록이어야 합니다. 규칙 자체 목록, AWS 관리형 도메인 목록, 또는 다른 자동화된 허용 목록 목록은 사용할 수 없습니다. 승인된 도메인을 코드로 유지하려면 고객 소유 도메인 목록을 유지하고 각 승인을 해당 목록에 미러링하세요.
* **규칙의 한도를 계획하세요.** 규칙 그룹은 하나의 자동화된 허용 목록 규칙을 보유할 수 있으며, 규칙은 리전별입니다. 각 규칙은 상태별(관찰됨, 허용됨, 거부됨) 제한된 수의 도메인을 유지합니다. 상태가 가득 차면 DNS Firewall은 도메인 추가를 중단하므로, 관찰 목록과 분석 보기에서 워크로드가 여전히 쿼리하는 도메인이 누락될 수 있으며, 불완전한 목록으로 구성된 전체 차단 규칙이 이를 차단합니다. 전체 차단 규칙을 추가하기 전에 Resolver 쿼리 로그와 목록을 비교하세요. 규칙의 도메인 목록도 계정의 도메인 목록 및 도메인 할당량에 포함됩니다. 현재 [DNS Firewall 할당량](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/DNSLimitations.html#limits-api-entities-resolver-dns-firewall)을 참조하세요.

#### 위협 인텔리전스를 위한 관리형 도메인 목록 배포 {#deploy-managed-domain-lists-for-threat-intelligence}

AWS는 알려진 맬웨어 도메인, 봇넷 C2 인프라, 새로 관찰된 도메인을 커버하는 DNS Firewall용 [관리형 도메인 목록](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-dns-firewall-managed-domain-lists.html)을 제공합니다. 특정 워크로드에 허용 목록 모드를 실행하는 경우에도 모든 VPC에서 이를 기본 차단 목록으로 활성화하세요. 관리형 목록은 AWS 위협 인텔리전스에 의해 업데이트되며 팀의 유지 관리가 필요하지 않습니다.

### 이그레스를 위한 TLS 검사 {#tls-inspection-for-egress}

Network Firewall은 복호화 없이 TLS SNI에서 이그레스를 필터링하므로, 목적지 허용 목록은 암호화된 트래픽에서 그대로 작동합니다. TLS 검사는 검사가 필요한 흐름에 대해 HTTP 헤더, 전체 URL, 페이로드 콘텐츠에 대한 가시성을 추가합니다. 허용 목록의 전제 조건이 아닌 추가 사항이며, 모든 아웃바운드 트래픽에 적용하면 클라이언트 신뢰 저장소 롤아웃과 도메인 필터링만 필요한 워크로드의 연결 중단이 발생합니다.

#### 복호화 없이 도메인 허용 목록을 기본으로 사용 {#default-to-domain-allow-listing-without-decryption}

Network Firewall은 연결을 복호화하지 않고 TLS SNI에서 필터링하므로, 명명된 도메인을 허용하는 기본 차단 정책은 암호화된 트래픽에서 그대로 작동합니다. 기본 차단을 사용한 목적지 허용 목록이 기본 이그레스 제어이며, 대부분의 이그레스 요구 사항을 커버합니다. [DNS Firewall](#use-dns-firewall-in-allow-list-mode-for-sensitive-workloads)과 [resolved IP validation](#roll-out-resolved-ip-validation-in-alert-mode)과 함께 사용하여 클라이언트가 허용된 SNI를 승인되지 않은 IP 주소로 전송할 수 없도록 하세요.

콘텐츠 검사를 주요 이그레스 제어로 취급하지 마세요. Network Firewall에는 분류기 기반 데이터 손실 방지 기능이 없습니다. Suricata 콘텐츠 규칙은 데이터 유형이 아닌 패턴을 매칭합니다. 사용 가능한 계층화된 제어는 기본 차단 허용 목록, resolved IP validation, 선택적 TLS 검사와 Suricata 콘텐츠 규칙, DNS Firewall, AWS 서비스 트래픽을 위한 [데이터 경계](https://docs.aws.amazon.com/whitepapers/latest/building-a-data-perimeter-on-aws/building-a-data-perimeter-on-aws.html)입니다. 페이로드 매칭에 의존하거나 resolved IP validation 없이 SNI 허용 목록만 사용하는 설계는 이 계층화의 일부가 누락된 것입니다.

#### 콘텐츠 검사가 필요한 흐름만 복호화 {#decrypt-only-the-flows-that-need-content-inspection}

규제 또는 보안 요구 사항으로 인해 방화벽이 암호화된 트래픽 내부를 확인해야 할 때만 이그레스 TLS 검사를 활성화하세요. [TLS 검사 구성](https://docs.aws.amazon.com/network-firewall/latest/developerguide/creating-tls-configuration.html)의 범위를 해당 흐름을 전달하는 워크로드의 소스 주소 범위와 사용 중인 목적지 포트(일반적으로 TCP 443)로 제한하세요. 범위 항목은 주소 범위이므로, IPv4 접두사뿐만 아니라 해당 워크로드의 IPv6 접두사도 나열하세요. IPv4 전용 범위는 듀얼 스택 워크로드의 IPv6 이그레스를 복호화 범위 밖에 조용히 남겨 둡니다. 범위는 TCP만 커버하며 UDP의 QUIC는 검사되지 않으므로, 범위 내 소스에 대해 UDP 443을 차단하여 클라이언트가 TCP로 폴백하도록 하세요. 범위 내 워크로드가 QUIC를 사용하면 복호화를 완전히 우회합니다.

가장 좁은 범위는 도메인별이며, 명시적 프록시 모드의 NAT/Proxy 방화벽에서 사용 가능합니다. [범위는 도메인을 매칭](https://docs.aws.amazon.com/network-firewall/latest/APIReference/API_ServerCertificateScope.html)할 수 있습니다. 클라이언트의 HTTP CONNECT 요청의 호스트 이름으로 매칭하고 복호화 작업을 decrypt 또는 bypass로 설정하여, 콘텐츠 검사가 필요한 도메인만 복호화합니다. 도메인 매칭은 프록시 모드 방화벽에만 적용되며, 다른 경로로 방화벽에 도달하는 트래픽은 위와 같이 소스, 목적지, 포트로 범위가 지정됩니다.

모든 소스와 모든 목적지의 포괄적 범위를 사용하지 마세요. 포괄적 범위는 도메인 필터링만 필요한 워크로드를 포함하여 모든 워크로드로 신뢰 저장소 배포와 중단 위험을 확장합니다. 방화벽은 범위와 일치하는 비 TLS 트래픽도 차단하므로, 일반 HTTP 포트를 포함하는 범위는 해당 트래픽을 중단시킵니다.

#### TLS 검사를 활성화하기 전에 신뢰, 규칙, 중단 영향을 계획 {#plan-the-trust-rule-and-breakage-impact-before-you-enable-tls-inspection}

이 항목들의 대부분은 검사가 켜진 후에만 나타나는 장애 모드이며, 하나는 요금입니다:

* **인증서와 신뢰.** 아웃바운드 검사에는 AWS Certificate Manager로 가져온 CA 인증서와 개인 키가 필요하며, 범위 내 모든 클라이언트가 해당 CA를 신뢰해야 합니다. CA를 발급하는 주체, 모든 클라이언트 클래스가 CA를 수신하는 방법, 교체 방법을 결정하세요. 롤아웃 후에는 변경하기 어렵습니다. [인증서 요구 사항](https://docs.aws.amazon.com/network-firewall/latest/developerguide/tls-inspection-certificate-requirements.html)을 참조하세요.
* **규칙 작성.** 복호화 후 `tls.sni` 키워드는 여전히 매칭되지만, 다른 TLS 키워드는 범위 내 트래픽에서 더 이상 매칭되지 않습니다. HTTP 헤더 등 내부 프로토콜에 대한 콘텐츠 규칙을 작성하세요. [TLS 검사 고려 사항](https://docs.aws.amazon.com/network-firewall/latest/developerguide/tls-inspection-considerations.html)을 참조하세요.
* **지원되지 않는 트래픽.** Encrypted Client Hello를 사용하는 트래픽은 지원되지 않으며, 방화벽은 ClientHello에 서버 이름이 없는 연결을 재설정합니다. 이를 사용하는 워크로드는 범위 밖에 두세요. 방화벽이 차단하거나 복호화하지 않는 전체 트래픽 집합은 [TLS 검사 고려 사항](https://docs.aws.amazon.com/network-firewall/latest/developerguide/tls-inspection-considerations.html)을 참조하세요.
* **변경 창.** 방화벽에 TLS 검사 구성을 추가하면 매칭되는 진행 중인 연결이 끊어지므로 변경을 예약하세요.
* **지연 시간과 요금.** 복호화는 각 새 연결에 지연 시간을 추가합니다. TLS 검사는 표준 엔드포인트 시간과 데이터 처리 외에 이를 사용하는 방화벽의 가용 영역당 시간별 Advanced Inspection 요금을 추가합니다([Network Firewall 요금](https://aws.amazon.com/network-firewall/pricing/) 참조). 요금은 범위 내 트래픽 양이 아닌 검사가 활성화된 방화벽을 기준으로 하므로, 트래픽 검사가 필요한 방화벽에만 활성화하세요. 활성화하기 전에 워크로드에 대한 지연 시간을 테스트하세요.

단계별 안내는 [TLS inspection configuration for encrypted egress traffic and AWS Network Firewall](https://aws.amazon.com/blogs/security/tls-inspection-configuration-for-encrypted-egress-traffic-and-aws-network-firewall)을 참조하세요.

***핵심 인사이트:*** *목적지를 먼저 허용 목록에 추가하고 복호화는 나중에 하세요. 검사할 명시적인 이유가 있는 흐름만 복호화하고, 정확히 해당 흐름으로 구성 범위를 제한하세요.*

### TLS 검사 인증서 {#tls-inspection-certificates}

이그레스 TLS 검사는 롤아웃 후 변경하기 어려운 인증서 설계에 의존합니다. Network Firewall은 클라이언트의 TLS 연결을 종료하고, 복호화된 트래픽을 검사하며, CA 인증서에서 생성한 인증서로 다시 암호화합니다. 따라서 범위 내 모든 클라이언트가 해당 CA를 신뢰해야 합니다. 먼저 복호화가 필요한지 여부를 결정하세요([복호화 없이 도메인 허용 목록을 기본으로 사용](#default-to-domain-allow-listing-without-decryption) 참조).

#### TLS 검사 인증서 설계 {#design-the-tls-inspection-certificates}

아웃바운드 검사의 경우, CA 인증서와 개인 키 및 체인을 AWS Certificate Manager(ACM)로 가져오고, TLS 검사 구성에서 ACM 인증서를 참조하세요. ACM은 중간 CA를 생성할 수 없으며, 구성은 ACM 인증서 ARN만 허용하므로, AWS Private Certificate Authority의 하위 CA는 ACM 외부에서 서명한 후 가져와야 합니다. 네 가지 결정이 따르며, 각각 되돌리기 어렵습니다:

| 결정 | 권장 기본값 | 그렇지 않을 경우 중단되는 것 |
| --- | --- | --- |
| **서명 인증서 발급 주체** | 방화벽 전용으로 조직의 기존 프라이빗 CA의 하위 CA, 추가 CA 발급을 막는 경로 길이 포함 | 별도의 루트는 모든 클라이언트에 새 루트를 배포해야 함. 다른 용도와 공유된 CA는 방화벽을 위해 취소하면 해당 용도도 취소됨 |
| **CA 위치** | 방화벽을 실행하는 리전당 하나의 가져온 인증서, 방화벽을 소유하는 보안 또는 네트워킹 계정 소유 | ACM 인증서는 리전별이므로, 자체 가져온 인증서가 없는 리전은 검사 불가 |
| **가져오기 및 연결 권한** | 해당 계정의 소수 역할, 방화벽 정책과 동일한 파이프라인을 통한 변경 | 서명 키는 클라이언트가 신뢰하는 모든 사이트의 인증서를 발급할 수 있으므로, 유출된 키는 공격자가 해당 클라이언트에게 모든 목적지를 사칭할 수 있게 함 |
| **클라이언트 신뢰 방법** | 검사를 활성화하기 전에 모든 클라이언트 클래스에 CA 배포 ([검사를 활성화하기 전에 모든 워크로드 클래스에 신뢰 배포](#distribute-trust-to-every-workload-class-before-you-enable-inspection) 참조) | CA를 신뢰하지 않는 클라이언트는 방화벽의 인증서를 거부함 |

Network Firewall은 공개적으로 알려진 루트에 대해 목적지 서버의 인증서를 확인합니다. 프라이빗 CA로 서명된 인증서를 사용하는 목적지는 지원하지 않으므로, 프라이빗 CA를 사용하는 내부 TLS 서비스로의 트래픽은 검사 범위 밖에 두세요. 선택적으로 아웃바운드 검사에 대한 해지 확인을 켜서 방화벽이 클라이언트를 대신하여 서버 인증서의 해지 상태를 확인하도록 하세요. 클라이언트가 새 도메인에 처음 연결할 때 지연 시간이 추가됩니다. Next Generation 정책에서 해지되거나 알 수 없는 인증서에 대한 Drop 또는 Reject 작업은 모니터 모드에서도 적용되므로, 모니터 모드가 아무것도 차단하지 않아야 하는 경우 작업을 Pass로 설정하세요.

인증서 요구 사항도 CA 선택에 영향을 미칩니다:

* **ACM은 가져온 인증서를 갱신하지 않습니다.** 교체는 전적으로 사용자의 책임입니다([CA 인증서 교체 및 모니터링](#rotate-and-monitor-the-ca-certificate) 참조).
* **ECC 기반 CA 인증서**는 키 사용 확장에 `digitalSignature`가 필요합니다.
* **교차 서명된 루트 인증서는 지원되지 않습니다.**
* **가져온 체인에는 모든 중간 인증서가 순서대로 포함되어야 합니다.**

[인증서 요구 사항](https://docs.aws.amazon.com/network-firewall/latest/developerguide/tls-inspection-certificate-requirements.html)과 [고려 사항](https://docs.aws.amazon.com/network-firewall/latest/developerguide/tls-inspection-considerations.html)을 참조하세요.

#### 검사를 활성화하기 전에 모든 워크로드 클래스에 신뢰 배포 {#distribute-trust-to-every-workload-class-before-you-enable-inspection}

방화벽에 TLS 검사 구성을 추가하기 전에 범위 내 트래픽을 전송하는 각 워크로드 클래스를 나열하고 CA를 수신하는 방법을 결정하세요. CA가 없는 클래스는 모든 범위 내 연결에 실패하며, 구성을 추가하면 이미 열려 있는 매칭 연결이 끊어집니다.

* **인스턴스**는 운영 체제 신뢰 저장소를 사용하며, 이미지 파이프라인이나 구성 관리 도구로 업데이트할 수 있습니다.
* **컨테이너**는 이미지 또는 마운트된 번들의 신뢰 저장소를 사용합니다. 기본 이미지에 CA를 포함하여 새 태스크와 파드가 첫 번째 연결부터 신뢰하도록 하세요.
* **VPC의 서버리스 함수**는 런타임 번들을 사용하므로, 함수 패키지, 레이어, 또는 번들을 가리키는 환경 변수를 통해 CA를 추가해야 합니다.
* **서드파티 에이전트와 언어 런타임**은 Java 키스토어, Python 또는 Node 번들, 에이전트별 파일 등 자체 신뢰 저장소를 가지는 경우가 많으므로, 운영 체제를 업데이트해도 적용되지 않습니다. 일반적으로 CA 이름을 명시하지 않는 일반적인 핸드셰이크 오류로 실패하므로 먼저 인벤토리를 작성하세요.

해당 클래스에만 검사 범위를 적용하여 클래스별 카나리 워크로드에서 신뢰를 확인한 후 범위를 넓히세요. 방화벽이 클라이언트에게 자체 인증서를 제시하고 목적지에 클라이언트 인증서를 전달하지 않으므로, 테스트에서 작동하는 것이 확인되지 않는 한 인증서를 고정하거나 상호 TLS를 사용하는 클라이언트는 범위 밖에 두세요.

#### 검사할 수 없는 워크로드를 자체 서브넷에 배치 {#put-workloads-that-cant-be-inspected-in-their-own-subnets}

요구 사항이 허용하는 한 범위를 좁게 유지하고([콘텐츠 검사가 필요한 흐름만 복호화](#decrypt-only-the-flows-that-need-content-inspection) 참조), 검사할 수 없는 워크로드를 범위에 포함되지 않는 주소 범위에 배치하세요. 명시적 프록시 모드의 NAT/Proxy 방화벽에서는 복호화 작업이 bypass인 도메인 매칭 범위로 목적지를 제외할 수도 있습니다. 인증서를 고정하는 클라이언트, 테스트에 실패한 상호 TLS 클라이언트, Encrypted Client Hello를 사용하는 워크로드는 자체 서브넷에 배치하여, 이를 제외하는 것이 워크로드별 예외가 아닌 라우팅 및 주소 지정 결정이 되도록 하세요.

#### CA 인증서 교체 및 모니터링 {#rotate-and-monitor-the-ca-certificate}

구성과 연결된 만료되거나 삭제된 인증서는 모든 범위 내 트래픽에 클라이언트 측 오류를 발생시키며, ACM은 가져온 인증서를 갱신하지 않으므로 CA 인증서의 만료를 직접 모니터링하세요. 가져온 인증서에 대한 ACM의 만료 이벤트를 방화벽을 소유하는 팀으로 라우팅하고, CA를 다른 프로덕션 PKI 의존성처럼 취급하세요. 교체를 두 단계 변경으로 계획하세요. 먼저 모든 신뢰 저장소에 새 CA를 배포하고, 클라이언트가 두 CA를 모두 신뢰한 후에만 방화벽에 새 인증서를 연결하세요. 해당 클래스가 안전한 교체 창을 설정하므로, 가장 느린 클라이언트 클래스에 도달하는 데 걸리는 시간보다 긴 유효 기간을 선택하세요.

#### 보안 팀과 함께 로깅, 보존, 비용 결정 {#decide-logging-retention-and-cost-with-the-security-team}

복호화된 트래픽은 방화벽 로그에서 URL, 헤더, 기타 요청 세부 정보를 볼 수 있게 합니다. 쿼리 문자열과 헤더에 토큰과 개인 데이터가 포함될 수 있으므로, 보안 팀과 함께 활성화할 로그 유형과 알림 규칙, 로그 보존 기간, 읽기 권한을 결정하세요. 로그 목적지를 암호화하고 액세스를 제한하세요. 방화벽이 연결을 재설정한 이유와 해지 확인에 실패한 서버를 기록하므로 [TLS 로깅](https://docs.aws.amazon.com/network-firewall/latest/developerguide/tls-inspection-logging.html)도 활성화하세요. CA를 신뢰하지 않는 클라이언트는 자체 측에서 핸드셰이크를 거부하므로, 카나리 워크로드와 클라이언트 측 오류를 사용하여 해당 클라이언트를 찾으세요. TLS 검사는 별도의 CloudWatch 지표도 게시하며, 표준 스테이트풀 트래픽 지표는 복호화된 트래픽을 반영하지 않으므로 TLS 지표에 대한 알람을 구성하세요.

Advanced Inspection 요금은 [TLS 검사를 활성화하기 전에 신뢰, 규칙, 중단 영향을 계획](#plan-the-trust-rule-and-breakage-impact-before-you-enable-tls-inspection)에서 설명한 대로 검사가 활성화된 방화벽을 기준으로 합니다. 검사 방화벽을 실행하는 가용 영역 수를 기준으로 계산하세요.

TLS 검사는 [Next Generation 정책](https://docs.aws.amazon.com/network-firewall/latest/developerguide/tls-inspection-policy-v2.html)에서도 작동하며, 세션 보류만 지원합니다. Classic 정책에서는 세션 보류가 선택 사항이며 기본적으로 꺼져 있습니다. 방화벽을 정책 유형 간에 마이그레이션하는 경우 해당 차이를 고려하세요.

***핵심 인사이트:*** *CA, 신뢰 배포, 교체는 롤아웃 후 되돌릴 수 없는 TLS 검사의 부분입니다. 첫 번째 워크로드가 범위에 들어가기 전에 결정하세요.*

### 워크로드 인식 이그레스 {#workload-aware-egress}

CIDR은 트래픽이 어디서 왔는지를 나타내며, 어떤 워크로드가 전송했는지는 나타내지 않습니다. VPC CIDR에 대해 `api.payments.example.com`을 허용하는 규칙은 해당 VPC의 모든 워크로드에 허용합니다. Network Firewall은 전송 워크로드를 기준으로 매칭할 수 있습니다. 사용할 소스는 워크로드를 이웃과 분리하는 것과 이그레스가 방화벽에 도달하는 방법에 따라 다릅니다.

#### Transit Gateway 뒤의 리소스 컨텍스트에서 이그레스 매칭 {#match-egress-on-resource-context-behind-a-transit-gateway}

워크로드에 자체 VPC, 서브넷, 또는 보안 그룹이 있고 Transit Gateway 연결 방화벽이 이그레스를 검사하는 경우, 리소스 컨텍스트에서 매칭하세요. [컨텍스트 인식 규칙](https://docs.aws.amazon.com/network-firewall/latest/developerguide/context-aware-rules.html)은 전송 VPC, 서브넷, 보안 그룹, 또는 Transit Gateway 어태치먼트를 명시하므로, 허용 목록이 CIDR 대신 워크로드를 따릅니다. 소스 컨텍스트에서만 매칭하세요. 방화벽은 반환 패킷에서 목적지 컨텍스트를 학습하며, 이그레스에서 해당 패킷은 NAT 게이트웨이를 통해 돌아오므로 목적지 컨텍스트는 인터넷 호스트가 아닌 이그레스 VPC입니다([Network Firewall 컨텍스트 인식 규칙 블로그 포스트](https://aws.amazon.com/blogs/security/introducing-context-aware-rules-for-aws-network-firewall/)).

목적지에 대한 [도메인 기반 규칙](#prefer-domain-based-filtering-over-ip-based-filtering-for-outbound-controls)과 소스 컨텍스트를 함께 사용하세요. VPC별 방화벽과 Cloud WAN 서비스 삽입은 리소스 컨텍스트를 수신하지 않습니다. 장애 모드는 [Transit Gateway 네트워크 함수 어태치먼트의 리소스 컨텍스트에 대한 방화벽 규칙 작성](perimeter-inbound.md#write-firewall-rules-against-resource-context-on-transit-gateway-network-function-attachments)을 참조하세요.

#### 컨테이너 워크로드에 이그레스 규칙 범위 지정 {#scope-egress-rules-to-container-workloads}

Amazon ECS 태스크와 Amazon EKS 파드처럼 워크로드가 VPC, 서브넷, 보안 그룹을 공유하는 경우, 컨테이너 연결을 사용하세요. 태스크와 파드 IP 주소는 정적 IP 집합에 사용하기에 너무 빠르게 변경됩니다. 컨테이너 연결은 실행 중인 태스크와 파드를 스테이트풀 규칙이 매칭하는 동적 소스 IP 집합으로 추적하므로, VPC와 이그레스 경로를 다른 모든 것과 공유하더라도 결제 워크로드만 결제 공급자의 도메인에 도달합니다. 속성 필터로 워크로드를 선택하세요. Amazon EKS는 Kubernetes 네임스페이스와 레이블, Amazon ECS는 컨테이너 인스턴스 속성을 사용합니다. 와일드카드는 관련 변형을 그룹화합니다(`app=payments-*`는 `payments-api`와 `payments-worker`를 커버합니다). 광범위한 와일드카드는 이름이 일치하는 미래 워크로드도 포함하므로 패턴을 좁게 유지하세요. 다음 제약 조건 중 하나라도 충족되지 않으면 규칙이 절대 매칭되지 않고 오류도 보고되지 않습니다:

* **Amazon EKS:** VPC CNI에서 소스 NAT를 비활성화하세요. 그렇지 않으면 방화벽이 파드 IP 대신 노드 IP를 봅니다. IPv4 클러스터에서 비활성화 여부를 확인하려면 [Amazon EKS 필드](../observability/internal-traffic.md#add-amazon-ecs-and-amazon-eks-fields-in-vpcs-that-run-containers)가 있는 플로우 로그에서 노드 네트워크 인터페이스의 이그레스 레코드를 읽으세요. VPC를 떠나는 트래픽은 노드 주소와 `-`가 아닌 파드를 명시해야 합니다. NAT 게이트웨이 레코드는 어느 쪽이든 `-`로 읽힙니다. IPv6 클러스터에서 IPv6 목적지로의 파드 트래픽은 파드의 IPv6 주소를 유지하지만, IPv4 목적지로의 파드 트래픽은 항상 노드의 IPv4 주소를 통해 나가고 플로우 로그에서 `-`로 읽히므로, 해당 트래픽은 노드 또는 서브넷 수준에서 범위를 지정하세요.
* **Amazon ECS:** 태스크는 `awsvpc` 네트워크 모드를 사용해야 합니다. 속성 필터는 Amazon EC2 컨테이너 인스턴스에서만 작동합니다. Fargate 태스크에는 속성이 없으므로 필터 없는 연결로 추적하세요.
* **규칙 그룹:** 규칙 그룹은 컨테이너 연결 또는 일반 IP 집합과 접두사 목록 중 하나만 참조하며, 둘 다는 불가능합니다.
* **멀티 계정 및 멀티 리전:** 연결은 자체 계정과 리전의 클러스터만 추적합니다. 중앙 집중식 이그레스의 경우, 각 워크로드 계정과 리전에 하나씩 생성하고 AWS RAM을 통해 네트워킹 계정에 공유하세요.

#### 공유 방화벽에서 리소스 컨텍스트와 컨테이너 연결 결합 {#combine-resource-context-and-container-associations-on-a-shared-firewall}

클러스터와 다른 워크로드 모두의 이그레스를 검사하는 Transit Gateway 연결 방화벽에서, 인스턴스와 전체 VPC는 리소스 컨텍스트로, 공유 클러스터 VPC 내의 파드와 태스크는 컨테이너 연결로 범위를 지정하세요. 각각 동일한 정책의 자체 규칙 그룹에 배치합니다. 리소스 컨텍스트는 컨테이너 연결이 볼 수 없는 트래픽도 커버합니다. IPv4 목적지에 도달하는 IPv6 파드처럼 노드 주소를 통해 나가는 파드 트래픽은 여전히 노드의 서브넷이나 보안 그룹으로 범위를 지정할 수 있습니다.

### 데이터 유출 방지 {#data-exfiltration-prevention}

#### DNS Firewall로 DNS 터널링 차단 {#block-dns-tunneling-with-dns-firewall}

DNS 터널링은 정상적인 DNS 트래픽처럼 보이는 DNS 쿼리에 데이터를 인코딩하여 정보를 유출합니다. DNS Firewall의 관리형 위협 목록에는 알려진 터널링 도메인이 포함되어 있으며, 서비스는 비정상적인 쿼리 패턴을 감지할 수 있습니다. 기본값으로 모든 VPC에서 `AWSManagedDomainsMalwareDomainList`와 `AWSManagedDomainsAggregateThreatList`를 활성화하세요.

#### 승인된 버킷으로만 S3 액세스 제한 {#restrict-s3-access-to-authorized-buckets-only}

일반적인 데이터 유출 벡터는 합법적인 AWS 자격 증명을 사용하여 공격자가 제어하는 S3 버킷에 데이터를 업로드하는 것입니다. S3 게이트웨이 엔드포인트의 [VPC 엔드포인트 정책](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-access.html)은 VPC에서 도달할 수 있는 버킷과 엔드포인트를 사용할 수 있는 주체를 제한합니다. 트래픽이 합법적인 AWS 엔드포인트를 사용하기 때문에 DNS Firewall과 Network Firewall이 제공할 수 없는 제어입니다.

```json
{
  "Statement": [
    {
      "Sid": "AllowOrgIdentitiesToOrgBuckets",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "*",
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:PrincipalOrgID": "o-your-org-id",
          "aws:ResourceOrgID": "o-your-org-id"
        }
      }
    },
    {
      "Sid": "AllowReadOfRequiredAwsOwnedBuckets",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::example-aws-owned-bucket/*"
    }
  ]
}
```

첫 번째 문은 호출 주체와 버킷이 모두 조직에 속할 때만 요청을 허용하며, 어떤 문도 허용하지 않는 모든 것은 거부됩니다. 두 번째 문은 패키지 저장소 및 에이전트 다운로드 등 워크로드가 읽는 AWS 소유 버킷에 대한 명시적 허용입니다. 첫 번째 문을 넓히는 대신 각 버킷을 명시하세요.

예시는 최소한입니다. 참조 [S3 엔드포인트 정책](https://github.com/aws-samples/data-perimeter-policy-examples/tree/main/vpc_endpoint_policies)은 네트워크에서 운영되는 일부 서비스에 필요한 AWS 서비스 주체(`aws:PrincipalIsAWSService`)도 허용하고 더 많은 AWS 소유 버킷을 명시하므로, 전체 버전은 해당 정책에서 시작하세요.

두 가지 잘못된 설계가 일반적입니다. `aws:ResourceOrgID`만 제한하는 정책은 모든 계정의 자격 증명이 엔드포인트를 사용할 수 있게 하므로, 조직 외부에서 도용된 자격 증명을 가진 공격자가 네트워크를 통해 데이터를 유출할 수 있습니다. 조직 외부의 모든 리소스를 거부하는 정책은 AWS 소유 버킷에 의존하는 워크로드를 중단시키며, 패키지 관리자와 에이전트의 액세스 거부 오류로 프로덕션에서 나타납니다. 공개 데이터의 익명 읽기 등 자격 증명 없는 요청은 주체 조직이 없어 첫 번째 문에 실패하므로, 두 번째 문처럼 버킷별로 허용하세요.

#### 하나의 정책이 아닌 세 가지 목표로 데이터 경계 구성 {#build-a-data-perimeter-from-three-objectives-not-one-policy}

데이터 경계는 ID가 신뢰할 수 있고, 리소스가 신뢰할 수 있으며, 네트워크가 예상된 경우에만 액세스를 허용하는 예방적 가드레일 집합입니다. 엔드포인트 정책은 네트워크 엣지에서 세 가지 중 두 가지를 적용합니다. 표는 각 정책 유형이 적용하는 것을 보여줍니다. 세 번째 목표는 리소스에서 적용해야 하므로, 엔드포인트 정책만 사용하거나 버킷 정책만 사용하는 설계는 한쪽이 열려 있습니다.

| 경계 | 조건 키 | 네트워크에서 (VPC 엔드포인트 정책) | 리소스에서 (RCP 및 리소스 정책) | ID에서 (SCP) |
| --- | --- | --- | --- | --- |
| **신뢰할 수 있는 ID** | `aws:PrincipalOrgID` | 사용자의 ID만 엔드포인트 사용 | 사용자의 ID만 리소스 액세스 | 해당 없음 |
| **신뢰할 수 있는 리소스** | `aws:ResourceOrgID` | 사용자의 리소스만 엔드포인트를 통해 도달 가능 | 해당 없음 | 사용자의 ID가 사용자의 리소스에만 액세스 |
| **예상된 네트워크** | `aws:SourceVpce`, `aws:SourceVpc`, `aws:SourceIp` | 해당 없음 | 사용자의 리소스는 사용자의 네트워크에서만 도달 가능 | 사용자의 ID가 사용자의 네트워크에서만 AWS 호출 |

네트워크를 사용하지 않는 요청을 네트워크의 어떤 정책도 막을 수 없으므로, 세 번째 목표는 리소스에서 적용하세요. 버킷 정책은 VPC 엔드포인트를 통해 도착하지 않는 요청을 거부하여 하나의 버킷을 보호합니다. RCP는 조직의 모든 지원 리소스에 동일한 조건을 적용하고, SCP는 자체 주체에 네트워크 조건을 적용합니다. 사용 가능한 경우 조직 전체 정책 유형을 선호하고, 자체 규칙이 필요한 예외에는 버킷 정책을 사용하세요.

각각이 장애 모드이므로 적용 전에 예외를 계획하세요:

* **AWS 서비스 주체와 전달 액세스 세션.** AWS CloudTrail 등의 서비스는 AWS 소유 네트워크에서 서비스 주체로 버킷에 전달하고, AWS CloudFormation 등의 서비스는 AWS 네트워크에서 자격 증명으로 다른 서비스를 호출합니다. 네트워크 거부는 면제하지 않으면 둘 다 차단합니다. RCP와 엔드포인트 정책에서 `aws:PrincipalIsAWSService`를, RCP와 SCP에서 `aws:ViaAWSService`를 면제하세요. SCP는 서비스 주체에 적용되지 않지만, 전달 액세스 세션은 주체의 자격 증명을 사용하므로 적용됩니다.
* **온프레미스 및 인터넷 기반 사용자.** 공개 엔드포인트를 통해 AWS에 도달하는 온프레미스 요청은 VPC가 아닌 NAT 또는 프록시 주소에서 도착합니다. `aws:SourceIp`로 해당 범위를 허용하고, IPv4 접두사뿐만 아니라 IPv6 접두사도 나열하세요. VPC 기반 키는 주소 패밀리와 독립적입니다.
* **VPC 외부의 컴퓨팅.** AWS 소유 네트워크에서 실행되는 AWS Lambda 함수 및 유사 서비스는 VPC 기반 네트워크 조건에 실패합니다. 서비스가 허용하는 경우 VPC에서 실행하세요. 나머지의 경우, [정책 예시](https://github.com/aws-samples/data-perimeter-policy-examples)는 거부가 확인하는 주체 태그(`dp:exclude:network`)로 역할을 네트워크 거부에서 제외하여 해당 워크로드에 예외 경로를 제공합니다.
* **리전 간 요청.** 엔드포인트는 자체 리전으로의 요청만 전달합니다. 다른 리전의 버킷으로의 호출은 NAT 게이트웨이 또는 인터넷 게이트웨이를 통해 나가며 엔드포인트 정책을 만나지 않습니다. SCP의 리전 제한은 자체 주체를 커버합니다. 조직 외부의 자격 증명의 경우, 이그레스 필터링으로 사용하지 않는 리전의 서비스 엔드포인트를 차단하세요. [VPC 엔드포인트 정책과 DNS Firewall을 AWS 서비스 트래픽에 결합](#combine-vpc-endpoint-policies-with-dns-firewall-for-aws-service-traffic)에서 설명한 대로입니다.

AWS Key Management Service(AWS KMS), AWS Secrets Manager, AWS Security Token Service(AWS STS) 등 AWS API의 인터페이스 엔드포인트로 패턴을 확장하세요. 조직을 유일한 주체 소스로 명시하고, 서비스가 `aws:ResourceOrgID`를 지원하는 경우 유일한 리소스 소유자로도 명시하는 엔드포인트 정책을 연결하여, 엔드포인트가 사용자의 키와 시크릿만 제공하도록 하세요. 엔드포인트 정책 지원이 없는 서비스는 엔드포인트를 통해 전체 액세스를 허용하므로, [엔드포인트 정책 문서](https://docs.aws.amazon.com/vpc/latest/privatelink/aws-services-privatelink-support.html)에서 각 서비스의 지원을 확인하세요. 사용자 또는 서드파티가 게시하는 서비스의 엔드포인트도 전체 액세스를 허용합니다. [심층 방어를 위한 엔드포인트 정책 사용](../connectivity/within-aws.md#use-endpoint-policies-for-defense-in-depth)에서 설명한 대로입니다.

거부 정책을 단계적으로 롤아웃하세요. 먼저 각 API 호출이 사용한 엔드포인트를 기록하는 AWS CloudTrail과, NAT 게이트웨이를 통해 엔드포인트를 우회하는 API 트래픽을 보여주는 VPC Flow Logs로 감사하세요. 그런 다음 실제 워크로드를 실행하는 테스트 계정에서 적용하고, 그 후에만 정책을 프로덕션 조직 단위로 이동하세요. 연결하기 전에 IAM Access Analyzer로 정책을 검증하세요. 조직 루트에서 테스트되지 않은 거부는 모든 계정의 중단입니다.

경계는 DNS Firewall과 Network Firewall을 보완하며 대체하지 않습니다. 어떤 네트워크에서 어떤 AWS 리소스를 호출할 수 있는지 결정하지만, 비 AWS 목적지로의 트래픽이나 엔드포인트를 건너뛰는 API 호출은 볼 수 없습니다. DNS Firewall과 Network Firewall은 트래픽이 갈 수 있는 곳을 제어합니다. AWS 서비스 트래픽의 경우, 정책 기반 제어가 콘텐츠 검사보다 비용이 적습니다. 게이트웨이 엔드포인트는 요금이 없고, 인터페이스 엔드포인트는 Network Firewall보다 낮은 GB당 요율로 데이터를 처리하며([PrivateLink 요금](https://aws.amazon.com/privatelink/pricing/) 참조), SCP와 RCP는 추가 요금이 없습니다.

***핵심 인사이트:*** *데이터 경계에는 세 가지 측면이 있습니다: 신뢰할 수 있는 ID, 신뢰할 수 있는 리소스, 예상된 네트워크. 엔드포인트 정책은 네트워크 엣지에서 두 가지를 커버하며, 리소스 측 정책이 세 번째를 커버하는 유일한 방법입니다.*

#### VPC 엔드포인트 정책과 DNS Firewall을 AWS 서비스 트래픽에 결합 {#combine-vpc-endpoint-policies-with-dns-firewall-for-aws-service-traffic}

VPC 엔드포인트 정책은 엔드포인트를 통해 *무엇을* 할 수 있는지(어떤 버킷, 어떤 KMS 키)를 제어합니다. DNS Firewall은 워크로드가 AWS 서비스의 비 엔드포인트 경로를 조회할 수 있는지 *여부*를 제어합니다. 함께 사용하면 AWS 서비스 트래픽이 프라이빗 경로에 유지되고 승인된 리소스로만 범위가 지정됩니다.

***핵심 인사이트:*** *데이터 유출 방지에는 DNS 조회, 네트워크 경로, API 권한 부여 등 여러 계층의 제어가 필요합니다. 단일 서비스로 모든 벡터를 커버할 수 없습니다.*

### 멀티 계정 거버넌스 {#multi-account-governance}

#### 계정 간 DNS Firewall 규칙에 AWS Firewall Manager 사용 {#use-aws-firewall-manager-for-cross-account-dns-firewall-rules}

멀티 계정 환경에서 DNS Firewall 규칙은 모든 계정의 모든 VPC에서 일관되어야 합니다. 계정별로 수동으로 규칙을 배포하는 것은 확장되지 않으며 드리프트를 발생시킵니다. [AWS Firewall Manager](https://docs.aws.amazon.com/waf/latest/developerguide/fms-chapter.html)는 정책이 정의된 후 생성된 계정의 VPC를 포함하여 범위 내 모든 VPC에 DNS Firewall 규칙 그룹 연결을 자동으로 적용합니다.

Firewall Manager DNS Firewall 정책은 우선순위 순서를 지원하므로, 충돌 없이 중앙 기본값(관리형 위협 목록, 조직 전체 차단)과 계정 수준 또는 VPC 수준 추가를 계층화할 수 있습니다.

#### Firewall Manager를 통해 Network Firewall 정책 중앙화 {#centralize-network-firewall-policy-through-firewall-manager}

AWS Network Firewall을 사용하는 환경(중앙 집중식 이그레스 VPC 또는 VPC별 분산형)에서 Firewall Manager는 방화벽 정책을 중앙에서 관리합니다. 규칙 그룹은 한 번 정의되고 범위 내 모든 방화벽 엔드포인트에 적용됩니다. 이를 통해 새 VPC 또는 계정이 자동으로 조직의 이그레스 검사 기본값을 상속합니다.

#### 중앙 팀과 애플리케이션 팀 간 규칙 소유권 분리 {#separate-rule-ownership-between-central-and-application-teams}

멀티 계정 이그레스 거버넌스를 위한 실용적인 모델:

| 규칙 계층 | 소유자 | 범위 | 예시 |
| --- | --- | --- | --- |
| **기본 차단 목록** | 중앙 보안 팀 | 모든 VPC, 모든 계정 | 관리형 위협 도메인 목록, 알려진 악성 CIDR |
| **조직 허용 목록** | 중앙 보안 팀 | 모든 VPC, 모든 계정 | 공유 SaaS 공급업체, OS 업데이트 저장소, 공통 API |
| **워크로드별 규칙** | 애플리케이션 팀 | 단일 VPC 또는 계정 | 애플리케이션별 서드파티 API, 파트너 엔드포인트 |

Firewall Manager의 우선순위 순서가 이 계층화를 가능하게 합니다. 중앙 기본 규칙이 먼저 평가되고, 애플리케이션 팀 규칙이 기본값을 재정의하지 않고 위에 계층화되며, 허용 목록 모드에서 중앙 전체 차단 규칙이 마지막으로 평가됩니다.

허용 목록 모드의 전체 차단 규칙은 애플리케이션 팀이 추가하는 허용 규칙을 포함한 모든 허용 규칙보다 높은 우선순위 번호를 가져야 합니다. 그렇지 않으면 차단됩니다. [Firewall Manager DNS Firewall 정책](https://docs.aws.amazon.com/waf/latest/developerguide/dns-firewall-policies.html)에서 위협 차단을 첫 번째 규칙 그룹에, 전체 차단 규칙을 마지막 규칙 그룹에 배치하세요. 첫 번째 규칙 그룹은 계정 소유자가 연결하는 규칙 그룹보다 먼저 실행되고, 마지막 규칙 그룹은 그 후에 실행되므로, 애플리케이션 팀 허용 규칙은 항상 그 사이에서 실행됩니다. 마지막 규칙 그룹은 다른 그룹보다 앞으로 이동할 수 없으므로, 허용 목록보다 먼저 실행해야 하는 위협 규칙을 보유할 수 없습니다. 규칙 그룹이 다른 Profiles를 통해 도착하는 경우, 하나의 Profile 내 우선순위는 다른 Profile의 그룹에 대해 그룹을 순서 지정하지 않습니다. 순서는 [자동화된 허용 목록 규칙으로 허용 목록 구성](#build-the-allow-list-with-an-automated-allowlist-rule)을 참조하세요.

### 규칙 롤아웃 및 감사 증거 {#rule-rollout-and-audit-evidence}

#### 새 차단 규칙을 비적용 작업으로 먼저 롤아웃 {#roll-out-new-blocking-rules-in-a-non-enforcing-action-first}

모든 새 차단 규칙을 비적용 작업으로 배포하고, 로그에서 안전하다고 표시된 후에만 적용으로 변경하세요. 바로 차단으로 가는 이그레스 거부 규칙은 패키지 저장소, SaaS API, 인증서 해지 엔드포인트 등 아무도 문서화하지 않은 의존성을 중단시키며, 규칙이 작성된 대로 작동했기 때문에 프로덕션에서 중단이 나타납니다. AWS WAF는 이미 [AWS 관리형 규칙 그룹으로 시작한 후 사용자 지정 규칙 계층화](perimeter-inbound.md#start-with-aws-managed-rule-groups-then-layer-custom-rules)에서 이 원칙을 따릅니다. Network Firewall과 DNS Firewall에도 동일하게 적용됩니다.

| 제어 | 비적용 작업 | 창 동안 검토할 내용 | 그 후 적용 방법 |
| --- | --- | --- | --- |
| **AWS WAF** | Count | AWS WAF 로그 | 규칙 작업을 block으로 변경 |
| **직접 작성한 Network Firewall 거부 규칙** | 규칙의 alert 작업 | 알림 로그 및 플로우 로그 | 규칙 작업을 alert에서 drop으로 변경 |
| **Network Firewall 기본 차단 허용 목록** | 스테이트풀 기본 작업의 alert 형식(`aws:alert_established` 또는 `aws:alert_strict`; strict 규칙 순서만), 또는 `ALERTLIST` 도메인 목록 규칙 그룹 | 기본 작업이 차단할 목적지에 대한 알림 로그 및 플로우 로그 | 합법적인 목적지를 허용 목록에 추가한 후 기본 작업을 차단 형식(`aws:drop_established` 또는 `aws:drop_strict`)으로 변경 |
| **Network Firewall 관리형 규칙 그룹** | [drop-to-alert 재정의](https://docs.aws.amazon.com/network-firewall/latest/APIReference/API_StatefulRuleGroupOverride.html) | 알림 로그 | 재정의 제거 |
| **Network Firewall Next Generation 정책** | 전체 정책에 대한 [모니터 모드](https://docs.aws.amazon.com/network-firewall/latest/developerguide/firewall-policy-v2-policy-mode.html) | 알림 로그 및 `FirewallDefaultActionApplied` 지표 | 정책을 적용 모드로 전환 |
| **DNS Firewall** | 쿼리를 허용하고 로깅하는 Alert 작업 | [Resolver 쿼리 로그](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-query-logs.html) | 작업을 Block으로 변경 |

다음 조건이 창에서 사용 가능한 증거를 생성하는지 결정합니다:

* **창이 시작되기 전에 로그를 활성화하세요.** DNS Firewall 알림은 Resolver 쿼리 로그에만 나타나고, Network Firewall 알림은 알림 로깅이 구성된 경우에만 나타납니다. 로그 없는 창은 아무것도 보여주지 않으며, 침묵은 안전으로 읽힙니다.
* **트래픽 주기에 맞게 창 크기를 조정하세요.** 월말 작업, 패치 창, 기타 주기적 의존성을 커버하세요. 1~2주가 합리적인 기본값이며, 주간 또는 월간 작업은 더 길 수 있습니다.
* **스테이징이 아닌 프로덕션 트래픽을 관찰하세요.** 스테이징은 프로덕션 이그레스 패턴을 거의 재현하지 못하므로 실제 목적지를 놓칩니다.
* **모니터 모드가 여전히 적용하는 것을 파악하세요.** Next Generation 정책의 모니터 모드는 규칙에 대한 트래픽을 차단하지 않지만, Drop 또는 Reject 작업을 가진 인증서 해지 확인, 구성된 작업을 가진 resolved IP validation, 서버 이름이 없거나 일치하지 않는 TLS 검사 구성 범위의 TLS 연결, 일부 PostgreSQL 연결은 여전히 차단됩니다. 모니터 모드는 또한 적용 모드를 근사하지만 재현하지는 않습니다. 방화벽 규칙이 차단할 흐름은 이후 규칙과 IPS 엔진을 건너뛰고, IPS 통과 작업은 알림으로 로깅되므로 모니터 로그는 흐름별로 적용 로그와 일치하지 않습니다. 전체 정책 전환이므로, 라이브 정책에서 새 규칙 하나를 시험하려면 alert 작업을 사용하고, 새 또는 마이그레이션된 정책에는 모니터 모드를 사용하세요. [알림 모드로 resolved IP validation 롤아웃](#roll-out-resolved-ip-validation-in-alert-mode)을 참조하세요.
* **롤백을 하나의 변경으로 유지하세요.** 인프라 코드에서 작업을 단일 값으로 정의하여, 의존성을 중단하는 규칙을 되돌리는 것이 일반 파이프라인을 통과하는 한 줄 변경이 되도록 하세요.

활성 인시던트 또는 확인된 위협에 대응하는 규칙은 예외입니다. 즉시 적용하고 이후에 로그를 검토하세요.

#### 감사 증거로 관찰 로그 보관 {#keep-the-observation-logs-as-audit-evidence}

창의 알림 및 플로우 로그는 규칙이 차단했을 트래픽을 보여주며, 적용 승인은 해당 로그가 정당화하는 결정입니다. 컴플라이언스 요구 사항이 설정한 보존 기간 동안 Amazon S3에 저장하고, 적용을 승인한 변경 기록과 함께 보관하세요. 이 로그를 폐기하는 팀은 감사자에게 차단 규칙이 무엇에 대해 테스트되었는지 보여줄 수 없습니다. 로그는 자체 저장 및 처리 비용이 있으므로, 검토에 필요한 로그 유형(알림, 플로우, 또는 TLS)만 활성화하고 보존 기간이 끝나면 수명 주기 정책으로 만료하세요. 창이 모니터 모드에서 실행된 경우, 로그는 적용 모드 동작의 근사치이며 감사자가 이에 대해 질문할 것입니다.

***핵심 인사이트:*** *모든 새 차단 규칙은 비적용 작업으로 시작합니다. 해당 창의 로그는 테스트 결과이자 적용을 정당화한 증거입니다.*

### IPv6 이그레스 보안 {#ipv6-egress-security}

#### IPv6 트래픽에 보안 그룹 아웃바운드 규칙 적용 {#apply-security-group-outbound-rules-for-ipv6-traffic}

[이그레스 전용 인터넷 게이트웨이](https://docs.aws.amazon.com/vpc/latest/userguide/egress-only-internet-gateway.html)는 아웃바운드 IPv6 트래픽을 허용하고 원치 않는 인바운드를 차단합니다. NAT 게이트웨이의 단방향 동작과 동등한 IPv6 방식입니다. 하지만 아웃바운드 트래픽을 필터링하지 않습니다. 보안 그룹이 첫 번째 제어입니다. IPv4와 마찬가지로 워크로드가 실제로 필요한 포트와 프로토콜로 아웃바운드 IPv6 규칙을 제한하세요.

일반적인 실수는 기본 `0.0.0.0/0` 및 `::/0` 아웃바운드 규칙을 그대로 두는 것입니다. 기본 전체 허용 아웃바운드 규칙을 제거하고 워크로드의 실제 이그레스 요구 사항에 대한 명시적 규칙으로 교체하세요.

#### IPv4와 IPv6에 동일하게 DNS Firewall 사용 {#use-dns-firewall-identically-for-ipv4-and-ipv6}

DNS Firewall은 조회 계층에서 작동하며 프로토콜에 무관합니다. 결과 연결이 IPv4 또는 IPv6를 사용하는지에 관계없이 도메인 조회를 차단합니다. DNS Firewall 규칙은 추가 구성 없이 두 주소 패밀리 모두에 동일하게 적용됩니다.

#### 관리형 NAT66이 없음을 이해 {#understand-that-there-is-no-managed-nat66}

AWS는 IPv6용 관리형 NAT를 제공하지 않습니다. IPv6 이그레스는 항상 분산형(VPC별 이그레스 전용 인터넷 게이트웨이)이며, IPv4처럼 공유 이그레스 VPC를 통해 중앙 집중화할 수 없습니다. 이는 다음을 의미합니다:

* IPv6 이그레스 검사는 VPC별(각 VPC의 Network Firewall 엔드포인트) 또는 DNS 계층(이그레스 토폴로지에 관계없이 중앙에서 관리되는 DNS Firewall)에서 이루어져야 합니다.
* 검사를 위해 모든 이그레스를 중앙 집중식 NAT 게이트웨이를 통해 라우팅하는 IPv6 동등 방식이 없습니다.
* 단일 물리적 검사 지점이 필요한 조직의 경우, 이는 IPv6 도입 계획의 요소입니다.

***핵심 인사이트:*** *IPv6 이그레스 보안은 보안 그룹과 DNS Firewall을 기본 제어로 사용합니다. 이그레스 전용 IGW는 방향성(아웃바운드 전용)을 제공하지만 필터링은 제공하지 않습니다. 보안 태세가 이것에만 의존해서는 안 됩니다.*

### 비용 최적화 {#cost-optimization}

#### Network Firewall보다 DNS Firewall을 먼저 배포 {#deploy-dns-firewall-before-network-firewall}

DNS Firewall은 백만 쿼리당 몇 분의 1센트 비용이 듭니다. Network Firewall은 엔드포인트당 시간별 요금과 GB당 처리 요금이 부과됩니다. DNS 계층에서 먼저 승인되지 않은 도메인을 차단하면 Network Firewall이 검사해야 할 트래픽을 생성하는 연결을 방지합니다. 높은 이그레스 환경에서 이 순서는 Network Firewall 처리 비용을 크게 줄일 수 있습니다.

| 서비스 | 요금 모델 | 일반적인 비용 요인 |
| --- | --- | --- |
| **보안 그룹** | 무료 | 없음 |
| **Route 53 DNS Firewall** | 처리된 백만 쿼리당 | 쿼리 볼륨 (일반적으로 무시할 수 있음) |
| **AWS Network Firewall** | 엔드포인트 시간당 + 처리된 GB당 | 방화벽 엔드포인트를 통한 트래픽 볼륨 |
| **NAT 게이트웨이** | 시간당 + 처리된 GB당 | 모든 IPv4 이그레스 트래픽 볼륨 |
| **VPC 엔드포인트 (인터페이스)** | 시간당 + 처리된 GB당 | AWS API 호출 볼륨 |
| **VPC 엔드포인트 (게이트웨이)** | 무료 | 없음 |

#### VPC 엔드포인트를 사용하여 NAT 게이트웨이 처리 요금 절감 {#use-vpc-endpoints-to-reduce-nat-gateway-processing-charges}

NAT 게이트웨이를 통과하는 S3, DynamoDB 또는 기타 AWS 서비스로의 모든 API 호출에는 처리 요금이 발생합니다. S3와 DynamoDB용 게이트웨이 엔드포인트는 무료이며 해당 트래픽을 NAT 경로에서 완전히 제거합니다. 트래픽이 많은 서비스(ECR, CloudWatch Logs, STS, KMS)의 인터페이스 엔드포인트는 며칠 내에 절감된 NAT 요금으로 비용을 회수하는 경우가 많습니다.

#### Network Firewall 배포 적정 규모 조정 {#right-size-network-firewall-deployment}

Network Firewall은 엔드포인트 시간당 요금이 부과됩니다. 분산형 모델에서 방화벽 엔드포인트가 있는 모든 VPC는 해당 시간별 비용을 지불합니다. 모든 VPC에 전체 트래픽 검사가 필요한 것은 아닙니다. 인터넷 이그레스가 없거나 이그레스가 DNS Firewall과 보안 그룹으로 완전히 커버되는 워크로드는 Network Firewall 엔드포인트가 필요하지 않습니다. 민감한 데이터를 처리하거나 DNS Firewall만으로는 커버할 수 없는 복잡한 이그레스 요구 사항이 있는 VPC에 Network Firewall을 예약하세요.

## 각 아웃바운드 제어를 사용해야 하는 경우 {#when-to-use-each-outbound-control}

각 제어는 이그레스 문제의 서로 다른 부분을 해결합니다. 어떤 것을 사용할지가 아니라, 워크로드의 위험 프로파일과 예산에 맞는 조합이 무엇인지가 핵심입니다.

**보안 그룹(아웃바운드 규칙)** 이 적합한 경우:

* 이그레스에 포트 및 프로토콜 제한이 필요한 경우 (항상 — 이것이 기본 기준선입니다)
* 워크로드의 목적지를 IP 범위 또는 접두사 목록으로 식별할 수 있는 경우
* 비용 없이, 지연 시간 없이 이그레스를 제어하고 싶은 경우

보안 그룹만으로는 **충분하지 않은** 경우:

* 목적지가 IP가 아닌 도메인 이름으로 식별되는 경우 (DNS Firewall 사용)
* 실제로 아웃바운드로 흐르는 트래픽에 대한 가시성이 필요한 경우 (Network Firewall 또는 VPC Flow Logs 사용)

**Route 53 DNS Firewall** 이 적합한 경우:

* 보안 그룹 이상의 이그레스 제어를 가장 저렴하게 구현하고 싶은 경우
* 워크로드가 도메인 이름으로 외부 서비스에 접근하는 경우 (대부분의 경우에 해당)
* 조직 전체에서 도메인 차단 또는 허용 목록 관리가 필요한 경우
* DNS 터널링을 방지하고 싶은 경우

DNS Firewall만으로는 **충분하지 않은** 경우:

* 워크로드가 하드코딩된 IP로 연결하는 경우 (Network Firewall 사용)
* 페이로드 검사 또는 IPS 시그니처가 필요한 경우 (Network Firewall 사용)
* 도메인이 아닌 URL 경로로 필터링해야 하는 경우 (TLS 검사가 포함된 Network Firewall 사용. [콘텐츠 검사가 필요한 플로우만 복호화](#decrypt-only-the-flows-that-need-content-inspection) 참조). 명시적 프록시 모드의 NAT/프록시 방화벽은 복호화 범위를 필요한 도메인으로 한정할 수 있습니다. TLS 검사는 다른 계정의 VPC 엔드포인트 연결을 통해서는 작동하지 않습니다

**AWS Network Firewall** 이 적합한 경우:

* 아웃바운드 트래픽의 스테이트풀 검사(IPS, 프로토콜 적용)가 필요한 경우
* 컴플라이언스 요건상 상세 메타데이터와 함께 모든 아웃바운드 연결을 로깅해야 하는 경우
* DNS를 우회하는 하드코딩된 IP로의 연결을 차단해야 하는 경우
* SNI를 통한 도메인 필터링, 또는 비 TLS 프로토콜에 대한 확인된 IP 검증이 DNS Firewall의 보완 수단으로 필요한 경우
* VPC 또는 서브넷을 공유하는 Amazon ECS 또는 Amazon EKS 워크로드 간에 이그레스 정책을 다르게 적용해야 하는 경우 (컨테이너 연결 사용)
* 자체 호스팅 Squid 또는 다른 포워드 프록시 플릿을 교체하는 경우 (NAT/프록시 방화벽 사용). 프록시 호스트명은 클라이언트의 가용 영역 내 방화벽 엔드포인트로만 확인되며 장애 조치가 없으므로, 클라이언트가 있는 모든 가용 영역에서 방화벽을 실행해야 합니다
* 중앙 집중식 IPv4 이그레스가 CIDR이 겹치는 VPC들을 하나의 이그레스 IP 주소 집합을 통해 처리해야 하는 경우 (NAT/프록시 방화벽 사용). NAT 게이트웨이는 IPv4 주소를 사용하므로, IPv6는 여전히 각 VPC의 이그레스 전용 인터넷 게이트웨이를 통해 나갑니다 ([관리형 NAT66이 없음을 이해하기](#understand-that-there-is-no-managed-nat66) 참조). 전체 NAT 비교는 [트래픽 패턴에 따른 NAT 옵션 선택](../connectivity/internet.md#choose-a-nat-option-by-traffic-pattern)을 참조하세요.

Network Firewall이 **적합하지 않은** 경우:

* DNS Firewall만으로 도메인 필터링 요건을 충족할 수 있는 경우 (비용 절감)
* 워크로드에 인터넷 이그레스가 없는 경우 (검사할 트래픽 없음)
* 예산 제약으로 인해 엔드포인트 시간당 요금이 부담스러운 경우 (DNS Firewall을 주요 수단으로 사용)
* NAT/프록시 방화벽으로 사용할 때, 목적지가 클라이언트 소스 IP를 확인해야 하거나 방화벽을 Transit Gateway 또는 AWS Cloud WAN에 연결해야 하는 경우 (라우팅 방화벽 사용)

**이그레스 TLS 검사** 가 적합한 경우:

* 규제 또는 보안 요건상 방화벽이 암호화된 트래픽 내부를 확인해야 하는 경우
* 검사가 필요한 플로우가 식별 가능한 워크로드에서 발생하여, 소스 범위와 목적지 포트로 범위를 지정할 수 있는 경우
* 활성화 전에 범위 내 모든 클라이언트에 서명 CA를 배포할 수 있는 경우

이그레스 TLS 검사가 **적합하지 않은** 경우:

* SNI 기반 도메인 허용 목록(기본 거부), DNS Firewall, 확인된 IP 검증으로 이미 요건을 충족하는 경우 (기본값)
* 클라이언트가 인증서 고정(certificate pinning), 상호 TLS, 또는 Encrypted Client Hello를 사용하는 경우. 방화벽이 클라이언트에 자체 인증서를 제시하고 클라이언트 인증서를 목적지로 전달하지 않으므로, 테스트를 통해 정상 동작이 확인되지 않는 한 범위에서 제외해야 합니다
* 특정 플로우가 아닌 모든 아웃바운드 트래픽에 포괄적으로 적용하려는 경우

**VPC 엔드포인트** 가 적합한 경우:

* 워크로드가 AWS 서비스를 호출하는 경우 (항상 — 사용 중인 서비스에 대한 엔드포인트를 배포하세요)
* NAT 게이트웨이 처리 비용을 줄이고 싶은 경우
* 보안 정책상 AWS API 트래픽이 인터넷 경로를 통하지 않아야 하는 경우

## 아웃바운드 제어와 다른 서비스의 결합 {#combining-outbound-controls-with-other-services}

| 조합 | 아웃바운드 제어가 제공하는 기능 | 다른 서비스가 제공하는 기능 |
| --- | --- | --- |
| **DNS Firewall + VPC Endpoints** | 인터넷으로 향하는 트래픽에 대한 도메인 기반 차단 | AWS 서비스 트래픽의 경로 제거(엔드포인트로 확인된 이름은 DNS Firewall에 도달하지 않음) |
| **DNS Firewall + Network Firewall** | DNS 확인 시 1차 도메인 필터링(저비용, 고속) | 실제 트래픽의 2차 검사(하드코딩된 IP, IPS 시그니처, 프로토콜 위반 탐지) |
| **Network Firewall + NAT gateway** | 트래픽이 외부로 나가기 전 스테이트풀 검사 | IPv4 주소 변환 및 이그레스 경로: 라우팅 방식 방화벽의 경우 방화벽 엔드포인트 이후에 자체 NAT 게이트웨이를 배치하여 검사 과정에서 클라이언트 소스 IP를 보존하고, NAT/프록시 방식 방화벽의 경우 방화벽이 생성하는 NAT 게이트웨이가 클라이언트 소스 IP를 대체 |
| **Security Groups + DNS Firewall** | ENI 수준의 포트/프로토콜 제한 | DNS 확인 시 도메인 기반 제한 |
| **Firewall Manager + DNS Firewall** | 중앙 집중식 정책 정의 및 자동 배포 | VPC별 DNS 쿼리 필터링 |
| **Firewall Manager + Network Firewall** | 계정 간 중앙 집중식 규칙 그룹 관리 | VPC별 또는 중앙 집중식 VPC 트래픽 검사 |
| **VPC Endpoints + Endpoint Policies** | AWS 서비스 트래픽을 위한 프라이빗 경로 | 권한 범위 지정(조직 버킷, 특정 KMS 키로 제한) |
| **Endpoint Policies + SCPs and RCPs** | 네트워크 엣지에서의 ID 및 리소스 범위 지정 | 예상 네트워크에 대한 조직 전체 리소스 측 적용(데이터 경계) |
| **DNS Firewall + CloudWatch** | 도메인 필터링 및 차단 | 차단된 쿼리 알림, 이그레스 패턴 대시보드 |
| **Network Firewall + Amazon ECS / Amazon EKS** | 컨테이너 연결을 활용한 워크로드별 이그레스 규칙 | 소스 IP 집합을 최신 상태로 유지하는 태스크 및 파드 라이프사이클 이벤트 |

## 중앙 집중식 vs. 분산형 이그레스 검사 {#centralized-vs-decentralized-egress-inspection}

[인터넷 연결](../connectivity/internet.md) 페이지에서는 연결 관점에서 중앙 집중식 이그레스와 분산형 이그레스의 아키텍처 트레이드오프를 다룹니다. 보안 관점에서 핵심 질문은 **검사가 어디서 이루어지는가**입니다.

| 항목 | 분산형 검사 | 중앙 집중식 검사 |
| --- | --- | --- |
| **검사 위치** | VPC별 Network Firewall 엔드포인트, VPC별 DNS Firewall(중앙에서 관리) | 공유 이그레스 VPC 내 단일 Network Firewall |
| **정책 일관성** | Firewall Manager를 통해 달성 — 모든 곳에 동일한 규칙 그룹 적용 | 단일 검사 지점을 통해 달성 — 모든 트래픽이 하나의 방화벽을 통과 |
| **IPv6 지원** | 자연스럽게 동작(IPv6 이그레스는 설계상 VPC별로 구성) | IPv6는 중앙 집중화 불가(관리형 NAT66 없음), IPv6 검사는 무조건 VPC별로 수행 |
| **장애 반경** | 방화벽 문제가 하나의 VPC에만 영향 | 방화벽 문제가 모든 소비자 VPC에 영향 |
| **대규모 비용** | VPC별 엔드포인트 시간 비용이 누적 | 엔드포인트 세트는 하나이지만, 모든 플로우에 Transit Gateway/Cloud WAN 처리 비용 발생 |
| **가시성** | VPC별 플로우 로그 및 방화벽 로그 | 모든 이그레스 트래픽에 대한 단일 통합 뷰 |
| **적합한 환경** | 소규모 환경, 팀 자율성, 듀얼 스택 워크로드 | 전담 보안 운영 조직을 갖춘 대규모 환경, IPv4 중심 트래픽, 단일 검사 지점을 요구하는 컴플라이언스 |

***핵심 인사이트:*** *중앙 집중식 검사와 분산형 검사 모두 Firewall Manager를 통해 관리할 경우 균일한 정책을 제공합니다. 차이점은 데이터 플레인이 분산형(VPC별 엔드포인트)이냐 집중형(공유 이그레스 VPC)이냐에 있습니다. 정책 일관성은 두 방식 모두 달성 가능하므로, 운영 모델과 비용을 기준으로 선택하십시오.*

## 문서 {#documentation}

<div class="grid cards" markdown>

*   :material-file-document: **Route 53 DNS Firewall**

    ---

    관리형 도메인 목록 및 사용자 지정 규칙을 포함하여 VPC에서 발생하는 DNS 쿼리에 대한 도메인 기반 필터링.

    [:octicons-arrow-right-24: DNS Firewall 문서](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-dns-firewall.html)

*   :material-file-document: **AWS Network Firewall**

    ---

    Suricata 호환 IPS, 도메인 필터링, 프로토콜 검사 기능을 갖춘 관리형 스테이트풀 방화벽.

    [:octicons-arrow-right-24: Network Firewall 문서](https://docs.aws.amazon.com/network-firewall/latest/developerguide/what-is-aws-network-firewall.html)

*   :material-file-document: **Network Firewall 컨테이너 연결**

    ---

    Amazon ECS 태스크 및 Amazon EKS 파드를 위한 동적 IP 세트, 속성 필터, 규칙 그룹 참조 및 공유.

    [:octicons-arrow-right-24: 컨테이너 연결 문서](https://docs.aws.amazon.com/network-firewall/latest/developerguide/container-associations.html)

*   :material-file-document: **Network Firewall TLS 검사**

    ---

    TLS 검사 구성, 인증서 요구 사항, 범위, 그리고 복호화된 트래픽에 적용되는 고려 사항 및 제한 사항.

    [:octicons-arrow-right-24: TLS 검사 문서](https://docs.aws.amazon.com/network-firewall/latest/developerguide/tls-inspection-configurations.html)

*   :material-file-document: **TLS 검사용 인증서**

    ---

    아웃바운드 검사를 위한 CA 인증서 요구 사항, 인증서 해지 확인, AWS Private CA의 하위 CA 사용 방법.

    [:octicons-arrow-right-24: TLS 검사 인증서 문서](https://docs.aws.amazon.com/network-firewall/latest/developerguide/tls-inspection-certificate-requirements.html)

*   :material-file-document: **AWS Firewall Manager**

    ---

    AWS WAF, Network Firewall, DNS Firewall, 보안 그룹에 대해 AWS Organizations 전반에 걸친 중앙 집중식 보안 정책 관리.

    [:octicons-arrow-right-24: Firewall Manager 문서](https://docs.aws.amazon.com/waf/latest/developerguide/fms-chapter.html)

*   :material-file-document: **VPC 엔드포인트 (AWS PrivateLink)**

    ---

    인터넷 게이트웨이, NAT 또는 퍼블릭 IP 없이 AWS 서비스에 프라이빗으로 연결.

    [:octicons-arrow-right-24: PrivateLink 문서](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html)

*   :material-file-document: **AWS에서 데이터 경계 구축**

    ---

    ID, 리소스, 네트워크 목표와 각각을 적용하는 정책 유형, 그리고 계획해야 할 예외 사항을 정의하는 백서.

    [:octicons-arrow-right-24: 데이터 경계 백서](https://docs.aws.amazon.com/whitepapers/latest/building-a-data-perimeter-on-aws/building-a-data-perimeter-on-aws.html)

*   :material-github: **데이터 경계 정책 예시**

    ---

    서비스 주체 및 AWS 소유 리소스 예외를 포함하여 각 경계 목표에 대한 SCP, RCP, VPC 엔드포인트 정책 샘플.

    [:octicons-arrow-right-24: 정책 예시 리포지토리](https://github.com/aws-samples/data-perimeter-policy-examples)

*   :material-file-document: **VPC 엔드포인트 정책**

    ---

    엔드포인트 정책의 작동 방식, 지원하는 엔드포인트, 기본 전체 액세스 정책.

    [:octicons-arrow-right-24: 엔드포인트 정책 문서](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-access.html)

*   :material-currency-usd: **NAT 게이트웨이 요금**

    ---

    VPC 엔드포인트 및 DNS Firewall을 1차 제어 수단으로 활용하는 비용 근거가 되는 시간당 및 GB당 처리 요금.

    [:octicons-arrow-right-24: NAT 게이트웨이 요금](https://aws.amazon.com/vpc/pricing/)

*   :material-file-document: **Network Firewall NAT/프록시 방화벽**

    ---

    방화벽이 생성하는 명시적 포워드 프록시 및 NAT 게이트웨이, 요구 사항, 생성 시 고정되는 설정, 라우팅 방화벽과의 차이점.

    [:octicons-arrow-right-24: NAT/프록시 방화벽 문서](https://docs.aws.amazon.com/network-firewall/latest/developerguide/nfw-proxy.html)

</div>

## 관련 페이지 {#related-pages}

**다른 보안 주제와의 관계:**

* **[경계 제어](perimeter-inbound.md)**: 인바운드 트래픽 필터링을 다루며, 네트워크 보안의 나머지 절반을 담당합니다. 아웃바운드 제어는 경계 제어를 보완하여 완전한 보안 태세를 형성합니다.
* **[네트워크 세분화](segmentation.md)**: 워크로드 간 이스트-웨스트 트래픽을 제어합니다. 아웃바운드 제어는 환경을 벗어나는 노스-사우스 트래픽을 처리합니다.

**연결과의 관계:**

* **[인터넷 연결](../connectivity/internet.md)**: 중앙 집중식 대 분산형 이그레스(egress)의 아키텍처 결정, NAT 게이트웨이 모드, IPv6 이그레스 경로를 다룹니다. 이 페이지는 해당 연결 패턴 위에 보안 제어를 추가합니다.
* **[AWS 내부 연결](../connectivity/within-aws.md)**: Transit Gateway와 Cloud WAN은 중앙 집중식 이그레스 검사 패턴을 선택할 때 이를 가능하게 하는 전송 계층입니다.

**기반과의 관계:**

* **[Amazon VPC](../foundation/vpc.md)**: VPC는 아웃바운드 제어가 동작하는 경계입니다. 보안 그룹, 라우팅 테이블, VPC 엔드포인트는 모두 VPC 수준의 구성 요소입니다.
* **[서브넷](../foundation/subnets.md)**: 서브넷 설계에 따라 NAT 게이트웨이, Network Firewall 엔드포인트, 이그레스 전용 IGW의 배치 위치가 결정됩니다.
