# 하이브리드 및 멀티 클라우드 연결 {#hybrid-and-multi-cloud-connectivity}

!!! info "사전 요구 사항"
    이 섹션은 [Amazon VPC](../foundation/vpc.md), [CIDR 계획](../foundation/cidr.md), [AWS Organizations](../foundation/organizations.md), 그리고 [AWS 내부 연결](within-aws.md) 서비스(특히 AWS Transit Gateway 및 AWS Cloud WAN)에 대한 이해를 전제로 합니다. AWS 네트워킹 기초가 처음이라면 해당 주제를 먼저 검토하세요.

AWS를 외부 네트워크에 연결하는 것은 두 가지 별개의 과제를 포함하며, 단일 서비스만으로 해결되는 경우는 거의 없습니다. **하이브리드 연결**은 프라이빗 회선, 암호화된 VPN, 또는 SD-WAN 오버레이를 통해 온프레미스 데이터 센터와 지사를 AWS에 연결합니다. **멀티 클라우드 연결**은 여러 공급자에 걸친 워크로드를 위해 AWS를 다른 퍼블릭 클라우드와 연결합니다.

![하이브리드 및 멀티 클라우드 개요: 하이브리드 연결(Direct Connect, AWS Interconnect - 라스트 마일, Site-to-Site VPN, SD-WAN), 멀티 클라우드 연결(AWS Interconnect - 멀티클라우드, 파트너 기반), 클라이언트 통신(Client VPN, Verified Access)의 세 가지 영역을 보여줌](../assets/connectivity/hybrid-overview.png)
/// caption
하이브리드 및 멀티 클라우드 개요 — [Drawio 소스](../assets/connectivity/hybrid-overview.drawio)
///

