# 원격 액세스 {#remote-access}

!!! info "사전 요구 사항"
    이 섹션은 [Amazon VPC](../foundation/vpc.md) 및 [AWS Organizations](../foundation/organizations.md)에 대한 이해를 전제로 합니다. AWS 네트워킹 기초가 처음이라면 해당 항목을 먼저 검토하세요.

AWS는 사용자에게 프라이빗 애플리케이션 액세스를 제공하는 두 가지 방법을 제공합니다. 하나는 디바이스를 네트워크에 배치하는 네트워크 액세스이고, 다른 하나는 정책 결정에 따라 애플리케이션 하나씩 노출하는 제로 트러스트 애플리케이션 액세스입니다. 두 방법 모두 하이브리드 연결 환경 여부와 관계없이 동일하게 작동하며, 사용자에게 부여되는 것이 다릅니다.

**네트워크 액세스**는 사용자에게 네트워크상의 위치를 부여합니다. 디바이스는 IP 주소를 할당받으며, 도달 가능한 범위는 라우트와 인가 규칙에 의해 결정됩니다. 따라서 연결이 유지되는 동안 광범위한 도달성이 지속적으로 유지됩니다. 이 방식은 여러 호스트와 포트에 걸쳐 작업하는 관리자, 비 TCP 프로토콜, IP 주소로 클라이언트를 식별하는 애플리케이션에 적합합니다. AWS에서는 [AWS Client VPN](#aws-client-vpn)이 이를 제공합니다.

**제로 트러스트 애플리케이션 액세스**는 사용자에게 애플리케이션에 대한 액세스를 부여하며, 네트워크 액세스는 절대 부여하지 않습니다. 모든 요청은 ID와 디바이스 상태를 기반으로 인증 및 인가되며, 애플리케이션은 해당 정책 지점을 통해서만 접근할 수 있습니다. 따라서 자격 증명이나 디바이스가 침해되더라도 네트워크 범위 전체가 아닌 단일 애플리케이션만 노출됩니다. 정책 지점은 [AWS Verified Access](#aws-verified-access)를 통해 AWS가 운영하거나, [파트너 SSE(Security Service Edge) 솔루션](#partner-sse-solutions)을 통해 운영할 수 있습니다. 파트너 SSE 솔루션은 프라이빗, SaaS, 인터넷 액세스 전반에 동일한 정책을 적용합니다. 파트너 SSE 솔루션은 Transit Gateway 또는 Cloud WAN 네트워크에 대한 관리형 어태치먼트인 [Amazon VPC SSE 연결](#managed-connectivity-with-amazon-vpc-sse-connect)을 통해, 또는 [직접 구축한 연결](#self-built-connectivity-to-the-provider)을 통해 AWS 네트워크에 접근합니다.

새로운 애플리케이션 액세스에는 제로 트러스트 애플리케이션 액세스를 권장합니다. 이 방식은 다수의 애플리케이션과 사용자에 걸쳐 더 잘 확장되고, VPN 클라이언트 및 엔드포인트 인증서 유지 관리 부담을 없애며, 네트워크 계층에서 복제하기 어려운 요청별 정책을 적용합니다. 액세스 정책이 이미 존재하는 위치를 기준으로 옵션을 선택하세요. 사용자와 지사가 이미 SSE 공급자를 통해 연결되고 있다면, 두 번째 정책 지점을 추가하는 대신 해당 공급자를 AWS로 확장하고, 공급자가 일반 공급(GA) 상태일 때 SSE 연결을 통해 연결하세요. 프리뷰 상태의 공급자이거나 SSE 연결이 아직 지원하지 않는 공급자 및 리전에 대해서는 직접 구축한 연결을 유지하세요. 그 외의 경우에는 Verified Access로 시작하세요. 네트워크 액세스는 실제로 필요한 경우에만 유지하세요.

## AWS Client VPN {#aws-client-vpn}

AWS Client VPN은 최종 사용자에게 VPC에 대한 네트워크 수준 연결을 제공하는 관리형 OpenVPN 호환 서비스입니다. 연결된 각 클라이언트는 사용자가 구성한 클라이언트 CIDR에서 IP 주소를 할당받으며, 연결된 VPC의 리소스(그리고 전송 경로를 통해 다른 VPC 및 온프레미스 네트워크)에 접근할 수 있습니다. 인증은 Active Directory, AWS IAM Identity Center와 같은 ID 공급자를 통한 SAML 기반 페더레이션, 그리고 인증서 기반 상호 인증을 지원합니다.

Client VPN은 사용자가 실제로 네트워크 계층 도달성이 필요한 경우에 적합합니다. 예를 들어 서브넷 내 여러 호스트와 포트에 임시 액세스가 필요한 관리자(단일 관리형 애플리케이션이 아닌 경우), 직접 IP 연결이나 비TCP 프로토콜이 필요한 도구, 또는 IP 주소로 클라이언트를 인증하는 레거시 애플리케이션이 이에 해당합니다. 또한 사용자가 이미 VPN 클라이언트 사용에 익숙하고 애플리케이션이 ID 인식 액세스 방식으로 리팩터링되지 않은 기존 워크플로에도 적합합니다.

### AWS Client VPN 모범 사례 {#aws-client-vpn-best-practices}

#### 기본적으로 분할 터널 사용 {#use-split-tunnel-by-default}

특정 컴플라이언스 요구 사항으로 인해 풀 터널이 필요한 경우가 아니라면, 분할 터널을 사용하여 AWS로 향하는 트래픽만 Client VPN을 통과하고 일반 인터넷 트래픽은 클라이언트의 로컬 네트워크를 통해 직접 나가도록 하세요. 풀 터널은 이그레스 비용을 증가시키고 VPN 엔드포인트에 부하를 집중시킵니다. 분할 터널은 사용자 경험도 향상시킵니다. 지연 시간에 민감한 트래픽(화상 통화, 스트리밍)은 로컬 인터넷 경로를 유지합니다.

#### 라우팅만이 아닌 권한 부여 규칙 정의 {#define-authorization-rules-not-just-routes}

Client VPN 권한 부여 규칙은 어떤 사용자가 어떤 대상에 접근할 수 있는지를 제어합니다. 라우팅 테이블만으로는 트래픽이 흐를 수 있지만, 일치하는 권한 부여 규칙이 없으면 사용자는 자신의 역할이 접근해서는 안 되는 대상에도 여전히 접근할 수 있습니다. 직무 기능을 기준으로 권한 부여 규칙을 설계하세요. 관리자는 관리 서브넷에 대한 SSH/RDP 액세스를 허용하고, 개발자는 애플리케이션 VPC에 대한 액세스를 허용하며, 일반 사용자는 자신에게 필요한 특정 애플리케이션에만 액세스를 허용합니다.

#### 충돌을 피하기 위한 클라이언트 CIDR 계획 {#plan-the-client-cidr-to-avoid-conflicts}

클라이언트 CIDR(연결된 VPN 클라이언트에 할당되는 IP 범위)은 VPC CIDR, 피어링된 VPC, 온프레미스 네트워크 또는 다른 VPN 클라이언트 풀과 겹치지 않아야 합니다. IPAM 계획에서 전용 범위를 사용하세요. VPC 및 온프레미스에 일반적으로 사용되는 `10.0.0.0/8` 공간과의 충돌을 피하기 위해 `172.16.0.0/12` 공간에서 `/16`을 사용하는 것이 일반적인 선택입니다.

#### 가용 영역뿐만 아니라 엔드포인트 수를 기준으로 확장 {#scale-by-endpoint-count-not-just-availability-zone}

Client VPN 엔드포인트는 많은 동시 연결을 지원하지만, 크기 조정 시 안정적인 상태뿐만 아니라 최대 동시 사용자 수를 고려해야 합니다. CloudWatch에서 `ActiveConnectionsCount`와 `CrlDaysToExpiry`를 모니터링하세요. 수천 명의 동시 사용자가 있는 조직의 경우, 사용자 집단 또는 애플리케이션 그룹별로 세분화된 여러 엔드포인트를 고려하세요.

#### ID와 디바이스 포스처 결합 {#combine-identity-with-device-posture}

사용자만 인증하면 그들이 사용하는 디바이스가 무엇이든 신뢰하게 됩니다. ID와 디바이스 포스처를 결합하여 액세스가 디바이스의 보안 상태(컴플라이언스 상태, 디스크 암호화, 방화벽)에도 의존하도록 하세요. 이를 통해 포스처에 민감한 사용자 집단에 대해 "신뢰할 수 있는 사용자"에서 "정상 디바이스를 사용하는 신뢰할 수 있는 사용자"로 기준을 높일 수 있습니다. 포스처는 지속적으로 적용됩니다. 디바이스가 연결될 때 확인되고 세션 기간 동안 재평가되므로, 컴플라이언스를 벗어난 디바이스는 다음 재연결 시까지 신뢰되는 것이 아니라 즉시 연결이 끊깁니다. 이는 Client VPN 권한 부여 규칙을 대체하는 것이 아니라 그 위에 레이어로 추가되는 별도의 정책이므로, 두 가지 모두 유지 관리해야 합니다.

디바이스를 확인할 수 있는 신호와 정책 정의 방법은 [AWS Client VPN의 디바이스 포스처](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/device-posture.html)를 참조하세요.

#### 포스처 적용 전 클라이언트 및 공급자 지원 범위 확인 {#confirm-client-and-provider-coverage-before-enforcing-posture}

포스처 게이팅은 연결 가능한 대상을 제한하므로, 먼저 자신의 플릿을 대상으로 검증하세요. 이 기능은 AWS에서 제공하는 클라이언트가 필요하므로, 서드파티 OpenVPN 클라이언트는 포스처 게이팅이 적용된 엔드포인트에 연결할 수 없습니다. 포스처는 지원되는 디바이스 신뢰 공급자에서도 제공되며, 공급자 및 OS 지원 범위는 다양합니다. 적용하기 전에 플릿이 지원 범위에 포함되는지 확인하고, 현재 목록은 [지원되는 디바이스 신뢰 공급자](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/device-posture-providers.html) 페이지에서 확인하세요. 그런 다음 섀도 모드로 정책을 실행하세요. 섀도 모드는 아무도 차단하지 않고 결정 내용을 로깅하므로, 실제 적용 전에 차단될 수 있는 디바이스를 미리 파악할 수 있습니다.

## AWS Verified Access {#aws-verified-access}

AWS Verified Access는 VPN 클라이언트 없이 기업 애플리케이션에 대한 제로 트러스트 액세스를 제공합니다. 사용자는 브라우저 또는 애플리케이션 전용 클라이언트를 통해 애플리케이션에 접근하며, Verified Access는 ID(AWS IAM Identity Center 또는 서드파티 ID 공급자 제공)와 디바이스 상태(CrowdStrike 또는 모바일 디바이스 관리 벤더와 같은 통합 디바이스 신뢰 공급자 제공)를 결합한 정책에 따라 모든 요청을 평가합니다. 정책을 충족하지 않는 요청은 거부되고, 충족하는 요청은 애플리케이션으로 전달됩니다.

Verified Access는 웹 기반 애플리케이션(HTTP/HTTPS)과 TCP, SSH, RDP를 통해 접근하는 비웹 애플리케이션을 모두 지원합니다. 웹 애플리케이션은 별도의 클라이언트 설치 없이 표준 브라우저로 접근할 수 있으며, HTTP(S) 이외의 엔드포인트는 사용자 디바이스에 [Verified Access Connectivity Client](https://docs.aws.amazon.com/verified-access/latest/ug/connectivity-client.html)가 필요합니다. 정책은 AWS에서 중앙 집중식으로 관리되며 Cedar 정책 언어로 표현되고, 요청별로 ID, 디바이스 상태, 요청 컨텍스트에 따라 평가됩니다. 따라서 네트워크 연결의 지속적인 도달 가능성을 상속하는 방식이 아니라 개별 요청마다 독립적으로 인가가 이루어집니다.

### AWS Verified Access 모범 사례 {#aws-verified-access-best-practices}

#### SSE 공급자를 아직 사용하지 않는 경우 Verified Access로 시작하기 {#start-with-verified-access-when-you-dont-already-use-an-sse-provider}

사용자가 아직 SSE 공급자를 거치지 않는 환경에서는 다음과 같은 이유로 AWS Verified Access가 새로운 애플리케이션 액세스를 위한 권장 옵션입니다.

* **엔드포인트에 배포, 배포, 유지 관리할 VPN 클라이언트가 없습니다.** 사용자는 이미 사용 중인 표준 클라이언트(브라우저 또는 프로토콜별 클라이언트)를 통해 애플리케이션에 접근합니다.
* **ID와 디바이스 상태를 기반으로 한 요청별 정책 평가**를 수행하며, 상태 확인 통과 후 VPN 연결이 부여하는 지속적인 네트워크 도달 가능성 방식과 다릅니다.
* **모든 액세스 시도(허용 및 거부)에 대한 포괄적인 로깅**이 이루어지며, 이유, 사용자, 디바이스 컨텍스트가 함께 기록됩니다. VPN 연결 로그와 애플리케이션 로그를 별도로 조합하는 방식으로는 이를 재구성하기 어렵습니다.
* **규모에 따른 간소화된 운영 모델.** 새 애플리케이션 온보딩 시 VPN 인가 규칙을 확장하고 경로를 재전파하는 대신, Verified Access 엔드포인트와 정책만 추가하면 됩니다.

#### 처음부터 디바이스 신뢰 통합하기 {#integrate-device-trust-from-day-one}

Verified Access 정책은 ID와 디바이스 상태를 *함께* 결합할 때 가장 큰 효과를 발휘합니다. 디바이스 신뢰 공급자(CrowdStrike, Jamf 또는 다른 MDM/EDR 벤더)는 나중에 추가하는 기능이 아니라 배포 시점부터 연결하십시오. ID만 확인하는 정책은 기존 SSO 확인과 크게 다르지 않습니다. 디바이스 상태(OS 패치 수준, 디스크 암호화, EDR/컴플라이언스 상태 등 디바이스 신뢰 공급자가 보고하는 신호)를 추가하는 것이 Verified Access를 진정한 제로 트러스트로 만드는 핵심입니다.

#### 세분화되고 감사 가능한 액세스 제어를 위해 Cedar 정책 사용하기 {#use-cedar-policies-for-fine-grained-auditable-access-control}

Verified Access가 사용하는 정책 언어인 Cedar는 사용자 속성, 그룹 멤버십, 디바이스 상태 신호, 요청 속성(IP, 시간, 애플리케이션)에 대한 조건을 지원합니다. "인증된 모든 사용자 허용"과 같은 광범위한 규칙 대신 애플리케이션별로 명시적인 정책을 작성하십시오. 세분화된 정책은 감사가 용이하고, 컴플라이언스 팀에 설명하기 쉬우며, 자격 증명이 침해되었을 때의 장애 반경을 줄여줍니다.

#### Client VPN에서 점진적으로 마이그레이션하기 {#migrate-from-client-vpn-incrementally}

Verified Access가 현재 적합하지 않은 경우 Client VPN을 계속 사용할 수 있으며, 마이그레이션 중에는 두 가지를 함께 운영할 수 있습니다. 권장 패턴은 다음과 같습니다.

1. 처음부터 새 애플리케이션에는 Verified Access 배포
2. 기존 애플리케이션은 라이프사이클에 맞춰 Verified Access로 마이그레이션(일반적으로 다음 주요 업데이트 또는 보안 검토 시)
3. 네트워크 계층 도달 가능성이 실제로 필요한 경우(VPC 내 라우팅 가능한 IP, 임의의 호스트 및 포트, 비TCP 프로토콜)로 Client VPN 범위를 점진적으로 축소
4. 애플리케이션 포트폴리오가 현대화됨에 따라 시간이 지나면서 Verified Access로 통합

[Client VPN과 Verified Access 상호 운용성 패턴](https://aws.amazon.com/blogs/networking-and-content-delivery/aws-client-vpn-and-aws-verified-access-migration-and-interoperability-patterns/)에서 이러한 마이그레이션 경로를 자세히 다루고 있습니다.

## 파트너 SSE 솔루션 {#partner-sse-solutions}

SSE(Security Service Edge) 공급자는 공급자가 운영하는 단일 정책 지점에서 프라이빗 애플리케이션에 대한 제로 트러스트 액세스와 함께 안전한 인터넷 및 SaaS 액세스를 제공합니다. 사용자와 지사는 공급자 솔루션에 연결하고, 솔루션은 이들을 인증하고 정책을 적용하며 트래픽을 검사하고 소스 NAT를 적용할 수 있습니다. 프라이빗 애플리케이션에 대해 허용된 트래픽은 AWS 네트워크로 전달됩니다. AWS 설계 결정 사항은 해당 트래픽이 네트워크에 도달하는 방법입니다. 즉, 일반 공급 중인 공급자에게 권장되는 관리형 옵션인 Amazon VPC SSE connect를 통하거나, 직접 구축하고 운영하는 연결을 통하는 방법 중 하나를 선택합니다.

### Amazon VPC SSE connect를 통한 관리형 연결 {#managed-connectivity-with-amazon-vpc-sse-connect}

[Amazon VPC SSE connect](https://docs.aws.amazon.com/network-manager/latest/sse-connect/what-is-sse-connect.html)는 관리형 어태치먼트를 통해 Transit Gateway 또는 Cloud WAN 코어 네트워크를 SSE 공급자에 연결하며, 운영해야 할 터널이나 커넥터 어플라이언스가 없습니다. 공급자는 선택한 리전에서 SSE connect와 피어링하고, 사용자는 공급자 서비스에 진입하는 위치에 관계없이 연결된 모든 네트워크의 프라이빗 애플리케이션에 접근할 수 있습니다.

AWS는 연결만 제공합니다. 사용자 인증, 검사, 보안 정책, 소스 NAT는 공급자와의 계약에 따라 공급자가 수행합니다. 지원되는 공급자와 리전은 다를 수 있으므로, 계획을 수립하기 전에 AWS Marketplace에서 SSE connect에 등록된 공급자를 확인하십시오. 프리뷰 상태의 공급자는 의존하기 전에 충분히 평가하고, 프로덕션 사용자 액세스를 해당 공급자 기반으로 구축하지 마십시오.

### SSE connect 모범 사례 {#sse-connect-best-practices}

#### 어태치먼트 사전 요구 사항을 확인하고 소유자별로 작업을 분리하십시오 {#check-the-attachment-prerequisites-and-split-the-work-by-owner}

Transit Gateway와 Cloud WAN은 각각 SSE connect 어태치먼트에 고유한 제한을 적용합니다. 사용하는 서비스의 제한을 확인하고, 어태치먼트를 생성하기 전에 각 단계의 담당자를 합의하십시오. 두 경우 모두 SSE connect 소유자가 어태치먼트를 생성합니다.

* **Transit Gateway:** 트랜짓 게이트웨이에는 암호화 지원, 1:1 NAT, 정책 기반 라우팅이 비활성화되어 있어야 합니다([사전 요구 사항](https://docs.aws.amazon.com/vpc/latest/tgw/create-sse-connect-attachment.html)). 이 중 하나라도 사용 중이라면 어태치먼트를 연결할 수 없습니다. SSE connect 전용 별도 트랜짓 게이트웨이를 만들고 [피어링](https://docs.aws.amazon.com/vpc/latest/tgw/how-transit-gateways-work.html#tgw-route-table-peering)으로 기존 게이트웨이에 연결하는 방법도 있지만, 피어링은 정적 경로만 지원합니다. 양방향 경로 교환을 정적 경로로 계획하고, 사용자를 이전하기 전에 `GetSseConnectRoutes`로 공급자가 학습하는 내용을 확인하십시오. SSE connect 소유자만 어태치먼트를 삭제할 수 있습니다. 다른 계정이 트랜짓 게이트웨이를 소유하는 경우, 해당 계정은 AWS RAM을 통해 공유하고, 어태치먼트를 수락하며, 경로를 연결하고 전파합니다.
* **Cloud WAN:** 기능 사전 요구 사항은 없지만, 코어 네트워크당 하나의 SSE connect 어태치먼트만 허용되며 전체 코어 네트워크에 적용됩니다([제한 사항](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-sse-attachment.html#cloudwan-sse-attachment-limits)). 코어 네트워크 정책 소유자는 네트워크 함수 그룹, 어태치먼트 정책 규칙, `send-to` 작업을 추가합니다. 어태치먼트의 태그는 생성 후 변경할 수 없으며, 규칙이 일치하는 태그가 없는 어태치먼트는 사용 가능 상태로 표시되지만 트래픽을 전달하지 않으므로, 정책 소유자와 태그를 먼저 합의하십시오.

#### 공급자의 기본 경로가 도달하는 위치를 결정하십시오 {#decide-where-the-providers-default-routes-land}

어태치먼트는 공급자가 할당할 때 공급자의 소스 NAT 범위와 함께 `0.0.0.0/0` 및 `::/0`을 가져오며, 반환 트래픽에 필요한 범위 없이는 기본 경로를 가져올 수 없습니다. 더 구체적인 경로가 없는 모든 트래픽(동서 트래픽 포함)은 공급자로 전달되므로, 사용자 액세스와 인터넷 이그레스를 함께 설계하십시오.

* **Transit Gateway:** 공급자는 연결된 라우팅 테이블의 경로를 학습하므로, 사용자가 접근해야 하는 애플리케이션 프리픽스만 포함하는 라우팅 테이블에 어태치먼트를 연결하고, 사용자에게 트래픽을 반환하는 라우팅 테이블에만 전파하십시오. 기존 정적 기본 경로는 주소 패밀리별로 우선순위를 유지합니다. 어태치먼트에 정적 경로를 생성하지 마십시오.
* **Cloud WAN:** `send-to` 작업은 세그먼트의 프리픽스를 공급자와 공유하고 공급자의 `0.0.0.0/0` 및 `::/0`을 세그먼트로 가져옵니다. 더 구체적인 경로는 여전히 직접 경로를 사용합니다. 공급자를 통한 이그레스가 허용되는 세그먼트에만 `send-to`를 사용하거나, 사용자가 접근하는 애플리케이션을 전용 세그먼트에 배치하십시오. 어태치먼트는 `send-via`와 함께 사용할 수 없습니다.

#### 노출할 프리픽스를 계획하십시오 {#plan-the-prefixes-you-expose}

공급자는 어태치먼트와 연결된 Transit Gateway 라우팅 테이블의 모든 프리픽스, 또는 `send-to` 작업이 있는 모든 Cloud WAN 세그먼트의 모든 프리픽스를 학습합니다. 해당 라우팅 테이블에 전파하는 VPC 또는 공급자에게 전송하는 세그먼트를 선택하여 수를 제어하고, 현재 [SSE connect 할당량](https://docs.aws.amazon.com/network-manager/latest/sse-connect/sse-connect-quotas.html)과 비교하여 확인하십시오. IPv4와 IPv6 프리픽스를 함께 계획하십시오. 공급자는 해당 주소 패밀리의 프리픽스가 라우팅 테이블 또는 세그먼트에 있는 경우에만 해당 주소 패밀리를 통해 애플리케이션에 접근할 수 있습니다. 동일한 SSE connect의 어태치먼트를 통해 광고되는 프리픽스는 겹치지 않아야 합니다.

#### 공급자의 소스 NAT 범위를 허용하십시오 {#allow-the-providers-source-nat-ranges}

사용자의 트래픽은 사용자 주소가 아닌 공급자의 소스 NAT 범위에서 도달합니다. `GetSseConnectRoutes`에서 `SNAT` 유형으로 나열된 모든 범위(IPv4 및 IPv6)를 보안 그룹, 네트워크 ACL, 호스트 방화벽, 애플리케이션 허용 목록에서 허용하십시오. Flow Logs에도 해당 주소가 표시되므로, 사용자별 귀속 정보는 공급자의 로그에 있습니다.

#### 사용자를 이전하기 전에 경로를 확인하십시오 {#confirm-routes-before-moving-users}

경로는 계정 링크가 `LINKED` 상태이고 리전의 피어가 `HEALTHY` 상태인 경우에만 나타납니다([문제 해결](https://docs.aws.amazon.com/network-manager/latest/sse-connect/sse-connect-troubleshooting.html)). 사용자를 이전하기 전에 두 상태를 모두 확인하고, AWS 측에서는 `SearchTransitGatewayRoutes` 또는 Cloud WAN 라우팅 정보를 통해, 공급자가 교환하는 내용은 `GetSseConnectRoutes`를 통해 두 기본 경로를 포함한 예상 IPv4 및 IPv6 경로가 있는지 확인하십시오. 사용자를 이전한 후에는 [AWS 서비스 모니터링](../observability/service-monitoring.md#amazon-vpc-sse-connect)에 설명된 대로 모니터링하십시오.

#### 모든 비용 계층을 고려하십시오 {#account-for-every-cost-layer}

SSE connect는 공급자가 보고하는 리전당 시간당 요금과 구독 사용자당 월별 요금이 부과됩니다([Amazon VPC 요금](https://aws.amazon.com/vpc/pricing/)). Transit Gateway 또는 Cloud WAN 어태치먼트 및 데이터 처리 요금은 평소와 같이 적용되며, 공급자는 구독 요금을 별도로 청구합니다. Client VPN 또는 Verified Access와 비교할 때는 공급자 구독 비용을 포함하십시오. 조직에서 SaaS 및 인터넷 액세스를 위해 이미 지불하고 있는 경우가 많기 때문입니다.

### 공급자에 대한 자체 구축 연결 {#self-built-connectivity-to-the-provider}

공급자가 SSE connect에서 지원되지 않거나 아직 프리뷰 상태이거나, SSE connect가 필요한 리전을 지원하지 않는 경우 연결을 직접 구축하십시오. 이는 [외부 보안 공급자 이그레스](internet.md#external-security-provider-egress)와 동일한 라우팅 설계이지만 방향이 반대입니다. 즉, 공급자가 워크로드 트래픽을 수신하는 대신 사용자 트래픽을 네트워크로 전송합니다. 일반적으로 두 가지 형태가 있습니다.

* **공급자에서 Transit Gateway 또는 Cloud WAN으로의 터널**: Site-to-Site VPN을 통하거나, 공급자 엣지가 VPC 호스팅 어플라이언스를 통해 도달하는 경우 Connect를 사용합니다. 하나의 터널 세트가 허브 뒤의 모든 네트워크를 지원합니다.
* **VPC 내 공급자 커넥터 어플라이언스**: 인바운드 라우팅이 필요하지 않도록 공급자에 아웃바운드 연결을 엽니다. 각 VPC 또는 VPC 그룹에는 자체 커넥터 배포가 필요하며, 많은 VPC에 걸쳐 운영하기 어려워집니다.

터널 형태의 경우:

| 결정 사항 | 권장 설계 | 이유 |
| --- | --- | --- |
| **라우팅 경계** | 공급자 어태치먼트를 전용 Transit Gateway 라우팅 테이블 또는 Cloud WAN 세그먼트에 배치합니다. 동일한 공급자가 인터넷 이그레스도 담당하는 경우, 이그레스 설계의 외부 라우팅 도메인을 재사용합니다 | 공급자의 사용자 트래픽은 온프레미스 및 VPC 간 트래픽과 신뢰 경계가 다릅니다 |
| **경로 교환** | 사용자가 접근해야 하는 애플리케이션 프리픽스만 광고하고(허브가 지원하는 경우 요약, Cloud WAN 라우팅 정책), 공급자의 소스 NAT 범위를 학습합니다. 공급자가 인터넷 이그레스 경로이기도 한 경우에만 공급자의 기본 경로를 수락합니다 | 사용자 액세스를 위해 수락된 기본 경로는 인터넷 바운드 및 일치하지 않는 동서 트래픽을 공급자로 전달합니다 |
| **소스 ID** | 보안 그룹, 네트워크 ACL, 호스트 방화벽, 허용 목록에서 공급자의 소스 NAT 범위를 허용합니다 | 트래픽은 공급자의 주소에서 도달하므로, 사용자별 귀속 정보는 공급자의 로그에 있습니다 |
| **복원력 및 모니터링** | 동일 경로에는 ECMP를, 액티브/스탠바이에는 BGP 기본 설정을 사용하여 공급자 PoP(Point of Presence)별로 터널을 분리합니다. [`TunnelState`](../observability/service-monitoring.md#site-to-site-vpn)에 알람을 설정하고 공급자의 BGP 뷰에서 광고를 확인합니다 | 공급자 위치가 경로를 철회할 때, 다음 경로에 올바른 경로와 용량이 있는 경우에만 사용자가 해당 경로로 이동합니다 |
| **용량 및 비용** | 터널당 처리량 및 어태치먼트당 경로 할당량([Site-to-Site VPN](https://docs.aws.amazon.com/vpn/latest/s2svpn/vpn-limits.html), [Transit Gateway](https://docs.aws.amazon.com/vpc/latest/tgw/transit-gateway-quotas.html), [Cloud WAN](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-quotas.html))에 맞게 크기를 조정하고, 터널 및 어태치먼트 시간, 처리, 데이터 전송 비용을 계산합니다 | 터널은 이 설계의 처리량 및 경로 확장 한계이며, 직접 운영해야 합니다 |

공급자가 해당 리전의 SSE connect에서 일반 공급 상태가 되면 SSE connect로의 전환을 계획하십시오. 라우팅 도메인과 프리픽스 계획은 그대로 유지되며, 터널 또는 커넥터는 제거됩니다.

## 각 서비스를 사용해야 하는 경우 {#when-to-use-each-service}

**파트너 SSE 솔루션**이 적합한 경우:

* 조직이 이미 SSE 공급자를 통해 사용자와 지사 트래픽을 라우팅하고 있는 경우
* 프라이빗, SaaS, 인터넷 액세스에 대한 단일 정책 지점을 공급자가 적용하도록 하려는 경우

공급자가 인력 액세스에 대해 일반 공급(GA) 상태이고, 애플리케이션이 Transit Gateway 또는 Cloud WAN을 통해 연결되는 경우에는 Amazon VPC SSE 연결을 통해 연결하세요. 공급자가 프리뷰 상태이거나, SSE 연결이 해당 공급자 또는 리전을 아직 지원하지 않는 경우에는 자체 구축 터널 또는 커넥터를 사용하세요.

파트너 SSE 솔루션이 **적합하지 않은** 경우는 조직이 SSE 공급자를 통해 사용자 트래픽을 라우팅하지 않는 경우(Verified Access 사용) 또는 사용자가 VPC 내부에서 라우팅 가능한 IP 주소가 필요한 경우(Client VPN 사용)입니다.

**AWS Verified Access**가 적합한 경우:

* 조직이 아직 SSE 공급자를 통해 사용자 트래픽을 라우팅하지 않는 경우
* 사용자가 웹 애플리케이션(HTTP/HTTPS) 또는 TCP/SSH/RDP 서비스에 액세스해야 하는 경우
* 지속적인 네트워크 연결에 대한 주기적 재평가 방식 대신, 요청별 인가(모든 요청마다 ID, 디바이스 상태, 요청 컨텍스트를 평가)를 원하는 경우
* VPN 클라이언트 배포 및 유지 관리를 없애고자 하는 경우

**AWS Client VPN**이 적합한 경우:

* 애플리케이션이 완전한 네트워크 계층 IP 연결성(애플리케이션 수준 액세스가 아닌)을 요구하는 경우
* 사용자가 특정 애플리케이션이 아닌 광범위한 네트워크 대역에 액세스해야 하는 경우
* 레거시 프로토콜 또는 워크플로우가 사용자의 VPC 내 라우팅 가능한 IP를 필요로 하는 경우
* 조직에 아직 마이그레이션되지 않은 VPN 기반 워크플로우가 확립되어 있는 경우

AWS Client VPN은 애플리케이션 액세스를 위한 **장기적인 해결책이 아닙니다**. 새로운 애플리케이션의 경우 제로 트러스트 애플리케이션 액세스로 시작하고, 실제 네트워크 계층이 필요한 경우에만 Client VPN을 사용하세요.

## 문서 {#documentation}

<div class="grid cards" markdown>

*   :material-file-document: **AWS Client VPN 문서**

    ---

    엔드포인트, 인증 방법, 권한 부여 규칙, 분할 터널 구성을 다루는 전체 서비스 문서입니다.

    [:octicons-arrow-right-24: 문서](https://docs.aws.amazon.com/vpn/latest/clientvpn-user/what-is.html)

*   :material-file-document-outline: **AWS Verified Access 문서**

    ---

    엔드포인트, Cedar 정책, ID 및 디바이스 신뢰 공급자, 지원되는 애플리케이션 유형을 다루는 전체 서비스 문서입니다.

    [:octicons-arrow-right-24: 문서](https://docs.aws.amazon.com/verified-access/latest/ug/what-is-verified-access.html)

*   :material-post: **AWS Client VPN과 Verified Access 상호 운용성 패턴**

    ---

    전환 기간 동안 Client VPN과 Verified Access를 함께 운영하기 위한 네 가지 마이그레이션 및 상호 운용성 패턴입니다.

    [:octicons-arrow-right-24: 블로그 게시물](https://aws.amazon.com/blogs/networking-and-content-delivery/aws-client-vpn-and-aws-verified-access-migration-and-interoperability-patterns/)

*   :material-currency-usd: **AWS Verified Access 요금**

    ---

    Verified Access 엔드포인트에 대한 애플리케이션 시간당 요금 및 GB당 데이터 처리 요금입니다.

    [:octicons-arrow-right-24: 요금](https://aws.amazon.com/verified-access/pricing/)

*   :material-file-document-multiple: **Amazon VPC SSE Connect 문서**

    ---

    공급자와의 SSE Connect 피어링, 계정 연결, 라우팅, 모니터링, 할당량을 다루는 문서로, Transit Gateway 및 Cloud WAN 어태치먼트 페이지를 포함합니다.

    [:octicons-arrow-right-24: 사용 설명서](https://docs.aws.amazon.com/network-manager/latest/sse-connect/what-is-sse-connect.html) / [어태치먼트 및 라우팅](https://docs.aws.amazon.com/network-manager/latest/sse-connect/sse-connect-attachments-routing.html) / [Transit Gateway 어태치먼트](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-sse-connect.html) / [Cloud WAN 어태치먼트](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-sse-attachment.html)

</div>

## 관련 페이지 {#related-pages}

**다른 연결 주제와의 관계:**

* **[인터넷 연결](internet.md#external-security-provider-egress)**: SSE 공급자에 대한 자체 구축 연결은 외부 보안 공급자 이그레스 설계를 반영하며, SSE 연결 어태치먼트는 공급자의 기본 경로를 네트워크로 가져옵니다. 따라서 사용자 액세스와 동일한 공급자를 통한 인터넷 이그레스는 함께 설계됩니다.
* **[하이브리드 및 멀티 클라우드 연결](hybrid-multicloud.md)**: 하이브리드 연결은 온프레미스와 AWS 간의 인프라 수준 경로를 제공합니다. 원격 액세스는 애플리케이션에 대한 사용자 수준 경로를 제공합니다. 두 가지는 독립적입니다. Client VPN, Verified Access, 파트너 SSE 솔루션은 하이브리드 연결 없이도 작동합니다.

**보안 주제와의 관계:**

* **[네트워크 세분화](../security/segmentation.md)**: Verified Access 인증 정책과 SSE 공급자 정책은 애플리케이션 경계에서 ID 기반 세분화를 제공합니다. Client VPN 인증 규칙은 VPN 사용자에 대한 네트워크 수준 세분화를 제공합니다.