온프레미스 연결의 경우, [AWS Direct Connect](https://aws.amazon.com/directconnect/)는 전용 회선을 통해 프라이빗하고 예측 가능한 대역폭을 제공하며, 대부분의 프로덕션 하이브리드 배포의 기반이 됩니다. 네트워크 공급자가 지원하는 경우, [AWS Interconnect - 라스트 마일](https://aws.amazon.com/interconnect/lastmile/)은 해당 프라이빗 경로를 하나의 관리형 복원력 있는 연결로 프로비저닝합니다. [AWS Site-to-Site VPN](https://aws.amazon.com/vpn/site-to-site-vpn/)은 인터넷을 통한 암호화 연결을 제공하며, 프라이빗 회선이 필요하지 않거나 레이어 3 암호화를 위해 Direct Connect를 보완하는 용도로 유용합니다. **SD-WAN 통합**은 Transit Gateway Connect 또는 AWS Cloud WAN Connect 어태치먼트를 사용하여 서드파티 SD-WAN 오버레이를 AWS 네트워크 플레인에 통합합니다.

멀티 클라우드의 경우, 먼저 애플리케이션 및 데이터 배치를 통해 불필요한 클라우드 간 트래픽 이동을 줄이세요. 반드시 경계를 넘어야 하는 트래픽에는 [AWS Interconnect](https://docs.aws.amazon.com/interconnect/latest/userguide/what-is-interconnect.html)가 권장 옵션입니다. 이는 코로케이션에서의 크로스 커넥트, 파트너 조율, 또는 수동 라우터 구성 없이 AWS VPC와 다른 클라우드 공급자 네트워크 간에 직접적인 프라이빗 연결을 생성하는 관리형 서비스입니다. 기존 대안(파트너 기반 Direct Connect 크로스 커넥트 또는 클라우드 간 Site-to-Site VPN)은 AWS Interconnect가 아직 다른 클라우드를 지원하지 않는 경우에도 유효하지만, 운영 오버헤드가 더 큽니다. 리전 쌍 간격만의 문제라면 일반적으로 각 클라우드 내부에서 확장하는 방식으로 해결하는 것이 낫습니다.

대부분의 조직은 이러한 서비스를 동시에 두 개 이상 사용합니다. 목표는 각 서비스가 가장 큰 가치를 제공하는 곳에 활용하는 것입니다. 이러한 서비스를 결합한 권장 아키텍처는 이 페이지 하단의 [하이브리드 및 멀티 클라우드 스택 구축](#building-your-hybrid-and-multi-cloud-stack)을 참조하세요.

## AWS Direct Connect를 통한 온프레미스 프라이빗 연결 {#private-on-premises-connectivity-with-aws-direct-connect}

[AWS Direct Connect](https://docs.aws.amazon.com/directconnect/latest/UserGuide/Welcome.html)는 온프레미스 네트워크와 AWS 간에 프라이빗 전용 네트워크 연결을 제공합니다. 트래픽은 Direct Connect 위치에 프로비저닝된 물리적 회선을 통해 흐르며 공용 인터넷을 완전히 우회하므로, 대역폭이 예측 가능하고 지연 시간이 일정하며 AWS에서의 데이터 전송 비용이 인터넷보다 저렴합니다. Direct Connect는 대부분의 프로덕션 하이브리드 배포의 기반이며, 하이브리드 트래픽을 종료하는 모든 AWS 네트워크 서비스(가상 프라이빗 게이트웨이, Transit Gateway, AWS Cloud WAN)와 통합됩니다.

**주요 기능**:

<div class="grid cards" markdown>

*   :material-fiber: **전용 연결 및 호스팅 연결**

    ---

    1 Gbps, 10 Gbps, 100 Gbps의 전용 연결은 Direct Connect 위치에서 AWS로부터 직접 제공됩니다. 더 낮은 속도(50 Mbps~25 Gbps)의 호스팅 연결은 해당 위치에 이미 용량을 프로비저닝한 Direct Connect 파트너를 통해 제공됩니다.

*   :material-lan: **가상 인터페이스(VIF)**

    ---

    단일 물리적 연결이 VLAN 태그가 지정된 여러 가상 인터페이스를 전달합니다. **프라이빗 VIF**는 VPC 리소스에 연결됩니다(가상 프라이빗 게이트웨이 또는 Direct Connect 게이트웨이를 통해). **Transit VIF**는 Transit Gateway 또는 AWS Cloud WAN 코어 네트워크에 연결됩니다(Direct Connect 게이트웨이를 통해). **퍼블릭 VIF**는 프라이빗 링크를 통해 AWS 퍼블릭 서비스 엔드포인트에 연결됩니다.

*   :material-router-network: **Direct Connect 게이트웨이**

    ---

    전 세계에 분산된 BGP 경로 리플렉터입니다. 단일 Direct Connect 게이트웨이는 모든 AWS 리전(중국 제외)에 걸쳐 가상 프라이빗 게이트웨이, Transit Gateway 또는 AWS Cloud WAN 코어 네트워크와 연결되므로, 여러 회선을 프로비저닝하지 않고도 하나의 물리적 연결로 여러 리전에 도달할 수 있습니다.

*   :material-transit-transfer: **SiteLink**

    ---

    AWS 리전을 거치지 않고 AWS 글로벌 백본을 통해 두 Direct Connect 위치 간에 트래픽을 라우팅합니다. 해당 경로가 WAN보다 짧거나 안정적인 경우, AWS 네트워크를 통해 온프레미스 사이트 간을 연결하는 데 유용합니다.

*   :material-shield-check: **MACsec 암호화**

    ---

    IEEE 802.1AE MACsec은 지원되는 10 Gbps 및 100 Gbps 연결에서 라우터와 AWS Direct Connect 라우터 간의 레이어 2 트래픽을 암호화합니다. 컴플라이언스 요건상 전용 회선 자체에 링크 계층 암호화가 필요한 경우에 유용합니다.

*   :material-ip-network: **듀얼 스택 지원**

    ---

    프라이빗, Transit, 퍼블릭 VIF 모두 IPv4 및 IPv6 BGP 세션을 지원합니다. 듀얼 스택은 VIF별로 구성되므로 동일한 물리적 연결에서 IPv4와 IPv6를 함께 운영할 수 있습니다.

</div>

### AWS Direct Connect 모범 사례 {#aws-direct-connect-best-practices}

#### 위치 및 디바이스 전반에 걸친 복원력 설계 {#design-resiliency-across-locations-and-devices}

네트워크가 견뎌야 할 장애 시나리오를 먼저 정의한 다음, 이를 충족하는 AWS Direct Connect 복원력 툴킷 모델과 물리적 경로를 선택하세요. 최대 복원력은 중요한 프로덕션 트래픽의 기본값이며, 남은 연결이 워크로드의 가용성 및 용량 요건을 충족하는 경우 높은 복원력도 합리적인 선택입니다. 워크로드가 해당 위치 손실을 허용할 수 있는 경우에만 단일 위치를 사용하세요.

| 결정 사항 | 권장 사항 | 이유 |
| --- | --- | --- |
| **위치 및 디바이스** | 독립적인 연결을 둘 이상의 Direct Connect 위치에 있는 별도의 AWS 디바이스에 배치하고, 온프레미스 라우터를 분리하여 종료하며, 하나의 공급자가 두 경로 모두에 영향을 줄 수 있는 경우 통신사 다양성을 추가하세요 | 한 위치 또는 한 디바이스의 연결은 동일한 장애를 공유합니다 |
| **링크 집계 그룹** | LAG를 복원력 측면에서 하나의 연결로 취급하고, 가용성을 위해 디바이스 및 위치 전반에 걸쳐 별도의 연결 또는 LAG를 사용하세요. 남은 멤버가 과부하되기 전에 LAG가 철회되도록 최소 링크 수를 설정하세요 | 모든 멤버는 동일한 Direct Connect 엔드포인트에서 종료되며, 기본 최솟값 0은 용량 보호 기능을 제공하지 않습니다. LAG는 대역폭을 추가하지만 디바이스 또는 위치 다양성은 제공하지 않습니다 |
| **감지 및 검증** | AWS는 자체 측에서 BFD를 활성화합니다. 온프레미스 라우터에서도 호환 가능한 BFD를 활성화하세요. BFD 없이는 경로 철회가 약 90초의 기본 [BGP 홀드 타이머](https://docs.aws.amazon.com/directconnect/latest/UserGuide/bgp-specific-settings.html)로 대체됩니다. 모든 멤버의 `ConnectionState`에 알람을 설정하고, 프로덕션 전 및 주요 라우팅 변경 후에 Direct Connect 장애 조치 테스트를 실행하세요 | 중복 경로는 장애가 감지되고, 경로가 수렴되며, 남은 경로가 트래픽을 전달할 때만 워크로드를 보호합니다 |

#### 네트워크 공급자가 지원하는 경우 AWS Interconnect - last mile 사용 {#use-aws-interconnect-last-mile-where-your-network-provider-supports-it}

[AWS Interconnect - last mile](https://docs.aws.amazon.com/interconnect/latest/userguide/getting-started-lastmile.html)은 Direct Connect 최대 복원력 설계를 하나의 관리형 연결로 제공합니다. AWS와 네트워크 공급자가 두 사이트에 걸쳐 4개의 연결을 프로비저닝하고, BGP 및 VLAN을 구성하며, Interconnect를 Direct Connect 게이트웨이에 직접 연결합니다. IPv4와 IPv6를 모두 지원합니다.

[지역 가용성 문서](https://docs.aws.amazon.com/interconnect/latest/userguide/region-availability.html)에 나열된 대로, 사이트가 이미 지원되는 공급자를 통해 해당 메트로에 연결되어 있는 경우 last mile을 사용하세요. 그 외의 경우에는 Direct Connect를 사용하세요.

설계의 세 가지 부분은 여전히 사용자의 책임입니다:

* **퍼스트 마일:** [SLA](https://aws.amazon.com/interconnect/sla/)는 경계 지점에서 종료되며 둘 이상의 가용 영역에 엔드포인트가 필요합니다([단일 Interconnect를 복원력 단위로 취급](#treat-a-single-interconnect-as-the-resilient-unit) 참조). MACsec은 AWS와 공급자 디바이스 간에서만 실행되므로, 사이트에서 공급자 네트워크로의 경로 다양성과 암호화를 계획하세요.
* **리전 도달 범위:** 가상 프라이빗 게이트웨이와 Transit Gateway는 로컬 리전의 Interconnect에만 연결됩니다. AWS Cloud WAN은 모든 Core Network Edge에서 연결할 수 있습니다.
* **비용:** AWS는 대역폭 및 메트로와 Direct Connect 게이트웨이에 연결된 가장 먼 AWS 리전에 따라 설정된 [요금 계층](https://aws.amazon.com/interconnect/lastmile/pricing/)에 따라 시간당 요금을 부과하며, GB당 요금은 없습니다. 공급자는 서비스 요금을 별도로 청구합니다.

***핵심 인사이트:*** *Last mile은 관리형 서비스로서 최대 복원력의 AWS 측을 제공합니다. 공급자까지의 퍼스트 마일은 여전히 사용자가 설계해야 합니다.*

#### 장애 상태를 기준으로 용량 산정 {#size-capacity-for-the-failure-state}

연결 크기를 선택하기 전에 워크로드 수요를 처리량으로 환산하세요. 영구 용량이 처리해야 하는 반복 트래픽과 임시 용량이나 마이그레이션 도구가 정당화될 수 있는 일회성 대량 전송을 구분하세요. 하나의 대형 포트보다는 ECMP를 사용하는 여러 개의 독립적이고 동일한 용량의 연결을 선호하세요. 단일 포트는 하나의 용량 장애 지점으로 남으며, 불균등한 ECMP 경로는 더 작은 연결에 과부하를 줄 수 있습니다. ECMP 경로 전반에 걸쳐 동일한 BGP 속성으로 동일한 프리픽스를 광고하세요.

모든 경로가 사용 가능한 정상 상태의 사용률이 아닌, 설계가 견뎌야 하는 연결 또는 위치를 제거한 후의 네트워크를 기준으로 크기를 산정하세요. 두 개의 독립적인 장애를 포함해야 하는 경우, 남은 경로가 피크 트래픽을 처리할 수 있을 때까지 독립적인 디바이스, 연결 또는 위치를 추가하세요. 하나의 LAG 내의 추가 멤버는 공유 엔드포인트 손실에 대한 보호를 제공하지 않습니다.

고정된 포트 속도 비율이 아닌, 필요한 장애 후 예상 사용률을 기준으로 [모니터링](../observability/service-monitoring.md) 경고 및 조치 임계값을 설정하세요. 공급자, 포트, 위치 납기 시간을 충족할 수 있도록 충분히 일찍 트래픽 증가를 검토하세요. 선호하는 시설에서 필요한 포트 용량을 제공할 수 없는 경우, 공급자 관리형 이더넷 또는 파장 서비스를 통해 다른 Direct Connect 위치에서 연결을 확장할 수 있습니다.

#### 트래픽 프로파일 및 연결 유형에 따른 요금 청구 방식 선택 {#choose-the-billing-mode-by-traffic-profile-and-connection-type}

Direct Connect에는 두 가지 요금 청구 방식이 있으며, 각 기가바이트의 비용이 달라지므로 요금 청구 방식은 설계 입력값입니다. 예상 트래픽과 연결이 전용인지 호스팅인지에 따라 연결별로 선택하세요. 현재 요금 및 정액제에 포함된 내용은 [Direct Connect 요금](https://aws.amazon.com/directconnect/pricing/) 및 [정액제 요금 가이드](https://docs.aws.amazon.com/directconnect/latest/PricingGuide/pricing-flat-rate.html)를 참조하세요.

| 항목 | 종량제 | 정액제 |
| --- | --- | --- |
| **청구 항목** | 포트 시간 + 데이터 전송 아웃 | 연결 대역폭 및 요금 계층에 따라 설정된 고정 시간당 요금, 해당 계층이 적용되는 리전의 데이터 전송 아웃 포함 |
| **연결 유형** | 전용 및 호스팅 연결. 호스팅 연결의 유일한 옵션 | 전용 연결만 해당. 파트너가 프로비저닝한 호스팅 연결은 해당 없음 |
| **설정 범위** | 연결별로 설정하지만, 한 Direct Connect 위치의 한 계정에 있는 모든 연결은 동일한 방식을 사용해야 함 | 종량제와 동일. 연결을 다시 전환할 수 있으며, 롤링 기간 내 연결당 방식 변경 횟수 제한 있음 |
| **적합한 경우** | 포트 시간이 지배적인 낮거나 불규칙한 전송량 | 요금 계층이 적용되는 리전에서의 지속적이고 높은 전송량으로, 예측 가능한 월별 비용이 GB당 요금보다 유리한 경우 |
| **주의 사항** | 데이터 전송 아웃은 워크로드에 따라 증가 | 선택한 계층 외부 리전의 데이터 전송 아웃은 표준 요금으로 청구되므로, Direct Connect 게이트웨이, Transit Gateway 또는 Cloud WAN 코어 네트워크를 통해 도달하는 리전을 포함하여 데이터를 전송하는 모든 리전을 계층이 포함해야 함. Direct Connect SiteLink 전송은 어떤 계층에도 포함되지 않음 |

정액제 요금은 포트 쌍을 기반으로 합니다. 동일한 포트 속도와 요금 계층을 가진 서로 다른 디바이스의 전용 포트 두 개가 동일하거나 다른 위치에서 복원력 그룹에 배치됩니다. 두 번째 포트가 포함되며, 이 쌍은 기본적으로 디바이스 또는 위치 중복성을 제공하여 [위치 및 디바이스 전반에 걸친 복원력 설계](#design-resiliency-across-locations-and-devices)의 최대 복원력 설계를 지원합니다. 포트 쌍의 유효 대역폭은 두 포트의 합이 아닌 단일 연결의 용량이므로, [장애 상태를 기준으로 용량 산정](#size-capacity-for-the-failure-state)에 설명된 대로 장애 상태를 기준으로 쌍의 크기를 산정하세요. VPN과 같이 다른 방법으로 중복성을 제공하는 경우 단일 연결에서도 정액제 요금을 사용할 수 있지만, 동일한 대역폭 및 계층의 포트 쌍과 비용이 동일하므로 절감 없이 두 번째 포트를 포기하게 됩니다.

선택하려면 월별 데이터 전송 아웃을 고정 시간당 비용과 비교하고, 계층이 연결을 통해 데이터를 전송하는 모든 리전을 포함하는지 확인하며, 연결이 전용이고 해당 위치의 동일 계정에 있는 다른 연결이 동일한 방식으로 전환 가능한지 확인하세요. 연결당 방식 변경 횟수가 제한되어 있음을 염두에 두고 트래픽이 변경될 때 재평가하세요. 비용이 비슷하다면 포트 쌍 복원력과 예측 가능한 청구서가 정액제에 유리하고, 낮은 볼륨이나 다양한 소스 리전은 종량제에 유리합니다.

***핵심 인사이트:*** *종량제는 낮거나 불규칙한 볼륨에 적합하며 호스팅 연결의 유일한 옵션입니다. 정액제는 전용 연결의 지속적인 전송에 적합하며 포트 쌍 복원력이 포함됩니다.*

#### 라우팅 도메인에 맞게 Direct Connect 게이트웨이 정렬 {#align-direct-connect-gateways-with-routing-domains}

Direct Connect 게이트웨이는 데이터 경로 외부에 있는 전 세계에 분산된 BGP 경로 리플렉터 집합입니다. VIF가 리전별 게이트웨이나 리전별 VIF를 생성하지 않고도 리전 전반에 걸쳐 연결된 가상 프라이빗 게이트웨이, Transit Gateway 또는 AWS Cloud WAN 코어 네트워크에 도달할 수 있게 합니다. 따라서 여러 게이트웨이는 가용성 메커니즘이 아닙니다.

연결이 라우팅 소유권과 프리픽스 정책을 공유하고, 결합된 VIF 할당 및 어태치먼트 수가 게이트웨이의 현재 [프리픽스 할당](https://docs.aws.amazon.com/directconnect/latest/UserGuide/prefix-controls.html) 및 [어태치먼트 할당량](https://docs.aws.amazon.com/directconnect/latest/UserGuide/limits.html) 범위에 맞는 경우 하나의 Direct Connect 게이트웨이를 사용하세요. 연결된 모든 VIF는 게이트웨이의 공유 프리픽스 풀의 일부를 소비합니다. 소유권, 프리픽스 정책 또는 용량 범위 중 하나라도 독립적인 경계가 필요한 경우 게이트웨이를 분리하세요.

#### 각 워크로드에 적합한 VIF 유형 선택 {#choose-the-right-vif-type-for-each-workload}

Direct Connect는 각각 다른 사용 사례에 적합한 세 가지 VIF 유형을 제공합니다. 모든 곳에 하나의 유형을 기본으로 사용하는 것보다 워크로드별로 올바른 유형을 선택하는 것이 더 중요합니다:

* **Transit VIF**는 온프레미스 연결을 AWS 네트워크 전반으로 확장하는 기본 선택입니다. Direct Connect 게이트웨이를 통해 Transit Gateway 또는 AWS Cloud WAN 코어 네트워크에서 종료되는 단일 Transit VIF는 허브가 라우팅하는 모든 VPC에 도달하며, VIF 수를 줄이고 라우팅을 중앙 집중화합니다.
* **특정 VPC에 대한 프라이빗 VIF**는 전용 경로가 정당화되는 워크로드에 적합합니다. 허브의 데이터 처리 오버헤드를 피하고 싶은 지속적인 고처리량 데이터 전송이나 지연 시간에 민감한 트래픽, 또는 워크로드가 어태치 포인트를 공유할 수 없는 컴플라이언스 사례가 해당됩니다.
* **퍼블릭 VIF**는 Direct Connect 경로를 통해 AWS 퍼블릭 서비스 엔드포인트(예: Amazon S3 또는 Amazon DynamoDB)를 직접 사용하는 경우에 적합합니다.

대부분의 프로덕션 환경은 세 가지를 모두 운영합니다. 하나 이상의 Transit VIF를 백본으로, 소수의 까다로운 워크로드에 프라이빗 VIF를, AWS 퍼블릭 엔드포인트 트래픽이 상당한 경우(S3가 가장 일반적인 사용 사례) 퍼블릭 VIF를 사용합니다.

#### 여러 Direct Connect 경로에서 트래픽 엔지니어링을 위한 BGP 속성 사용 {#use-bgp-attributes-for-traffic-engineering-across-multiple-direct-connect-paths}

여러 Direct Connect 연결이 있는 경우 BGP 속성과 커뮤니티를 사용하여 트래픽 흐름을 제어할 수 있습니다. AWS에 광고하는 경로에 설정하며, 적용 가능한 속성은 VIF 유형에 따라 다릅니다:

| 속성 | VIF 유형 |
| --- | --- |
| **Local Preference 커뮤니티** (`7224:7300` 높음, `7224:7200` 중간, `7224:7100` 낮음) — AWS가 각 반환 경로에 부여하는 우선순위 | 프라이빗, Transit |
| **MED** — AS_PATH 동점을 해소하지만, AWS는 이에 의존하지 않도록 권고 | 프라이빗, Transit |
| **범위 커뮤니티** (`7224:9100` 로컬 리전, `7224:9200` 대륙, `7224:9300` 글로벌) — 어떤 경로가 우선하는지가 아닌 AWS가 프리픽스를 전파하는 범위 | 퍼블릭 |
| **AS_PATH 프리펜딩** — 길수록 선호도가 낮지만, 프라이빗 ASN을 사용하는 퍼블릭 VIF에서는 제거됨 | 모두 |
| **최장 프리픽스 매칭** — 위의 모든 것을 재정의 | 모두 |

트래픽 엔지니어링은 주로 온프레미스에서 수행됩니다. VIF나 Direct Connect 게이트웨이에는 구성 가능한 BGP 정책 설정이 없습니다.

AWS Cloud WAN 배포의 경우, Cloud WAN [라우팅 정책](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-routing-policies.html)이 AWS 측 제어 지점을 추가합니다. Direct Connect 게이트웨이 어태치먼트 경로를 필터링 및 요약하고, 온프레미스에서 수신하고 광고하는 경로에 BGP 속성을 설정하며, 온프레미스에서 설정한 커뮤니티를 매칭할 수 있습니다. 커뮤니티를 매칭하려면 다음 [제한 사항](https://docs.aws.amazon.com/directconnect/latest/UserGuide/direct-connect-cloud-wan.html#bgp-community-support-cloudwan)을 염두에 두세요:

* 자체 ASN으로 경로에 태그를 지정하세요. 위 표의 `7224:*` 커뮤니티는 Direct Connect에서 소비되며 Cloud WAN에 도달하지 않습니다.
* 두 위치가 동일한 프리픽스를 광고하는 경우, 최적 경로의 커뮤니티만 Cloud WAN에 도달합니다.
* 요약된 경로는 커뮤니티 없이 온프레미스로 돌아가므로, 태그를 매칭하는 온프레미스 정책이 매칭을 중단합니다.

VIF에서 [BGP 경로를 확인](https://docs.aws.amazon.com/directconnect/latest/UserGuide/bgp-route-visibility.html)하여 AWS 측에서 결과를 검증하세요. 수락된 경로에는 AWS가 각 프리픽스와 함께 실제로 수신한 커뮤니티가 표시됩니다.

#### 가동 전 프리픽스 용량 계획 { #monitor-bgp-and-vif-metrics-and-verify-the-routes-themselves }

프리픽스 용량을 마이그레이션 후 추가하는 알람이 아닌 설계의 일부로 취급하세요:

| 단계 | 실천 사항 |
| --- | --- |
| **요약** | 주소 계획이 허용하는 경우 모든 서브넷 대신 온프레미스에서 집계를 광고하세요. 연속적인 할당은 하이브리드 경로 전반에 걸쳐 BGP 및 라우팅 테이블 소비를 줄입니다 |
| **할당** | 각 프라이빗 또는 Transit VIF는 각 주소 패밀리에 대한 기본 인바운드 할당으로 시작하며 VIF별 상한이 있습니다. 전용 연결에서 해당 할당은 연결 풀을 소비하며, Direct Connect 게이트웨이에 연결된 경우 공유 게이트웨이 풀도 소비합니다. 각 중복 VIF는 동일한 경로를 광고하더라도 자체 할당을 소비합니다. 현재 값은 [Direct Connect 할당량](https://docs.aws.amazon.com/directconnect/latest/UserGuide/limits.html)에서 확인하세요 |
| **AWS 어태치먼트 매칭** | Transit Gateway 연결은 구성된 허용 프리픽스만 광고하며, 해당 목록에는 자체 할당량이 있습니다. [Cloud WAN 게이트웨이 어태치먼트](https://docs.aws.amazon.com/directconnect/latest/UserGuide/direct-connect-cloud-wan.html)에는 허용 프리픽스 목록이 없습니다. 광고된 경로 할당량 및 Cloud WAN 라우팅 정책에 따라 연결된 세그먼트의 프리픽스를 광고합니다 |
| **검증** | 가동 시 계획된, 할당된, 수락된, 광고된 프리픽스를 비교하세요. [BGP 경로 가시성](https://docs.aws.amazon.com/directconnect/latest/UserGuide/bgp-route-visibility.html)을 사용하여 경로를 검사하고, 사용량이 VIF 할당에 근접하면 [`VirtualInterfaceBgpPrefixesAccepted`](../observability/service-monitoring.md)에 알람을 설정하세요 |

기본 VIF 할당은 단편화된 경로 집합보다 작을 수 있으며, 할당보다 많은 프리픽스를 광고하면 BGP 세션이 중단됩니다. 할당량 증가는 VIF별 상한에 의해 제한되며 다운스트림 라우팅 테이블 한도를 높이지 않습니다. 먼저 요약하고, 남은 경로에 대한 용량을 할당하세요.

#### 처음부터 IPv6 계획 {#plan-ipv6-from-the-start}

모든 VIF 유형은 IPv6 BGP 세션을 지원합니다. 온프레미스 호스트가 현재 IPv4 전용이더라도 처음부터 각 VIF에서 IPv4와 함께 IPv6를 구성하세요. AWS 측은 듀얼 스택을 지원합니다. 어려운 부분은 온프레미스 롤아웃이며, AWS 측을 미리 준비해 두면 VIF 구성을 다시 열지 않고도 온프레미스 네트워크가 준비되었을 때 IPv6를 채택할 수 있습니다.

### AWS Direct Connect 사용 시기 {#when-to-use-aws-direct-connect}

워크로드 요건에 따라 경로를 선택하세요:

| 요건 | 권장 경로 | 이유 |
| --- | --- | --- |
| 공용 인터넷이 제공하는 것 이상의 예측 가능한 대역폭 또는 지연 시간 | **Direct Connect** | 전용 프라이빗 경로가 더 일관된 네트워크 성능을 제공합니다 |
| AWS에서의 지속적인 데이터 전송 아웃 | **Direct Connect** | 낮은 이그레스 요금이 연결 및 공급자 비용을 상쇄할 수 있습니다 |
| 컴플라이언스상 트래픽이 공용 인터넷을 피해야 하는 경우 | **Direct Connect** | 트래픽이 프라이빗 연결 경로에 유지됩니다 |
| 연결이 며칠 내에 가용해야 하는 경우 | **Site-to-Site VPN**, 또는 사이트가 이미 메트로의 지원되는 공급자에 연결된 경우 **AWS Interconnect - last mile** | Direct Connect는 공급자 조율 및 물리적 프로비저닝이 필요합니다. Interconnect - last mile은 AWS와 공급자가 이미 프로비저닝한 용량을 사용합니다 |
| 트래픽이 소량이거나 단기간인 경우 | **Site-to-Site VPN** | 전용 연결은 워크로드가 정당화하지 않는 비용과 프로비저닝 작업을 추가합니다 |

프로덕션 복원력을 위해 위치 전반에 걸쳐 독립적인 Direct Connect 연결을 사용하고, 하나의 통신사가 두 경로 모두에 영향을 줄 수 있는 경우 공급자 다양성을 추가하세요. Site-to-Site VPN은 빠른 시작 연결 또는 암호화 오버레이를 제공할 수 있지만, 복원력 있는 Direct Connect 연결을 대체하지는 않습니다.

### AWS Direct Connect와 다른 하이브리드 네트워킹 서비스 결합 {#combining-aws-direct-connect-with-other-hybrid-networking-services}

| 조합 | AWS Direct Connect 담당 | 다른 서비스 담당 |
| --- | --- | --- |
| **Direct Connect + Site-to-Site VPN** | AWS로의 프라이빗 경로 | MACsec을 사용할 수 없는 경우(예: 10 Gbps 미만 호스팅 연결 또는 레이어 3 암호화가 필요한 컴플라이언스 기준) Direct Connect 위에 IPsec 오버레이 |
| **Direct Connect + SD-WAN (TGW/Cloud WAN Connect를 통해)** | 온프레미스 SD-WAN 어플라이언스와 AWS 간의 기반 전송 | SD-WAN 솔루션이 제공하는 오버레이 |
| **Direct Connect + AWS Interconnect - last mile** | Interconnect - last mile이 적용되지 않는 사이트 및 메트로의 프라이빗 경로 | 지원되는 네트워크 공급자가 서비스하는 사이트의 관리형 프라이빗 경로. 둘 다 동일한 Direct Connect 게이트웨이에 연결 가능 |
| **Direct Connect + AWS Interconnect - multicloud** | 온프레미스 하이브리드 경로 | AWS와 다른 공급자 간의 클라우드 간 경로. 두 경로는 Direct Connect 게이트웨이를 공유할 수 있음 |
| **Direct Connect + Route 53 Global Resolver (Cloud WAN을 통해)** | 온프레미스 DNS 쿼리가 AWS Cloud WAN으로 들어오는 프라이빗 경로 | 리전별 인바운드 엔드포인트 없이 온프레미스 클라이언트를 위한 DNS 필터링이 포함된 애니캐스트 멀티 리전 DNS 확인. 리졸버가 Direct Connect 인터페이스의 리전에서 실행되지 않으면 쿼리가 가장 가까운 리전 대신 동일 대륙의 모든 리졸버 리전에 분산되므로, Direct Connect 인터페이스가 종료되는 리전에서 리졸버를 실행하세요. [DNS 아키텍처](../foundation/dns.md#global-resolver-for-clients-outside-vpcs) 참조 |
| **Direct Connect + Route 53 프라이빗 엔드포인트 상태 확인** | 상태 확인 소스 VPC에서 온프레미스 대상으로의 프라이빗 경로 | AWS와 온프레미스 엔드포인트 간 프라이빗 호스팅 영역 레코드의 상태 감지 및 DNS 장애 조치. 확인은 소스에서의 도달 가능성을 측정하므로, Direct Connect 장애 시 온프레미스 대상이 비정상으로 표시되어 여전히 도달 가능한 클라이언트가 장애 조치됩니다. [DNS 아키텍처](../foundation/dns.md#use-private-endpoint-health-checks-for-dns-failover-of-private-and-hybrid-endpoints) 참조 |

### 문서 {#documentation}

<div class="grid cards" markdown>

*   :material-file-document: **AWS Direct Connect 문서**

    ---

    연결, 가상 인터페이스, Direct Connect 게이트웨이, SiteLink, MACsec을 다루는 전체 서비스 문서입니다.

    [:octicons-arrow-right-24: 문서](https://docs.aws.amazon.com/directconnect/latest/UserGuide/Welcome.html)

*   :material-file-document: **AWS Interconnect - last mile 문서**

    ---

    지원되는 네트워크 공급자를 통한 관리형 온프레미스 연결: 사전 요건, 어태치 포인트, 네트워크 계획 선택 사항입니다.

    [:octicons-arrow-right-24: 문서](https://docs.aws.amazon.com/interconnect/latest/userguide/getting-started-lastmile.html)

*   :material-file-document-outline: **복원력 툴킷**

    ---

    AWS의 권장 복원력 모델(개발, 높음, 최대) 및 이를 구현하기 위한 가이드 워크플로입니다.

    [:octicons-arrow-right-24: 문서](https://docs.aws.amazon.com/directconnect/latest/UserGuide/resilency_toolkit.html)

*   :material-post: **AWS Direct Connect 블로그 게시물**

    ---

    AWS 네트워킹 및 콘텐츠 전송 블로그의 아키텍처 안내, 기능 발표, 구현 가이드입니다.

    [:octicons-arrow-right-24: 블로그 게시물](https://aws.amazon.com/blogs/networking-and-content-delivery/category/networking-content-delivery/aws-direct-connect/)

*   :material-currency-usd: **AWS Direct Connect 요금**

    ---

    전용 및 호스팅 연결에 대한 종량제 포트 시간 요금과 일반적으로 인터넷 이그레스보다 낮은 데이터 전송 아웃 요금, 그리고 전용 연결을 위한 정액제 모델입니다.

    [:octicons-arrow-right-24: 요금](https://aws.amazon.com/directconnect/pricing/)

*   :material-currency-usd: **AWS Interconnect - last mile 요금**

    ---

    프로비저닝된 대역폭과 메트로 및 연결된 가장 먼 AWS 리전을 기반으로 한 요금 계층에 따라 설정된 시간당 요금이며, GB당 데이터 전송 요금은 없습니다. 공급자는 서비스 요금을 별도로 청구합니다.

    [:octicons-arrow-right-24: 요금](https://aws.amazon.com/interconnect/lastmile/pricing/)

</div>

## AWS Site-to-Site VPN을 통한 암호화된 온프레미스 연결 {#encrypted-on-premises-connectivity-with-aws-site-to-site-vpn}

[AWS Site-to-Site VPN](https://docs.aws.amazon.com/vpn/latest/s2svpn/VPC_VPN.html)은 공용 인터넷을 통해 온프레미스 네트워크와 AWS 간에 암호화된 IPsec 연결을 제공합니다. 각 VPN 연결은 이중화를 위해 별도의 AWS 엔드포인트에서 종료되는 두 개의 IPsec 터널로 구성되며, 정적 라우팅과 BGP를 이용한 동적 라우팅을 모두 지원합니다. Site-to-Site VPN은 VPC에 연결된 가상 프라이빗 게이트웨이, Transit Gateway, 또는 AWS Cloud WAN 코어 네트워크에서 종료될 수 있습니다.

Site-to-Site VPN은 하이브리드 연결을 구축하는 가장 빠른 방법입니다. 프라이빗 회선이 필요하지 않은 사이트의 기본 경로로, 데이터 마이그레이션과 같이 단기간 연결이 필요한 경우에, 그리고 MACsec을 사용할 수 없고 레이어 3 암호화가 필요할 때 Direct Connect 위에 IPsec 오버레이로 일반적으로 사용됩니다.

**주요 기능**:

<div class="grid cards" markdown>

*   :material-shield-key: **연결당 두 개의 터널을 제공하는 IPsec 암호화**

    ---

    모든 VPN 연결은 별도의 가용 영역에 있는 엔드포인트에서 종료되는 두 개의 IPsec 터널을 제공합니다.

*   :material-speedometer: **표준 및 대용량 터널 대역폭**

    ---

    대용량 터널은 표준 터널보다 터널당 더 높은 처리량을 제공하므로, 고처리량 워크로드에서 복잡한 ECMP 본딩이 필요하지 않습니다. 현재 터널당 값은 [Site-to-Site VPN 할당량](https://docs.aws.amazon.com/vpn/latest/s2svpn/vpn-limits.html)을 참조하세요. 대용량 터널은 Transit Gateway VPN 및 AWS Cloud WAN VPN 어태치먼트에서 사용할 수 있습니다.

*   :material-office-building-marker: **다수의 원격 사이트를 위한 VPN Concentrator**

    ---

    다수의 저대역폭 VPN 연결을 단일 어태치먼트로 집계하는 Transit Gateway 어태치먼트입니다. Concentrator당 사이트 수, 사이트당 대역폭, Concentrator당 집계 대역폭을 기준으로 크기를 조정하세요. 현재 값은 [VPN Concentrator 어태치먼트](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-vpn-concentrator-attachments.html) 및 [Site-to-Site VPN 할당량](https://docs.aws.amazon.com/vpn/latest/s2svpn/vpn-limits.html)을 참조하세요. 이전에 AWS에서 여러 가상 Concentrator 어플라이언스를 관리해야 했던 수십 개의 지사(소매, 호스피탈리티, 의료)를 보유한 분산형 기업을 위해 설계되었습니다.

*   :material-rocket-launch: **Accelerated VPN**

    ---

    VPN 트래픽을 AWS Global Accelerator 및 AWS 엣지 네트워크를 통해 라우팅하여, AWS 리전에서 멀리 떨어진 고객의 지터를 줄이고 처리량을 향상시킵니다. Transit Gateway VPN 연결에서 사용할 수 있습니다.

*   :material-router: **Direct Connect를 통한 프라이빗 IP VPN**

    ---

    공용 인터넷 대신 Direct Connect 연결을 통해 도달 가능한 프라이빗 IP 주소에서 VPN을 종료합니다. 터널 엔드포인트를 인터넷에 노출하지 않고 Direct Connect 회선 위에 IPsec 암호화를 원할 때 유용합니다.

*   :material-network: **BGP를 이용한 동적 라우팅**

    ---

    각 터널의 BGP를 통해 온프레미스 라우터가 AWS 프리픽스를 동적으로 학습하고 온프레미스 프리픽스를 AWS에 광고할 수 있습니다. BGP를 실행하지 않는 디바이스에는 정적 라우팅이 지원되지만, 복잡하지 않은 토폴로지에는 BGP를 강력히 권장합니다.

*   :material-ip-network: **듀얼 스택 지원**

    ---

    VPN 연결은 터널 내부에서 IPv4 또는 IPv6 트래픽을 전달합니다. 듀얼 스택은 각 프로토콜에 대해 별도의 VPN 연결이 필요합니다.

</div>

### AWS Site-to-Site VPN 모범 사례 {#aws-site-to-site-vpn-best-practices}

#### 다양한 ISP 경로와 동적 라우팅을 사용하는 여러 VPN 연결 활용 {#use-multiple-vpn-connections-with-diverse-isp-paths-and-dynamic-routing}

모든 VPN 연결은 두 개의 IPsec 터널을 제공하지만, 두 터널 모두 동일한 연결 내의 AWS 엔드포인트에서 종료됩니다. 프로덕션 복원력을 위해 **두 개 이상의 VPN 연결**을 프로비저닝하고, 서로 다른 온프레미스 라우터에서 종료하며, 각 라우터가 **서로 다른 ISP**를 통해 AWS에 도달하도록 구성하여 단일 공급자 장애로 두 경로가 동시에 중단되지 않도록 하세요. 모든 터널에서 BGP를 사용하면 AWS가 경로를 자동으로 학습하고 장애 조치를 수행하며, 세션 상태를 통해 도달 가능성을 보고하고, BGP 속성으로 트래픽을 조정할 수 있습니다. 정적 라우팅은 이러한 기능을 모두 건너뛰므로 프로덕션 환경에 거의 적합하지 않습니다. 온프레미스 디바이스가 BGP를 지원하지 않는다면, 이를 우회하는 방법을 찾기보다 디바이스를 교체하는 것이 올바른 해결책입니다.

#### VPN을 가상 프라이빗 게이트웨이가 아닌 Transit Gateway 또는 AWS Cloud WAN에서 종료 {#terminate-vpn-on-transit-gateway-or-aws-cloud-wan-not-virtual-private-gateways}

가상 프라이빗 게이트웨이에 연결된 VPN은 정확히 하나의 VPC에만 도달합니다. Transit Gateway 또는 AWS Cloud WAN 코어 네트워크에 연결된 VPN은 허브가 라우팅하는 모든 VPC에 도달하며, 라우팅 테이블 또는 네트워크 정책을 통해 세분화가 적용됩니다. VPC가 두 개 이상인 환경에서는 Transit Gateway 또는 AWS Cloud WAN에서 VPN을 종료하세요.

이를 통해 표준 터널보다 터널당 더 많은 처리량을 제공하는 대용량 터널과 여러 VPN 어태치먼트에 걸친 ECMP도 활성화할 수 있으며, 이 두 기능은 가상 프라이빗 게이트웨이 VPN에서는 사용할 수 없습니다. Accelerated VPN도 Transit Gateway가 필요합니다. 현재 터널당 값은 [Site-to-Site VPN 할당량](https://docs.aws.amazon.com/vpn/latest/s2svpn/vpn-limits.html)을 참조하세요.

#### Site-to-Site VPN을 복원력이 아닌 Direct Connect의 성능 저하 백업으로 활용 {#use-site-to-site-vpn-as-a-degraded-capacity-backup-for-direct-connect-not-as-resiliency}

단일 고용량 Direct Connect 연결에 Site-to-Site VPN만을 장애 조치로 사용하는 것은 일반적인 설계이지만, 예측 가능한 방식으로 실패합니다. 살아남은 VPN 경로는 기본 경로 용량의 일부만 처리하며, 이를 트리거하는 장애는 종종 단일 Direct Connect 위치의 손실입니다. VPN은 비즈니스가 축소된 용량으로 운영될 수 있도록 유지하는 경로로 취급하세요. Direct Connect 수준의 복원력은 아닙니다. 중요한 워크로드의 경우, [위치 및 디바이스 간 복원력 설계](#design-resiliency-across-locations-and-devices)에 설명된 대로 먼저 두 번째 위치에 Direct Connect 연결을 추가하고, VPN은 추가적인 폴백으로 유지하세요. Direct Connect 경로와 다른 고객 라우터 및 인터넷 연결에서 VPN을 종료하여, 단일 디바이스 또는 통신사 장애로 두 경로가 모두 중단되지 않도록 하세요. VPN 백업은 축소된 용량을 허용하는 워크로드에 적합합니다.

VPN을 백업으로 사용할 때, 다음 결정 사항이 장애 시 작동 여부를 결정합니다.

* **BGP를 사용하여 Transit Gateway 또는 AWS Cloud WAN에서 백업을 종료하세요.** 동적 라우팅은 자동 장애 조치와 연결 간 ECMP를 제공합니다. 정적 라우팅은 둘 다 제공하지 않습니다. 가상 프라이빗 게이트웨이는 대용량 터널도 ECMP도 지원하지 않습니다([가상 프라이빗 게이트웨이가 아닌 Transit Gateway 또는 AWS Cloud WAN에서 VPN 종료](#terminate-vpn-on-transit-gateway-or-aws-cloud-wan-not-virtual-private-gateways) 참조).
* **장애 상태에 맞게 백업 크기를 조정하세요.** 제한 요소는 터널당 처리량으로, 표준 터널과 대용량 대역폭 터널 간에 차이가 있습니다([터널 옵션](https://docs.aws.amazon.com/vpn/latest/s2svpn/VPNTunnels.html) 및 [VPN 할당량](https://docs.aws.amazon.com/vpn/latest/s2svpn/vpn-limits.html) 참조). AWS 문서는 고용량 회선의 Direct Connect 백업을 대용량 터널의 설계 사용 사례로 나열합니다. ECMP를 사용하면 트래픽이 각 연결의 두 터널을 모두 사용하며, 그 이상이 필요하면 VPN 연결을 추가합니다. 터널 유지 관리는 한 번에 하나씩 터널을 중단시키며 백업이 트래픽을 처리 중일 때 발생할 수 있으므로, 터널 하나가 중단된 상태를 기준으로 크기를 조정하세요. [장애 상태에 맞는 용량 크기 조정](#size-capacity-for-the-failure-state)은 백업에도 적용됩니다. 백업이 처리해야 하는 최대 트래픽의 비율과 처리할 수 없을 때 제거하거나 제한할 워크로드를 결정하세요.
* **용량이 중요할 때는 대용량 터널을 선택하세요.** 가능한 경우 연결을 생성할 때 터널 대역폭을 설정하세요. 지원되는 리전에서는 기존 연결에서도 변경할 수 있습니다([VPN 연결 옵션 수정](https://docs.aws.amazon.com/vpn/latest/s2svpn/modify-vpn-connection-options.html)). 그 외의 경우 연결을 다시 생성해야 하며, 이는 터널을 초기화합니다.
* **대용량 터널 제약 사항을 파악하세요.** 연결의 두 터널은 동일한 대역폭 옵션을 사용해야 합니다. Accelerated VPN은 대용량 터널과 함께 지원되지 않습니다. 고객 게이트웨이에는 고정 IP 주소가 필요합니다. 대용량 터널은 가상 프라이빗 게이트웨이에서 사용할 수 없으며 모든 리전에서 사용 가능한 것도 아니므로, 설계 전에 가용성을 확인하세요.
* **두 경로 모두에서 동일한 프리픽스를 광고하세요.** 가장 구체적인 경로가 먼저 우선하며, 동일한 프리픽스 길이에 대해서만 허브의 [경로 평가 순서](https://docs.aws.amazon.com/vpc/latest/tgw/how-transit-gateways-work.html#tgw-route-evaluation-overview)가 적용됩니다. Transit Gateway에서는 Direct Connect 게이트웨이에서 전파된 경로가 VPN에서 전파된 경로보다 우선하므로, 두 경로가 동일한 프리픽스 길이를 광고할 때만 VPN이 백업으로 작동합니다. Direct Connect보다 더 구체적인 프리픽스를 광고하는 VPN은 Direct Connect가 정상인 동안에도 트래픽을 VPN으로 끌어당깁니다. AWS Cloud WAN에서는 로컬 기본 설정, AS 경로 길이, MED가 [어태치먼트 유형보다 먼저 비교](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-route-evaluation.html)되므로, VPN BGP 세션에서 AS 경로를 앞에 추가하는 등의 방법으로 VPN 광고를 덜 선호하도록 유지하고, 코어 네트워크의 라우팅 테이블에서 결과를 확인하세요. 라우터에서 기본 설정을 지정하여 온프레미스에서 오는 트래픽에도 동일한 규칙을 적용하세요. 듀얼 스택 설계는 IPv6 프리픽스에도 동일한 대칭이 필요합니다.
* **장애 조치 시 MTU 감소를 계획하세요.** 워크로드가 Direct Connect를 통해 점보 프레임을 사용하는 경우, VPN으로 장애 조치되는 트래픽은 표준 및 대용량 터널 모두에서 IPsec 오버헤드를 포함하여 1500바이트 MTU에 맞아야 합니다. 고객 게이트웨이에서 TCP MSS를 클램핑하고 경로 MTU 검색을 위한 ICMP가 차단되지 않도록 하세요. 그렇지 않으면 장애 조치 후 대용량 패킷이 삭제됩니다.
* **실제 부하로 장애 조치를 테스트하세요.** 살아남은 경로가 프로덕션 수준의 트래픽을 처리하는 상태에서 장애를 실행하고, BGP가 수렴하는지, 경로가 복구되는지, 애플리케이션이 복구 요구 사항을 충족하는지 확인하세요. 실제 부하를 처리한 적 없는 백업은 가정에 불과합니다.

VPN을 백업으로 사용하는 데는 비용 측면도 있습니다. VPN 연결은 연결 시간당 요금이 청구되며, 대용량 터널은 표준 터널과 별도로 가격이 책정되므로, 최대 트래픽의 상당 부분을 처리하도록 크기가 조정된 백업은 유휴 상태에서도 더 많은 비용이 발생합니다([Site-to-Site VPN 요금](https://aws.amazon.com/vpn/pricing/) 참조). 트래픽을 처리하는 동안 AWS에서의 데이터 전송 아웃은 [Direct Connect](https://aws.amazon.com/directconnect/pricing/) 요금 대신 인터넷 요금으로 청구됩니다. 결정하기 전에 포트 시간 및 공급자 회선을 포함한 두 번째 Direct Connect 연결과 총 비용을 비교하세요.

***핵심 인사이트:*** *Direct Connect의 VPN 백업은 축소된 용량으로 트래픽을 유지합니다. 장애 상태에 맞게 크기를 조정하고, 용량이 중요할 때는 Transit Gateway 또는 코어 네트워크에서 대용량 터널을 사용하며, 축소를 허용할 수 없는 트래픽에는 두 번째 Direct Connect 위치를 추가하세요.*

#### 사이트 프로필에 맞는 VPN 옵션 선택 {#match-the-vpn-option-to-the-site-profile}

표준 Site-to-Site VPN 연결은 대부분의 사이트에 적합합니다. 두 가지 프로필은 다른 옵션이 필요합니다.

* **다수의 저대역폭 사이트**: [VPN Concentrator](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-vpn-concentrator-attachments.html)는 다수의 사이트를 하나의 Transit Gateway 어태치먼트로 집계합니다. 이 없이는 각 사이트에 자체 연결과 어태치먼트가 필요하며, 둘 다 [시간당 요금](https://aws.amazon.com/vpn/pricing/)이 청구됩니다. AZ 이중화 엔드포인트에서 BGP 전용 라우팅을 실행하므로, 라우팅 정책과 보안 규칙이 모든 사이트에 일관되게 적용됩니다. Concentrator당 사이트 수와 사이트당 대역폭을 기준으로 크기를 조정하세요([현재 값](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-vpn-concentrator-attachments.html)): 사이트당 대역폭을 초과하는 사이트는 표준 연결을 사용해야 하며, 하나의 Concentrator를 초과하는 규모는 여러 Concentrator가 필요합니다. 소매 체인, 호텔, 의료 지사 또는 현장 사무소와 같이 이 프로필에 맞는 약 25개 사이트부터 고려하세요. 소수의 사이트에는 표준 연결을 사용하세요.
* **원거리 사이트**: [Accelerated VPN](https://docs.aws.amazon.com/vpn/latest/s2svpn/accelerated-vpn.html)은 공용 인터넷 대신 AWS Global Accelerator 엣지 네트워크를 통해 트래픽을 라우팅하여 지터를 줄이고 처리량을 향상시킵니다. 사이트가 리전과 다른 대륙에 있거나 그 사이의 인터넷 라우팅이 불안정할 때 가장 효과적입니다. 가속은 Transit Gateway에 연결된 연결에서만 사용할 수 있으며 생성 후에는 켜거나 끌 수 없으므로, 연결을 생성할 때 결정하세요. Direct Connect 퍼블릭 가상 인터페이스와 함께 사용할 수 없으며, 인증서 기반 인증을 사용하는 경우 고객 게이트웨이가 IKE 단편화를 지원해야 합니다.

#### 처음부터 IPv6 계획 수립 {#plan-ipv6-from-the-start}

Site-to-Site VPN 연결은 터널 내부에서 IPv4 또는 IPv6 트래픽을 전달하며, 둘 다는 아닙니다. 따라서 듀얼 스택은 각 프로토콜에 대해 별도의 연결이 필요합니다. 연결 및 어태치먼트 계획에서 이를 고려하세요. 기존 연결에서는 IPv6를 활성화할 수 없으며 교체만 가능하고, 가상 프라이빗 게이트웨이는 IPv6 트래픽을 전달하지 않으므로, 연결을 생성하기 전에 결정하세요.

#### IKEv2 터널에 포스트 양자 키 교환 추가 {#add-a-post-quantum-key-exchange-to-ikev2-tunnels}

오늘 기록된 트래픽은 양자 컴퓨터가 터널 키를 도출하는 Diffie-Hellman 교환을 깨뜨리면 나중에 복호화될 수 있습니다. 데이터가 수년간 기밀을 유지해야 하거나 정책상 포스트 양자 암호화가 필요한 경우, ML-KEM 방법만 허용하는 [추가 키 교환 라운드](https://docs.aws.amazon.com/vpn/latest/s2svpn/tunnel-configure.html)(RFC 9370)를 1단계와 2단계 모두에 추가하세요: 35(ML-KEM-512), 36(ML-KEM-768) 또는 37(ML-KEM-1024). 그러면 터널 키가 두 교환 모두에서 도출되므로, 기존 Diffie-Hellman 교환은 그대로 유지됩니다. 기존 그룹도 허용하는 라운드는 그 중 하나를 협상할 수 있어 포스트 양자 보호가 추가되지 않습니다. 추가 비용이 없으며 IKEv2가 필요하므로, 고객 게이트웨이가 지원하는 새 연결의 기본값으로 설정하세요. 라운드는 연결별로 구성되므로, 듀얼 스택에서는 IPv6 연결에도 추가하세요. Direct Connect를 통한 VPN에서는 이 방법으로 IPsec 오버레이가 포스트 양자 암호화 기준을 충족할 수 있습니다.

새 라운드는 기본적으로 `required`로 설정되며, 필수 라운드는 고객 게이트웨이가 협상할 수 없는 경우 터널 설정을 중단합니다. ML-KEM을 지원하는 고객 게이트웨이가 있는 새 연결에서는 `required`로 유지하세요. 기존 터널에 라운드를 추가하려면 먼저 `optional`로 설정하세요. 이 경우 ML-KEM을 협상할 수 없는 디바이스는 오류 없이 Diffie-Hellman만으로 터널을 설정합니다. `GetActiveVpnTunnelStatus`로 두 터널이 라운드를 협상했는지 확인한 후 `required`로 전환하세요. 각 변경은 최대 몇 분 동안 터널을 중단시키므로, 다른 터널에서 트래픽이 실행되는 동안 한 번에 하나씩 수정하세요.

#### 터널 상태, BGP 세션 모니터링 및 Site-to-Site VPN 로그 활성화 {#monitor-tunnel-state-bgp-sessions-and-enable-site-to-site-vpn-logs}

CloudWatch는 터널당 `TunnelState`, `TunnelIpAddress`, BGP 세션 상태 지표를 게시합니다. 터널 상태 전환 및 BGP 세션 플랩 횟수에 대한 알람을 설정하세요. 단일 터널 중단은 주기적으로 발생할 수 있습니다(AWS는 터널 엔드포인트에 대한 계획된 유지 관리를 수행합니다). 동일한 연결에서 두 터널이 몇 분 이상 중단되면 장애입니다.

모든 연결에서 [Site-to-Site VPN 로그](https://docs.aws.amazon.com/vpn/latest/s2svpn/monitoring-logs.html)를 활성화하세요. 이 로그는 IKE 협상, IPsec 터널 설정, 데드 피어 감지, BGP 라우팅 활동을 캡처하며, 이는 실패한 협상이나 불안정한 세션을 문제 해결하는 데 필요한 정보입니다. 로그 없이는 설정되지 않는 터널을 진단하려면 일반적으로 온프레미스 디바이스에서만 로그를 가져와야 합니다. 로그가 있으면 대화의 양쪽이 한 곳에서 모두 보입니다.

### AWS Site-to-Site VPN 사용 시기 {#when-to-use-aws-site-to-site-vpn}

Site-to-Site VPN은 다음 중 하나에 해당하는 경우 적합합니다.

* 오늘 당장 하이브리드 연결이 필요하고 Direct Connect 프로비저닝에 더 많은 시간이 걸리는 경우.
* 사이트가 소규모이거나 원격지에 있어 Direct Connect 회선의 비용과 물리적 프로비저닝이 정당화되지 않는 경우.
* MACsec을 사용할 수 없거나(10Gbps 미만의 호스팅 연결) 컴플라이언스상 레이어 3 암호화가 필요하여 Direct Connect 위에 암호화된 오버레이가 필요한 경우.
* 인터넷 기반 암호화 처리량으로 충분한 일회성 데이터 마이그레이션과 같이 연결이 단기간인 경우.
* 실질적으로 필요한 것보다 더 많은 Direct Connect 회선이 필요한 다수의 소규모 지사를 연결하는 경우(대규모에서는 일반적으로 VPN Concentrator가 적합한 도구입니다).

Site-to-Site VPN은 공용 인터넷이 보장할 수 있는 수준을 넘어서는 예측 가능한 지연 시간이 필요한 경우, 인터넷 이그레스 비용이 과도해지는 대용량 데이터를 전송하는 경우, 또는 컴플라이언스상 암호화된 오버레이가 아닌 프라이빗 물리적 회선이 필요한 경우에는 **적합하지 않습니다**.

### AWS Site-to-Site VPN과 다른 하이브리드 네트워킹 서비스 결합 {#combining-aws-site-to-site-vpn-with-other-hybrid-networking-services}

| 조합 | Site-to-Site VPN 역할 | 다른 서비스 역할 |
| --- | --- | --- |
| **VPN + AWS Direct Connect** | MACsec을 사용할 수 없거나 레이어 3 암호화가 필요할 때 Direct Connect 위의 IPsec 오버레이(포스트 양자 키 교환 포함, [IKEv2 터널에 포스트 양자 키 교환 추가](#add-a-post-quantum-key-exchange-to-ikev2-tunnels) 참조) | AWS로의 프라이빗 경로 |
| **VPN + Route 53 프라이빗 엔드포인트 상태 확인** | 상태 확인 소스 VPC에서 온프레미스 대상까지의 암호화된 경로 | AWS와 온프레미스 엔드포인트 간 프라이빗 호스팅 영역 레코드에 대한 상태 감지 및 DNS 장애 조치. 확인은 VPN을 통해 실행되므로, VPN 경로가 손실되면 대상이 정상이더라도 비정상으로 표시됩니다. 단일 터널 장애로 확인이 실패하지 않도록 동적 라우팅으로 두 터널을 모두 실행하세요. 액세스 규칙은 [DNS 아키텍처](../foundation/dns.md#treat-the-network-path-from-the-source-as-part-of-the-check)를 참조하세요. |

### 문서 {#documentation}

<div class="grid cards" markdown>

*   :material-file-document: **AWS Site-to-Site VPN 문서**

    ---

    터널 구성, BGP, Transit Gateway 및 AWS Cloud WAN 어태치먼트, 대용량 터널, Accelerated VPN을 다루는 전체 서비스 문서입니다.

    [:octicons-arrow-right-24: 문서](https://docs.aws.amazon.com/vpn/latest/s2svpn/VPC_VPN.html)

*   :material-file-document-outline: **Accelerated VPN**

    ---

    Accelerated VPN을 활성화하는 방법과 원거리 사이트의 처리량을 향상시키는 경우에 대한 설명입니다.

    [:octicons-arrow-right-24: 문서](https://docs.aws.amazon.com/vpn/latest/s2svpn/accelerated-vpn.html)

*   :material-file-document-multiple-outline: **하이브리드 연결 백서**

    ---

    하이브리드 연결을 위한 Site-to-Site VPN, Direct Connect, SD-WAN 아키텍처를 다루는 AWS 백서입니다.

    [:octicons-arrow-right-24: 백서](https://docs.aws.amazon.com/whitepapers/latest/hybrid-connectivity/hybrid-connectivity.html)

*   :material-post: **AWS Site-to-Site VPN 블로그 게시물**

    ---

    AWS 네트워킹 및 콘텐츠 전송 블로그의 아키텍처 패턴, 기능 발표 및 구현 가이드입니다.

    [:octicons-arrow-right-24: 블로그 게시물](https://aws.amazon.com/blogs/networking-and-content-delivery/category/networking-content-delivery/aws-vpn/aws-site-to-site-vpn/)

*   :material-currency-usd: **AWS Site-to-Site VPN 요금**

    ---

    연결 시간당 요금과 데이터 전송 요금으로 구성되며, 표준 및 대용량 터널과 Accelerated VPN에 대한 별도 요금이 있습니다.

    [:octicons-arrow-right-24: 요금](https://aws.amazon.com/vpn/pricing/)

</div>

## AWS Transit Gateway 및 AWS Cloud WAN과 SD-WAN 통합 {#sd-wan-integration-with-aws-transit-gateway-and-aws-cloud-wan}

이 섹션은 이미 지사 및 데이터 센터 전반에 SD-WAN을 운영 중이며, AWS를 해당 오버레이의 정식 사이트로 참여시키려는 조직을 위한 내용입니다. SD-WAN 벤더는 오버레이 자체(경로 선택, WAN 최적화, 사이트 간 암호화, 오케스트레이션)를 담당하고, AWS는 오버레이를 AWS 네트워크 플레인으로 연결하는 어태치먼트 포인트를 제공합니다.

통합 메커니즘은 [AWS Transit Gateway](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-connect.html) 또는 [AWS Cloud WAN](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-connect-attachment.html)의 **Connect 어태치먼트**입니다. Connect 어태치먼트는 여러 Connect 피어를 지원하며, 각 피어는 SD-WAN 어플라이언스와 AWS 간의 동적 라우팅을 위해 BGP를 사용합니다. BGP는 모든 SD-WAN 벤더가 지원하는 표준 컨트롤 플레인입니다. 터널 프로토콜, 언더레이, 지원되는 랜딩 서비스는 Transit Gateway와 AWS Cloud WAN 간에 차이가 있으며, 이러한 차이가 통합 설계 방향을 결정합니다. 이어지는 섹션에서 각각을 다룹니다.

![온프레미스 디바이스가 Transit VPC의 가상 SD-WAN 어플라이언스를 통해 Transit Gateway 또는 Cloud WAN에 연결되고, 이를 통해 워크로드 VPC로 라우팅되는 SD-WAN 통합 구성도](../assets/connectivity/sdwan-integration.png)
/// caption
SD-WAN 통합 — [Drawio 소스](../assets/connectivity/sdwan-integration.drawio)
///

**통합 구성 요소**:

<div class="grid cards" markdown>

*   :material-hub: **Transit Gateway와 AWS Cloud WAN의 차이점**

    ---

    두 서비스 모두 BGP를 사용하는 Connect 어태치먼트를 지원하지만, 지원되는 **터널 프로토콜**과 **언더레이**에 차이가 있습니다. Transit Gateway Connect는 GRE만 지원하며 VPC 및 Direct Connect 언더레이를 모두 지원합니다. AWS Cloud WAN Connect는 GRE와 **터널리스 Connect**(캡슐화 오버헤드를 제거하는 고성능 옵션)를 지원하며, 언더레이는 반드시 VPC 어태치먼트여야 합니다. Direct Connect 게이트웨이는 지원되지 않습니다. 기존 AWS 네트워크 백본에 맞는 랜딩 서비스를 선택하세요.

*   :material-tunnel: **GRE 및 터널리스 Connect**

    ---

    GRE는 SD-WAN 어플라이언스와 AWS 측 간의 터널에서 BGP 및 데이터 트래픽을 캡슐화합니다. 터널리스 Connect(AWS Cloud WAN 전용)는 캡슐화를 완전히 생략하므로 BGP가 어플라이언스와 Cloud WAN 간에 직접 실행됩니다. 터널리스는 GRE 오버헤드를 제거하여 일반적으로 피어당 더 높은 처리량을 제공합니다.

*   :material-router-wireless: **VPC 또는 Direct Connect 언더레이(Transit Gateway 전용)**

    ---

    Transit Gateway Connect의 경우, 언더레이는 VPC(SD-WAN 가상 어플라이언스가 EC2 인스턴스로 실행되는 환경) 또는 Direct Connect 어태치먼트(SD-WAN 어플라이언스가 온프레미스에 있으며 Direct Connect 게이트웨이를 통해 Direct Connect로 AWS와 피어링하는 환경)가 될 수 있습니다. 적합한 선택은 SD-WAN 어플라이언스를 어디에 배치할지에 따라 달라집니다. AWS Cloud WAN Connect는 현재 VPC 언더레이만 지원합니다.

*   :material-chart-pie: **SD-WAN 트래픽을 AWS 환경별로 세분화**

    ---

    Transit Gateway 라우팅 테이블 또는 AWS Cloud WAN 세그먼트를 사용하면 SD-WAN 트래픽 클래스(프로덕션, 비프로덕션, 게스트, IoT)를 AWS 내의 별도 라우팅 도메인에 매핑할 수 있습니다. 이를 위해서는 여러 Connect 피어(세그먼트당 하나)를 사용하거나, SD-WAN 측 캡슐화를 통해 벤더가 적절한 AWS 세그먼트에 매핑하도록 해야 합니다.

*   :material-ip-network: **듀얼 스택 지원**

    ---

    Connect 어태치먼트는 동일한 GRE 터널에서 IPv4 및 IPv6 BGP 세션을 지원하므로, 별도의 터널을 프로비저닝하지 않고도 SD-WAN 오버레이와 AWS 네트워크 간에 IPv4 및 IPv6 경로를 전파할 수 있습니다.

</div>

### SD-WAN 네트워크와 AWS 통합을 위한 모범 사례 {#best-practices-for-integrating-sd-wan-networks-with-aws}

#### SD-WAN 어플라이언스 위치에 따라 언더레이 선택 {#choose-the-underlay-based-on-where-the-sd-wan-appliance-lives}

SD-WAN 벤더가 AWS 내에서 가상 어플라이언스를 실행하도록 권장하는 경우(일반적인 패턴), Transit Gateway 또는 AWS Cloud WAN에서 VPC 기반 Connect 어태치먼트를 사용하세요. Transit VPC에 어플라이언스를 배포하고, VPC를 선택한 서비스에 연결한 다음, 그 위에 Connect 어태치먼트를 구성합니다. SD-WAN 오버레이는 인터넷 또는 Direct Connect를 통해 온프레미스 디바이스를 어플라이언스에 연결합니다.

SD-WAN 어플라이언스가 온프레미스에 유지되면서 AWS와 직접 피어링하는 경우, Direct Connect 언더레이(Direct Connect 게이트웨이 경유)를 사용하는 Transit Gateway Connect 어태치먼트를 사용하세요. 온프레미스 SD-WAN 디바이스는 Direct Connect 회선을 통해 Transit Gateway와 GRE 피어를 설정합니다. 이 방식은 AWS 내의 가상 어플라이언스 계층을 완전히 제거하지만, SD-WAN이 종료되는 모든 위치에 Direct Connect가 필요합니다. 이 패턴은 현재 Transit Gateway 전용이며, AWS Cloud WAN Connect는 Direct Connect 게이트웨이 언더레이를 지원하지 않습니다.

#### 세그먼트별 Connect 피어 이중화 설계 {#design-for-connect-peer-redundancy-per-segment}

Connect 어태치먼트는 최대 4개의 Connect 피어를 지원하며, 각 피어는 2개의 BGP 세션을 가집니다. 이중화를 위해 어태치먼트당 최소 2개의 Connect 피어를 프로비저닝하고, 서로 다른 SD-WAN 어플라이언스 또는 서로 다른 온프레미스 디바이스에 종료되도록 구성하세요. AWS는 모든 Connect 피어에서 두 BGP 세션을 모두 구성할 것을 강력히 권장합니다. 단일 세션만 실행하면 AWS 유지 관리 이벤트 중 BGP 컨트롤 플레인 장애에 대한 보호가 제거됩니다.

SD-WAN 트래픽을 여러 AWS 환경(예: 동일한 Connect 어태치먼트를 통한 프로덕션 및 비프로덕션)으로 세분화하는 경우, 각 세그먼트는 일반적으로 경로가 적절히 필터링된 자체 Connect 피어가 필요합니다.

#### 멀티 리전 SD-WAN에는 Transit Gateway 라우팅 테이블 대신 AWS Cloud WAN 세그먼트 사용 {#use-aws-cloud-wan-segments-instead-of-transit-gateway-route-tables-for-multi-region-sd-wan}

단일 리전 SD-WAN 랜딩의 경우, 라우팅 테이블 세분화를 사용하는 Transit Gateway Connect가 잘 작동합니다. 여러 AWS 리전에 랜딩하는 글로벌 SD-WAN 배포의 경우, 정책 기반 세그먼트로 구성된 AWS Cloud WAN Connect 어태치먼트가 운영상 더 간단합니다. 세분화가 네트워크 정책의 일부로 리전 전반에 일관되게 적용되므로, 개별 Transit Gateway 라우팅 테이블을 리전별로 관리할 필요가 없습니다.

기존 Transit Gateway Connect 배포는 점진적으로 마이그레이션할 수 있습니다. AWS Cloud WAN은 Transit Gateway와 피어링하므로, 다른 트래픽이 AWS Cloud WAN으로 이동하는 동안 SD-WAN 어태치먼트는 Transit Gateway에 유지할 수 있습니다.

#### BGP 프리픽스 수를 관리 가능한 수준으로 유지 {#keep-bgp-prefix-counts-manageable}

Connect 피어는 IPsec VPN보다 더 많은 프리픽스 수를 지원하며(수천 개의 프리픽스를 사용하는 멀티프로토콜 BGP도 가능), SD-WAN 오버레이는 종종 모든 지사 서브넷을 별도의 프리픽스로 광고하여 수가 빠르게 증가합니다. 가능한 경우 SD-WAN 측에서 경로를 요약하고, CloudWatch를 통해 AWS 측의 수신 경로 수를 모니터링하세요. 광고 폭풍이 발생하기 전까지 피어당 한도에 근접하는 것을 놓치기 쉽습니다.

AWS Cloud WAN에 SD-WAN을 랜딩하는 경우, AWS 측에서도 [라우팅 정책](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-routing-policies.html)을 통해 경로를 요약할 수 있습니다. Connect 어태치먼트에 광고되는 프리픽스를 집계하거나, AWS Cloud WAN 네트워크에 도착하거나 떠나는 경로를 필터링할 수 있습니다. 이는 SD-WAN 오케스트레이터가 소스에서 경로를 깔끔하게 요약할 수 없거나, 서로 다른 세그먼트에 지사 프리픽스 공간의 다른 뷰가 필요한 경우에 유용합니다.

#### 처음부터 IPv6 계획 수립 {#plan-ipv6-from-the-start}

모든 Connect 피어에서 처음부터 IPv4와 함께 IPv6 BGP 세션을 구성하세요. SD-WAN 벤더들은 점점 더 IPv6를 지원하고 있으며, AWS 측은 기본적으로 듀얼 스택을 지원합니다. Connect 피어가 이미 듀얼 스택으로 구성되어 있을 때 SD-WAN 오케스트레이터와의 조율이 더 원활하게 이루어지므로, 사후에 IPv6를 추가하는 것은 종종 추가적인 조율이 필요합니다.

### 문서 {#documentation}

<div class="grid cards" markdown>

*   :material-file-document: **Transit Gateway Connect 문서**

    ---

    Connect 어태치먼트, Connect 피어, GRE 및 BGP 구성, VPC 또는 Direct Connect 언더레이에 대한 전체 문서입니다.

    [:octicons-arrow-right-24: 문서](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-connect.html)

*   :material-file-document-outline: **AWS Cloud WAN Connect 어태치먼트**

    ---

    글로벌 SD-WAN 배포를 위해 AWS Cloud WAN 및 정책 기반 세그먼트와 함께 Connect 어태치먼트를 사용하는 방법입니다.

    [:octicons-arrow-right-24: 문서](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-connect-attachment.html)

</div>

## 멀티 클라우드 연결 {#multi-cloud-connectivity}

클라우드 간 데이터 이동은 연결 방식을 선택하거나 규모를 결정하기 전에 최소화해야 할 설계 비용입니다. 어떤 링크도 모든 상호작용이 클라우드 경계를 넘나드는 애플리케이션 계층이나 데이터셋의 배치 문제를 해결할 수 없습니다. 멀티 클라우드 워크로드 — 한 클라우드의 데이터베이스, 다른 클라우드의 분석 플랫폼, 그리고 두 가지를 모두 사용하는 AWS의 애플리케이션 — 에서는 배치 위치가 네트워크가 처리해야 할 트래픽 양과 워크로드가 지연 시간, 복원력, 비용 요건을 충족할 수 있는지를 결정합니다.

연결 방식을 선택하기 전에, 배치 조정으로 제거할 수 있는 트래픽을 먼저 파악하세요.

| 워크로드 신호 | 설계 대응 | 이유 |
| --- | --- | --- |
| **애플리케이션과 데이터베이스 계층 간 빈번한 통신** | 동일한 클라우드, 가능하면 동일한 리전에 함께 배치 | 고용량 링크로도 반복적인 왕복 지연 시간을 제거할 수 없음 |
| **컴퓨팅이 동일한 원격 데이터를 반복적으로 읽음** | 컴퓨팅을 데이터 위치로 이동하거나, 컴퓨팅 근처에 데이터를 스테이징 및 캐싱 | 데이터셋을 반복 읽기하면 대역폭이 낭비되고 컴퓨팅이 대기 상태에 놓임 |
| **데이터셋의 일부만 사용됨** | 전송 서비스에서 인벤토리 기반 선택 목록을 구성하고 필요한 객체나 파티션만 복사. 워크로드에 완전하고 최신의 복사본이 필요한 경우에만 전체 복제 | 사용되지 않는 데이터도 전송 및 스토리지를 소비함 |
| **일회성 대량 이동이 용량을 결정** | 임시 AWS Interconnect 용량 또는 자체 완료 목표가 있는 기간 한정 대량 전송 서비스 사용 | Interconnect는 규모를 축소할 수 있지만, 크기 조정이 느린 파트너 크로스 커넥트는 임시 피크에 맞춰 계속 유지되어서는 안 됨 |

관리, 마이그레이션, 복구 오케스트레이션 도구는 클라우드 간 데이터 경로와 독립적으로 접근 가능하도록 유지하세요. 링크가 실패하고 도구가 해당 링크에 의존한다면, 장애를 진단하거나 전송을 재시작하는 데 필요한 도구도 함께 실패합니다. 불필요한 이동을 줄인 후에는 남은 정상 상태 트래픽을 측정하고, 처리량, 지연 시간, 완료 시간 요건을 기반으로 연결 규모를 결정하세요. Transit Gateway 또는 Cloud WAN 데이터 처리 비용, 피어 클라우드 전송 요금, 각 클라우드의 리전 간 구간 비용, 복제 스토리지, 유휴 컴퓨팅, 시간당 링크 용량을 비교하세요. AWS Interconnect는 자체적인 GB당 데이터 전송 요금이 없지만, AWS 허브 처리, 피어 클라우드, 리전 간 요금은 여전히 발생합니다. 동일한 배치 결정이 IPv4와 IPv6 모두에 적용됩니다.

### AWS Interconnect {#aws-interconnect}

AWS VPC를 다른 클라우드 네트워크에 연결하려면 기존에는 경로를 직접 구축해야 했습니다. 코로케이션 시설에 Direct Connect를 프로비저닝하고, 다른 클라우드의 동등한 서비스에 크로스 커넥트를 연결하고, 양쪽에서 물리적 구성과 BGP 구성을 유지 관리해야 했습니다. [AWS Interconnect](https://docs.aws.amazon.com/interconnect/latest/userguide/what-is-interconnect.html)는 AWS와 피어 클라우드가 엔드 투 엔드로 프로비저닝하고 유지 관리하는 관리형 직접 클라우드 간 연결을 제공함으로써 이를 변화시킵니다.

AWS Interconnect는 지원되는 리전 쌍이 존재하는 경우 기본 선택입니다. 지원되지 않는 경우, 파트너 기반 크로스 커넥트나 인터넷 VPN을 선택하기 전에 각 클라우드 내부에서 지원되는 쌍을 통해 연장하는 방법을 먼저 검토하세요. 커버리지 공백은 대개 라우팅 문제이지, 경로를 직접 구축해야 하는 이유가 아닙니다.

AWS Interconnect는 AWS VPC와 다른 클라우드 공급자 네트워크 간에 프라이빗 고속 연결을 생성하는 완전 관리형 서비스입니다. AWS Interconnect 멀티 클라우드는 리전 쌍 기반입니다. 각 Interconnect는 하나의 AWS 리전을 피어 클라우드의 하나의 리전에 연결하며, 연결이 필요한 쌍마다 Interconnect를 프로비저닝합니다. 지원되는 클라우드 공급자와 리전 쌍은 계속 확장되고 있으므로, 특정 쌍을 기반으로 설계하기 전에 [리전 가용성](https://docs.aws.amazon.com/interconnect/latest/userguide/region-availability.html)에서 현재 목록을 확인하세요. AWS 측에서 Interconnect는 Direct Connect 게이트웨이에 연결되며, 이 게이트웨이는 Transit Gateway, AWS Cloud WAN 코어 네트워크, 또는 가상 프라이빗 게이트웨이와 연결됩니다.

코로케이션에서의 직접 구축 방식과 달리, AWS Interconnect는 물리적 크로스 커넥트, BGP 구성, VLAN 프로비저닝을 추상화합니다. AWS 리전, 피어 클라우드의 리전, 필요한 대역폭, 공급자를 선택하면 AWS와 공급자가 양쪽을 자동으로 프로비저닝합니다. 재프로비저닝 없이 용량을 늘리거나 줄일 수 있습니다.

**주요 기능**:

<div class="grid cards" markdown>

*   :material-cloud-sync: **AWS ↔ 다른 클라우드 직접 연결**

    ---

    단일 관리 객체(*interconnect*)가 Direct Connect 게이트웨이를 피어 클라우드의 연결 지점에 연결합니다. 트래픽은 AWS 글로벌 백본을 통해 공급자에게 전달되며, 중간 인터넷 홉 없이 직접 핸드오프됩니다.

*   :material-shield-lock-outline: **완전 관리형 MACsec 암호화**

    ---

    모든 물리적 링크는 AWS 라우터와 공급자 라우터 사이에서 IEEE 802.1AE MACsec으로 암호화되며, AWS와 공급자가 키 수명 주기를 관리합니다. 사용자가 생성, 교체 또는 연결해야 할 CKN/CAK 쌍이 없으며, 이 기능이 없는 대역폭 계층도 없습니다. 암호화 세션이 활성화된 경우에만 트래픽이 흐르므로 암호화되지 않은 경로는 존재하지 않습니다.

*   :material-check-all: **내장된 최대 복원력**

    ---

    모든 Interconnect는 독립적인 전원과 네트워킹을 갖춘 물리적으로 분리된 최소 두 개의 시설에 걸쳐 이중화 디바이스로 프로비저닝됩니다. 멀티 클라우드 연결은 ECMP 로드 밸런싱을 사용하는 4개 연결 모델을 사용하므로, 계획된 유지 관리나 디바이스 장애 중에도 최소 하나의 링크가 유지됩니다. 단일 Interconnect는 **월 99.99% 가동 시간 [SLA](https://aws.amazon.com/interconnect/sla/)**를 제공합니다.

*   :material-speedometer: **탄력적 대역폭**

    ---

    크로스 커넥트를 재프로비저닝하거나 공급자와 조율하지 않고도 용량을 늘리거나 줄일 수 있습니다.

*   :material-router-network: **AWS 연결 지점으로서의 Direct Connect 게이트웨이**

    ---

    Interconnect의 AWS 측은 Direct Connect 게이트웨이에 연결되며, 이 게이트웨이는 Transit Gateway, AWS Cloud WAN 코어 네트워크, 또는 가상 프라이빗 게이트웨이와 연결됩니다.

*   :material-clock-fast: **빠른 프로비저닝**

    ---

    Interconnect는 일반적으로 AWS와 공급자 간의 생성-수락 워크플로를 통해 몇 분 내에 프로비저닝됩니다. 크로스 커넥트 티켓, BGP 구성, VLAN 협상이 필요 없습니다.

</div>

### AWS Interconnect 모범 사례 {#aws-interconnect-best-practices}

#### 지원되는 리전 쌍과 공급자에는 AWS Interconnect를 기본으로 사용 {#use-aws-interconnect-as-the-default-for-supported-region-pairs-and-providers}

AWS Interconnect가 필요한 AWS 리전과 피어 클라우드 리전을 지원하는 경우, 기본 선택이 되어야 합니다. 파트너 기반 Direct Connect 대안과의 운영 차이는 상당합니다. 크로스 커넥트 없음, 라우터에서의 BGP 없음, 용량 변경 시 공급자 조율 없음, 그리고 관리할 키 없이 모든 링크에 MACsec 적용.

다른 방법을 검토해야 하는 이유는 커버리지이므로, 특정 쌍이 목록에 있다고 가정하지 말고 [리전 가용성](https://docs.aws.amazon.com/interconnect/latest/userguide/region-availability.html)을 확인하세요. 목록에 없다면, AWS Interconnect를 포기하기 전에 지원되는 쌍이 각 클라우드 내부에서 해당 리전에 도달할 수 있는지 확인하세요([필요한 리전에 지원되는 쌍이 없는 경우](#no-supported-pair-for-the-regions-you-need) 참조). 파트너 기반 방식과 인터넷 기반 VPN은 전혀 지원되지 않는 클라우드이거나, 백본 경로는 기술적으로 가능하지만 기존 코로케이션 또는 캐리어 인프라로 인해 두 백본의 리전 간 데이터 전송보다 크로스 커넥트 하나를 추가하는 것이 더 효율적인 경우에 사용합니다.

#### 단일 Interconnect를 복원력 단위로 취급 {#treat-a-single-interconnect-as-the-resilient-unit}

99.99% [SLA](https://aws.amazon.com/interconnect/sla/)는 하나의 Interconnect에 적용됩니다. 이중화가 객체 내부에 있기 때문입니다 — AWS와 공급자가 사전 프로비저닝한 최소 두 개의 시설에 걸친 4개 연결 ECMP 패브릭. Direct Connect는 직접 관리해야 하는 다중 사이트 이중화 배포를 통해서만 동일한 수준에 도달하며, 단일 Direct Connect 연결은 95% 계층에 해당합니다. 흔한 실수는 이 복원력 툴킷 습관을 그대로 가져와 이중화를 위해 동일한 리전 쌍에 두 번째 Interconnect를 프로비저닝하는 것입니다. 두 Interconnect 모두 동일한 패브릭을 사용하므로 비용만 두 배가 될 뿐 SLA 수준은 높아지지 않습니다. 다른 리전 쌍이 필요한 경우에만 Interconnect를 추가하세요.

경계 지점 이후의 모든 것은 사용자의 책임입니다. Direct Connect 게이트웨이 연결, Transit Gateway 또는 Core Network Edge, 그리고 워크로드가 이에 해당합니다. SLA 적용 자격을 얻으려면 엔드포인트가 두 개 이상의 가용 영역에 걸쳐 있어야 하므로, 단일 AZ 대상은 가용성 위험이자 SLA 적용 범위 밖입니다.

***핵심 인사이트:*** *AWS Interconnect는 복원력을 직접 설계해야 하는 것에서 자동으로 상속받는 것으로 전환합니다. 설계 질문이 "몇 개의 회선과 위치가 필요한가"에서 "Direct Connect 게이트웨이 뒤의 모든 것이 앞의 Interconnect만큼 가용한가"로 바뀝니다.*

#### AWS Cloud WAN을 사용하여 AWS 리전과 Interconnect 리전을 분리 {#use-aws-cloud-wan-to-decouple-aws-region-from-interconnect-region}

가상 프라이빗 게이트웨이나 Transit Gateway는 Direct Connect 게이트웨이를 통해서도 자신의 AWS 리전에 있는 Interconnect에만 도달할 수 있습니다. 해당 Direct Connect 게이트웨이를 **AWS Cloud WAN**에 연결하면 이 제약이 사라집니다. 모든 Core Network Edge가 모든 Interconnect에 도달할 수 있으므로, 하나의 Interconnect가 코어 네트워크의 모든 리전에 있는 워크로드를 지원합니다.

리전 제약은 권고 사항이 아닌 강제 사항입니다. 원격 리전의 Transit Gateway에 이미 연결된 Direct Connect 게이트웨이에 Interconnect를 연결하려고 하면 완전히 실패합니다.

피어 클라우드 측은 다른 이야기입니다. Interconnect가 쌍을 이루는 피어 클라우드 리전은 Interconnect 자체에 의해 고정되며, AWS Cloud WAN으로는 이를 변경할 수 없습니다. 다른 피어 클라우드 리전에 트래픽을 전달하려면 해당 리전과 쌍을 이루는 Interconnect가 필요하거나, 해당 클라우드가 제공하는 리전 간 연결을 사용하여 쌍을 이루는 리전에서 홉을 추가해야 합니다. 이는 AWS Cloud WAN이 처리할 수 없는 부분으로, 해당 클라우드 측에서 직접 확인해야 합니다. 이 홉이 적합한 답인 경우는 [필요한 리전에 지원되는 쌍이 없는 경우](#no-supported-pair-for-the-regions-you-need)를 참조하세요.

#### Interconnect의 도달 범위가 확장될수록 요금 계층에 주의 {#watch-the-pricing-tier-as-the-interconnects-reach-grows}

AWS Interconnect는 GB당 데이터 전송 요금이 없습니다. 두 가지 입력에 따라 설정된 시간당 요금을 지불합니다. 프로비저닝한 대역폭과 Interconnect의 로컬 리전과 트래픽을 사용하는 리전 간의 지리적 거리를 반영하는 1(로컬)에서 5(최대 범위)까지의 [요금 계층](https://docs.aws.amazon.com/interconnect/latest/userguide/interconnect-pricing.html)입니다. Interconnect는 사용 중인 모든 경로를 포함하는 가장 낮은 계층을 구독하므로, 가장 먼 리전이 모든 경로의 요금을 결정합니다. 로컬로 연결된 Transit Gateway나 가상 프라이빗 게이트웨이는 항상 계층 1입니다. 연결은 Interconnect의 로컬 리전에서만 가능하기 때문입니다. AWS Cloud WAN의 경우, 라우팅 이점에는 비용 결과가 따릅니다. Core Network Edge를 추가하면 계층이 재평가되므로, 새 AWS 리전이 Interconnect를 여러 계층 위로 이동시킬 수 있습니다.

개념 증명(PoC) 작업을 위해 AWS Interconnect 멀티 클라우드는 일반 공급 클라우드 공급자당 AWS 리전당 하나의 무료 로컬(계층 1) 500 Mbps Interconnect를 제공합니다. 이 무료 계층은 AWS 측만 해당하며, 다른 공급자의 요금은 별도로 확인하세요.

#### 처음부터 IPv6 계획 {#plan-ipv6-from-the-start}

AWS Interconnect는 Direct Connect 게이트웨이에 대한 IPv4 및 IPv6 BGP 세션을 모두 지원합니다. 처음부터 Interconnect에서 IPv4와 함께 IPv6를 활성화하여, 피어 클라우드의 IPv6 지원이 워크로드 측에서 따라잡을 때 전송 계층이 준비되어 있도록 하세요.

### AWS Interconnect를 사용해야 하는 경우 {#when-to-use-aws-interconnect}

AWS Interconnect는 다음과 같은 경우에 적합합니다.

* 필요한 AWS 리전과 피어 클라우드 리전이 지원되는 쌍이거나, 각 클라우드 내에서 지원되는 쌍으로부터 도달 가능한 경우.
* IPsec 터널을 직접 운영하고 유지 관리하지 않고 암호화된 클라우드 간 트래픽을 원하는 경우.
* 코로케이션에서의 크로스 커넥트와 두 클라우드 및 시설에 걸친 BGP 및 VLAN 조율을 피하고 싶은 경우.
* 정적 용량에 고정되지 않고 워크로드 변화에 따라 대역폭이 변경될 것으로 예상하는 경우.

AWS Interconnect가 **적합하지 않은** 경우:

* 필요한 클라우드가 전혀 지원되지 않는 경우 — 대신 [파트너 기반 Direct Connect](#partner-based-aws-direct-connect-to-another-cloud) 또는 [클라우드 간 Site-to-Site VPN](#aws-site-to-site-vpn-between-clouds)을 사용하세요.
* 이미 두 클라우드 모두에 도달하는 코로케이션 인프라나 캐리어 패브릭을 운영 중이며, 크로스 커넥트 하나를 추가하는 것이 양쪽의 리전 간 데이터 전송보다 비용이 적게 드는 경우.
* 쌍을 이루는 리전을 통한 추가 홉이 지연 시간 예산을 초과하는 경우.

#### 필요한 리전에 지원되는 쌍이 없는 경우 {#no-supported-pair-for-the-regions-you-need}

지원되지 않는 리전 쌍은 지원되지 않는 클라우드와 다릅니다. 지원되는 쌍에 Interconnect를 배치하고 각 클라우드 내부에서 나머지 구간을 처리하세요.

AWS 측에서는 이미 해결책이 있습니다. AWS Cloud WAN 코어 네트워크에 연결된 Direct Connect 게이트웨이를 사용하면 모든 Core Network Edge가 해당 게이트웨이의 모든 Interconnect에 도달할 수 있으므로, Interconnect의 리전이 워크로드가 실행되는 리전일 필요가 없습니다. Transit Gateway를 사용하는 경우, 리전 간 Transit Gateway 피어링을 통해 워크로드 리전에서 Interconnect가 로컬인 리전으로 이동할 수 있습니다. 두 경로 모두 비용이 발생합니다. AWS Cloud WAN 경로는 Interconnect의 요금 계층을 높일 수 있고, Transit Gateway 피어링 경로는 리전 간 데이터 전송 요금이 추가됩니다.

피어 클라우드 측에서는 해당 공급자의 문서에서 자체 리전 간 트래픽 처리 방법을 확인하세요. 메커니즘, 제약 사항, 요금은 클라우드마다 다르므로, 이 설계를 확정하기 전에 쌍을 이루는 리전에서 대상 리전에 도달 가능한지, 그리고 비용이 얼마인지 확인하세요.

| 고려 사항 | 각 클라우드 내부에서 연장 | 서드파티 인터커넥션 공급자 |
| --- | --- | --- |
| 관리 당사자 | AWS와 피어 클라우드, 하나의 Interconnect 객체 | 사용자, 외부 연결 공급자, 두 클라우드 |
| 비용 구조 | 가장 먼 리전이 결정하는 계층의 시간당 Interconnect 요금(Interconnect 자체에는 GB당 요금 없음), 선택적으로 각 클라우드의 리전 간 데이터 전송 요금 | 공급자 포트 및 패브릭 요금과 각 클라우드의 프라이빗 연결 요금 |
| 지연 시간 | 예측 가능하지만 쌍을 이루는 리전을 통한 홉이 추가됨 | 연결 공급자가 두 대상 리전 근처에 존재하는 경우 더 짧을 수 있음 |
| 암호화 | Interconnect 홉에서 MACsec; 각 리전 간 구간은 해당 클라우드 자체 네트워크에서 유지 | 직접 구축 필요, 모든 포트에서 MACsec 또는 IPsec 오버레이 |
| 프로비저닝 | 클라우드 콘솔 및 API를 통해 몇 분 내 | 크로스 커넥트와 BGP를 포함하여 며칠에서 몇 주 |

***핵심 인사이트:*** *누락된 리전 쌍은 조달 문제이기 전에 라우팅 문제입니다. 서드파티, 크로스 커넥트, 직접 BGP를 도입하기 전에 각 클라우드가 마지막 구간을 내부적으로 처리할 수 있는지 먼저 확인하세요.*

### 기타 멀티 클라우드 옵션 {#other-multi-cloud-options}

이 패턴들은 AWS Interconnect가 도달하지 못하는 경우에 적용됩니다. 전혀 지원되지 않는 클라우드이거나, 백본 경로는 기술적으로 가능하지만 경제성이나 지연 시간 측면에서 직접 경로를 구축하는 것이 유리한 경우입니다.

#### 파트너 기반 AWS Direct Connect를 통한 다른 클라우드 연결 {#partner-based-aws-direct-connect-to-another-cloud}

오랫동안 사용되어 온 패턴입니다. 피어 클라우드의 동등한 서비스(Google Cloud Partner Interconnect, Microsoft Azure ExpressRoute, Oracle FastConnect)도 함께 있는 Direct Connect 위치에서 AWS Direct Connect 연결을 프로비저닝하고, 크로스 커넥트를 주문하거나 가상 인터커넥션 파트너의 패브릭을 사용하여 두 클라우드를 연결하고, 각 측에서 BGP를 구성하여 클라우드 간에 프리픽스를 광고합니다.

이 방식은 AWS Interconnect가 아직 지원하지 않는 리전과 클라우드 쌍에서 프라이빗 고대역폭 연결을 제공하며, 이미 Direct Connect 회선과 코로케이션 인프라를 보유하고 있어 동일한 시설을 확장하여 두 번째 클라우드를 연결하려는 경우에 적합합니다.

AWS Interconnect와 비교한 트레이드오프:

* **관리해야 할 물리적 및 논리적 크로스 커넥트**. 두 클라우드와 시설, 즉 세 당사자가 관여합니다.
* **양쪽에서의 BGP 구성**. 경로가 엔드 투 엔드로 관리되지 않으므로, BGP를 직접 구성하고 세션을 유지하며 결합된 동작을 디버깅해야 합니다.
* **암호화는 사용자 책임**. 코로케이션 시설의 크로스 커넥트는 기본적으로 MACsec으로 암호화되지 않습니다. 컴플라이언스상 암호화가 필요한 경우, 크로스 커넥트 위에 IPsec을 실행해야 하며, 이는 AWS Interconnect가 피하는 터널 오버헤드를 다시 도입합니다.
* **용량 변경에 더 많은 시간 소요**. 대역폭 확장은 일반적으로 콘솔에서 조정하는 것이 아니라 크로스 커넥트를 재프로비저닝해야 합니다.

이 패턴은 AWS Interconnect가 해당 클라우드나 리전 쌍을 지원하지 않고, 트래픽 볼륨이나 지연 시간 요건이 인터넷 기반 대안을 허용하지 않는 경우에 적합합니다.

#### 클라우드 간 AWS Site-to-Site VPN {#aws-site-to-site-vpn-between-clouds}

가장 간단한 멀티 클라우드 옵션이며, 때로는 저용량 또는 단기 워크로드에 유일한 옵션입니다. AWS Transit Gateway 또는 AWS Cloud WAN 코어 네트워크에서 피어 클라우드의 VPN 게이트웨이로 Site-to-Site VPN을 구성합니다. BGP가 터널 위에서 실행되어 클라우드 간에 프리픽스를 전달합니다.

인터넷 기반 VPN은 설정이 빠르고(물리적 프로비저닝 불필요), 저용량 워크로드에 저렴하며, 광범위하게 지원됩니다. 그러나 인터넷 기반이므로 성능이 공용 인터넷 상태에 따라 달라지며, 양쪽에서 IPsec 처리량을 소비합니다.

AWS Interconnect를 사용할 수 없고 워크로드가 인터넷 기반 성능을 허용하거나, 파트너 기반 Direct Connect 설정을 정당화하지 못하는 저용량 클라우드 간 트래픽에 사용하세요.

#### 멀티 클라우드 옵션 비교 {#comparing-the-multi-cloud-options}

| 측면 | AWS Interconnect | 파트너 기반 Direct Connect | 클라우드 간 Site-to-Site VPN |
| --- | --- | --- | --- |
| 전송 | AWS 글로벌 백본, 피어 클라우드로 직접 핸드오프 | 코로케이션 시설의 전용 크로스 커넥트 | 공용 인터넷 |
| 관리 모델 | AWS와 공급자가 완전 관리 | 세 당사자에 걸쳐 BGP, VLAN, 크로스 커넥트를 직접 관리 | 양쪽에서 BGP와 IPsec을 직접 관리 |
| 암호화 | 기본적으로 MACsec | 사용자 책임(일반적으로 IPsec 오버레이) | 인터넷 위의 IPsec |
| 프로비저닝 시간 | 몇 분 | 며칠에서 몇 주 | 몇 분 |
| 용량 변경 | 탄력적, 온디맨드 | 크로스 커넥트 재프로비저닝 필요 | 각 클라우드에서 탄력적 |
| 비용 구조 | 대역폭 및 거리 계층별 Interconnect당 시간당 요금, GB당 요금 없음 | 포트 시간, 크로스 커넥트 요금, 데이터 전송 아웃 | 연결당 시간당 요금과 데이터 전송 요금 |
| SLA | Interconnect당 [99.99%](https://aws.amazon.com/interconnect/sla/) | 배포 모델에 따라 다름: 다중 사이트 이중화 99.99%, 다중 사이트 비이중화 99.9%, 단일 연결 95% | VPN 연결당 [99.95%](https://aws.amazon.com/vpn/site-to-site-vpn-sla/) |
| 현재 커버리지 | 지원되는 클라우드와 선택된 AWS 리전 쌍, 확장 중 | 코로케이션 인프라에 따라 모든 주요 클라우드 | 모든 주요 클라우드 |
| 최적 사용 사례 | 지원되는 클라우드 쌍과 리전, 프로덕션 멀티 클라우드 워크로드 | AWS Interconnect가 아직 지원하지 않는 클라우드 쌍과 리전, 기존 코로케이션 배포 | AWS Interconnect가 아직 지원하지 않는 클라우드 쌍이나 리전의 저용량 또는 단기 워크로드 |

### 문서 {#documentation}

<div class="grid cards" markdown>

*   :material-file-document: **AWS Interconnect 문서**

    ---

    멀티 클라우드 및 라스트 마일 서비스, 개념, 연결 지점, 지원되는 리전 쌍을 포함한 전체 서비스 문서입니다.

    [:octicons-arrow-right-24: 문서](https://docs.aws.amazon.com/interconnect/latest/userguide/what-is-interconnect.html)

*   :material-currency-usd: **AWS Interconnect 요금**

    ---

    프로비저닝된 대역폭과 거리 기반 요금 계층에 따라 설정되는 시간당 요금이며, GB당 데이터 전송 요금은 없습니다. 크로스 커넥트 요금은 관리형 서비스에 포함되어 있어 파트너 기반 대안과 다릅니다.

    [:octicons-arrow-right-24: 요금](https://aws.amazon.com/interconnect/multicloud/pricing/)

</div>

## AWS 파티션 연결 {#connecting-aws-partitions}

AWS 유럽 소버린 클라우드(`aws-eusc`)와 같은 AWS 파티션은 컨트롤 플레인, IAM, 청구, 서비스 엔드포인트 측면에서 상용 `aws` 파티션과 완전히 분리되어 있습니다. VPC 피어링, Transit Gateway 피어링, AWS PrivateLink, AWS RAM 공유, Amazon S3 복제는 파티션 경계를 넘을 수 없으므로, 한 파티션의 워크로드를 다른 파티션에 연결하는 것은 리전 간 설계가 아닌 하이브리드 방식의 설계입니다. 파티션 모델 및 파티션별 설계 결정 사항은 [AWS 파티션 및 AWS 유럽 소버린 클라우드](../foundation/regions-azs.md#aws-partitions-and-the-aws-european-sovereign-cloud)를 참조하세요.

### 네트워크 또는 API 계층에서 AWS 파티션 연결 {#connect-aws-partitions-at-the-network-or-api-layer}

각 파티션 내에 AWS Direct Connect를 프로비저닝합니다. 상용 파티션의 Direct Connect 연결 또는 Direct Connect 게이트웨이는 소버린 파티션으로 확장할 수 없으며, 소버린 파티션에는 자체 Direct Connect 거점(Point of Presence)이 있습니다. 소버린 파티션의 전용 네트워킹 계정에서 Direct Connect를 종료하고, AWS RAM으로 공유된 Transit Gateway를 통해 워크로드 VPC에 연결을 공유합니다. 온프레미스 네트워크가 이미 상용 파티션에 연결되어 있다면, 별도의 가상 인터페이스나 연결 또는 Site-to-Site VPN을 사용하여 소버린 파티션에도 연결합니다. 공유 Direct Connect 게이트웨이를 통해 두 파티션을 연결하려 하지 마세요.

워크로드가 다른 파티션에 접근해야 하는 경우, 네트워크 또는 API 계층에서만 의도적으로 연결합니다. 공식적으로 지원되는 옵션은 인터넷을 통한 TLS, 인터넷을 통한 Site-to-Site VPN, 온프레미스 라우터 또는 파트너 거점을 통한 Direct Connect입니다.

| 옵션 | 선택 시점 | 트레이드오프 |
| --- | --- | --- |
| **퍼블릭 엔드포인트 간 애플리케이션 계층 TLS** | TLS를 자체적으로 종료할 수 있는 워크로드 간 API 트래픽. 운영이 가장 간단합니다 | 양쪽 모두 퍼블릭 엔드포인트를 노출하며, 애플리케이션이 암호화를 담당합니다. 경로는 일반적으로 AWS 백본에 유지되지만, 소버린 파티션은 백본 없이 자체 인터넷 공급자를 사용하여 운영될 수 있으므로 프라이버시나 지연 시간을 위해 해당 경로에 의존하지 마세요 |
| **파티션 간 Site-to-Site VPN** | 애플리케이션이 TLS를 자체 종료할 수 없거나, 암호화된 프라이빗 오버레이가 필요한 경우 | AWS는 두 AWS 게이트웨이 간 VPN을 지원하지 않으므로, 한쪽 끝은 직접 운영하는 Amazon EC2의 서드파티 가상 어플라이언스가 됩니다. 터널당 처리량은 [VPN 할당량](https://docs.aws.amazon.com/vpn/latest/s2svpn/vpn-limits.html)의 제한을 받으므로, Transit Gateway에서 ECMP를 사용하여 처리량을 집계하세요. TLS 옵션과 동일한 퍼블릭 경로를 사용합니다 |
| **온프레미스 또는 파트너 거점을 통한 Direct Connect** | 트래픽이 프라이빗하고 예측 가능한 경로를 유지해야 하는 경우 | 각 파티션에 연결이 필요하고 파티션 간 라우팅 경로가 필요하며, 이에 따른 연결 및 공급자 비용이 발생합니다 |

IAM 자격 증명은 파티션 간에 사용할 수 없으므로, 파티션별로 별도의 자격 증명을 사용합니다. 파티션 간 역할 위임(cross-partition role assumption)을 설계하지 말고, 소버린 파티션을 기존 Cloud WAN 또는 Transit Gateway 설계의 추가 리전으로 취급하지 마세요. VPN 또는 Direct Connect를 통해 파티션 간에 라우팅하는 경우, 각 파티션이 자체 IPAM을 운영하고 서로의 할당을 볼 수 없으므로 두 파티션의 IPv4 및 IPv6 프리픽스를 하나의 주소 계획에서 할당합니다. [AWS 유럽 소버린 클라우드와 상용 파티션 간 연결 패턴](https://builder.aws.com/content/39IQ7P5k9lFISRIcglYzdSbSHJU/connectivity-patterns-between-aws-european-sovereign-cloud-and-aws-commercial-partition) 게시물에서는 대역폭 제한 및 비용을 포함하여 Transit Gateway Connect를 사용하는 트랜짓 VPC 등 각 옵션을 자세히 설명합니다.

***핵심 인사이트:*** *파티션은 허브, 하이브리드 연결, 로깅을 공유하지 않습니다. 각 파티션에 개별적으로 프로비저닝하고, 별도의 자격 증명을 사용하여 네트워크 또는 API 계층에서만 파티션을 연결하세요.*

### 문서 {#documentation}

<div class="grid cards" markdown>

*   :material-post: **AWS 유럽 소버린 클라우드에서 보안 랜딩 존 설계**

    ---

    파티션 경계, 경계를 넘을 수 없는 항목, 소버린 파티션 내에서 Direct Connect를 종료하는 방법을 설명합니다.

    [:octicons-arrow-right-24: AWS Security Blog](https://aws.amazon.com/blogs/security/architecting-a-secure-landing-zone-in-the-aws-european-sovereign-cloud)

*   :material-post: **AWS 유럽 소버린 클라우드를 활용한 소버린 페일오버 설계**

    ---

    파티션 간 아키텍처와 파티션 연결을 위한 세 가지 공식 방법을 설명합니다.

    [:octicons-arrow-right-24: AWS Architecture Blog](https://aws.amazon.com/blogs/architecture/sovereign-failover-design-for-digital-sovereignty-using-the-aws-european-sovereign-cloud)

*   :material-file-document: **AWS 유럽 소버린 클라우드 개요**

    ---

    소버린 파티션의 설계 접근 방식 및 서비스 범위를 설명합니다.

    [:octicons-arrow-right-24: 백서](https://docs.aws.amazon.com/whitepapers/latest/overview-aws-european-sovereign-cloud/design-approach.html)

</div>

## 하이브리드 및 멀티 클라우드 스택 구축 {#building-your-hybrid-and-multi-cloud-stack}

실제 하이브리드 및 멀티 클라우드 아키텍처는 이러한 서비스들을 조합하여 구성하며, 각 서비스는 가장 큰 가치를 제공하는 계층에서 동작합니다.

이 페이지에서 다루는 서비스들은 서로 경쟁하는 대안이 아니라 상호 보완적인 계층입니다.

![세 가지 계층으로 구성된 하이브리드 및 멀티 클라우드 스택: 클라이언트 통신(Verified Access, Client VPN), 멀티 클라우드(AWS Interconnect - multicloud, 파트너 기반), 하이브리드 연결(Direct Connect, AWS Interconnect - last mile, Site-to-Site VPN, SD-WAN)](../assets/connectivity/hybrid-stack.png)
/// caption
하이브리드 및 멀티 클라우드 스택 — [Drawio 소스](../assets/connectivity/hybrid-stack.drawio)
///

### 신규 환경 {#new-environments}

처음부터 하이브리드 및 멀티 클라우드 연결을 구축하는 조직은 첫날부터 가장 잘 확장되는 패턴을 도입할 수 있습니다.

1. **온프레미스 경로 및 복원력**: Direct Connect 게이트웨이를 통해 Transit Gateway 또는 AWS Cloud WAN 코어 네트워크에 종단되는 AWS Direct Connect를 Resiliency Toolkit의 최대 복원력 모델(여러 위치 및 공급자에 걸친 다중 연결)로 설계합니다. 복원력은 단일 Direct Connect와 VPN 폴백을 조합하는 방식이 아닌, 다중 Direct Connect 연결을 통해 확보합니다.
2. **가용한 경우 관리형 온프레미스 경로 활용**: 지원되는 네트워크 공급자와 연결된 메트로 내 사이트에는 AWS Interconnect - last mile을 사용하며, 이는 Direct Connect 연결과 동일한 Direct Connect 게이트웨이에 연결할 수 있습니다.
3. **가치가 있는 곳에 VPN 활용**: Direct Connect가 아직 없는 빠른 시작 사이트, 단기 연결, 또는 MACsec을 사용할 수 없을 때 Direct Connect 위에 IPsec 오버레이로 동일한 Transit Gateway 또는 AWS Cloud WAN에서 AWS Site-to-Site VPN을 사용합니다.
4. **멀티 클라우드**: 링크 용량을 산정하기 전에 불필요한 클라우드 간 데이터 이동을 최소화한 후, 지원되는 경우 AWS Interconnect - multicloud를 사용합니다. AWS Interconnect 커버리지가 아직 없는 경우에만 파트너 기반 Direct Connect 또는 클라우드 간 Site-to-Site VPN을 사용합니다.
5. **SD-WAN 통합**: 조직이 이미 지사 전반에 SD-WAN을 운영하고 있으며 해당 오버레이를 AWS로 확장하려는 경우 Transit Gateway Connect 또는 Cloud WAN Connect 어태치먼트를 사용합니다.
6. **애플리케이션 액세스**: AWS Verified Access 및 AWS Client VPN 가이드는 [원격 액세스](remote-access.md)를 참조하세요.

### 기존 환경 {#existing-environments}

확립된 하이브리드 패턴을 운영 중인 조직은 교체할 필요 없이 작동하는 기반을 보유하고 있습니다.

1. **AWS Direct Connect**는 계속해서 기반으로 유지됩니다. 회선이 Transit Gateway 또는 AWS Cloud WAN이 아닌 가상 프라이빗 게이트웨이에 종단되어 있다면, 환경이 성장함에 따라 Direct Connect 게이트웨이를 통해 허브로 통합하는 것을 검토하세요.
2. **AWS Interconnect - last mile**은 연결된 모든 가상 프라이빗 게이트웨이 또는 Transit Gateway가 Interconnect의 로컬 리전에 있는 경우 기존 Direct Connect 게이트웨이에 연결할 수 있습니다. Cloud WAN 연결에는 이러한 제한이 없습니다.
3. **AWS Site-to-Site VPN**은 완전히 지원됩니다. 높은 처리량이 필요한 사이트에는 Large 터널을 고려하세요. 원거리 사이트에 Accelerated VPN을 적용하려면 Transit Gateway에 새 연결을 생성하고 고객 게이트웨이를 이전해야 합니다. 기존 연결에는 가속을 활성화할 수 없기 때문입니다.
4. **다른 클라우드로의 파트너 기반 Direct Connect**는 계속 작동하며 그 자체를 위해 제거할 필요는 없습니다. 크로스 커넥트를 갱신하거나 용량을 늘리기 전에 현재 클라우드 간 트래픽 흐름을 검토하고 반복되거나 사용되지 않는 전송을 제거하세요. 새로운 멀티 클라우드 쌍이나 기존 크로스 커넥트 갱신 시점에는 AWS Interconnect - multicloud를 검토하세요.
5. **Transit Gateway Connect의 SD-WAN 통합**은 멀티 리전 관리 복잡성이 증가할 때 Cloud WAN으로 점진적으로 마이그레이션할 수 있습니다. Cloud WAN은 기존 Transit Gateway와 피어링하므로 SD-WAN 트래픽을 한 번에 모두 이전할 필요가 없습니다.
6. **AWS Client VPN**은 마이그레이션 중에 AWS Verified Access와 공존할 수 있습니다. 권장 마이그레이션 경로는 [원격 액세스](remote-access.md)를 참조하세요.
