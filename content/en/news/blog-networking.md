---
hide:
  - toc
---
# AWS Networking & Content Delivery Blog

Posts from the [AWS Networking & Content Delivery Blog](https://aws.amazon.com/blogs/networking-and-content-delivery/), summarized weekly (every Friday) with a focus on recent articles. Follow each link for the original article. Most recent items appear first.

<!-- NEWS:INSERT -->

## 2026-12-19 · Weekly summary

- **[Peco Foods Extends Zero Trust to AWS with Amazon VPC SSE Connect and Cisco](https://aws.amazon.com/blogs/networking-and-content-delivery/peco-foods-extends-zero-trust-to-aws-with-amazon-vpc-sse-connect-and-cisco/)** — Peco Foods, a multi-site food producer operating 23+ SD-WAN sites, extended Zero Trust to its AWS workloads by integrating Amazon VPC SSE Connect with Cisco Secure Access. This post details how a single Zero Trust policy can be consistently applied across users, branch offices, and AWS workloads without replacing existing SD-WAN infrastructure.

## 2026-12-16 · Weekly summary

- **[Introducing AWS Cloud WAN Dry Run](https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-aws-cloud-wan-dry-run/)** — AWS Cloud WAN Dry Run lets you preview how a core network policy change affects routing before it goes live. The post walks through two practical scenarios: detecting route leaks when connecting an AWS Transit Gateway network, and controlling where service insertion inspects traffic across Regions.

## 2026-12-15 · Weekly summary

- **[Introducing Amazon VPC SSE Connect for AWS Transit Gateway and AWS Cloud WAN](https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-amazon-vpc-sse-connect-for-aws-transit-gateway-and-aws-cloud-wan/)** — Amazon VPC SSE Connect integrates your preferred Security Service Edge (SSE) provider into your AWS network via a single attachment on AWS Transit Gateway or AWS Cloud WAN. This allows branch offices, remote users, and VPC workloads to be governed under a unified security policy through the SSE provider.

## 2026-12-09 · Weekly summary

- **[How Showpad simplified multi-account networking with Amazon VPC Lattice](https://aws.amazon.com/blogs/networking-and-content-delivery/how-showpad-simplified-multi-account-networking-with-amazon-vpc-lattice/)** — Showpad replaced a complex multi-account networking architecture built on AWS Transit Gateway, Network Load Balancers, and VPC endpoints with Amazon VPC Lattice. The migration standardized service-to-service authentication using AWS SigV4, reduced infrastructure costs, and enabled isolated preview environments across more than 100 AWS accounts.

## 2026-12-08 · Weekly summary

- **[Simplifying network operations with AWS Ops Agent for Networking](https://aws.amazon.com/blogs/networking-and-content-delivery/simplifying-network-operations-with-aws-ops-agent-for-networking/)** — AWS Ops Agent for Networking is now in preview, enabling network connectivity understanding, security, resiliency, and root-cause analysis across multiple accounts and Regions from a single agent. This post explains how the networking specialist works and how to get started.
- **[Introducing public DNS fallback for Amazon Route 53 private hosted zones](https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-public-dns-fallback-for-amazon-route-53-private-hosted-zones/)** — Amazon Route 53 private hosted zones now support public DNS fallback, allowing names not found in the private zone to resolve via public DNS instead of returning NXDOMAIN. This post covers how the feature integrates with VPC Resolver and Resolver DNS Firewall, and walks through a split-horizon DNS test scenario.
- **[Introducing Amazon EC2 at the Edge: High-performance networking for packet-intensive workloads (Gated Preview)](https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-amazon-ec2-at-the-edge-high-performance-networking-for-packet-intensive-workloads-gated-preview/)** — Amazon EC2 at the Edge is now in gated preview, allowing EC2 instances to run in AWS edge locations just one hop from internet transit providers for packet-intensive workloads. Purpose-built M8iden-edge instances deliver up to 100 million packets per second and 100 Gbps of throughput per instance.

## 2026-11-24 · Weekly summary

- **[How Amazon CloudFront Helped Deliver Grand Theft Auto VI to Players](https://aws.amazon.com/blogs/networking-and-content-delivery/how-amazon-cloudfront-helped-deliver-grand-theft-auto-vi-to-players/)** — Amazon CloudFront powered the global launch of Grand Theft Auto VI on November 19, 2026, handling massive traffic spikes over 18 hours as players worldwide downloaded the game after a 13-year wait. This case highlights CloudFront's ability to reliably deliver large-scale game content at launch.

## 2026-11-21 · Weekly summary

- **[Writing AWS WAF Policies for WebBotAuth Bots Registered with AWS Agent Registry](https://aws.amazon.com/blogs/networking-and-content-delivery/writing-aws-waf-policy-for-webbotauth-bots-registered-with-aws-agent-registry/)** — AWS WAF Bot Control labels WebBotAuth bots registered with AWS Agent Registry, enabling you to write Web ACL rules that allow, block, or rate-limit bots based on their verified outcome and registered identity.

## 2026-11-20 · Weekly summary

- **[Introducing mTLS for Network Load Balancer](https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-mtls-for-network-load-balancer/)** — Network Load Balancer now natively offloads mutual TLS (mTLS), enabling trust store attachment, certificate revocation list validation, and client certificate filtering by CN, OU, or SPIFFE ID. Connections can be monitored through access logs and Amazon CloudWatch metrics.
- **[Introducing policy-based routing for AWS Transit Gateway](https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-policy-based-routing-for-aws-transit-gateway/)** — Policy-based routing (PBR) for AWS Transit Gateway classifies traffic by its 5-tuple—source and destination IP, port, and protocol—and directs each class to a different route table, enabling fine-grained traffic control beyond destination-only routing. The post covers how PBR works, console setup, and three practical use cases with a reference architecture.
- **[AWS Network Firewall proxy and native NAT Gateway integration](https://aws.amazon.com/blogs/networking-and-content-delivery/aws-network-firewall-proxy-and-native-nat-gateway-integration/)** — AWS Network Firewall can now act as an explicit proxy for HTTP/HTTPS traffic while inspecting all other traffic as a routed firewall, and it natively manages a NAT Gateway to centralize egress from both overlapping and non-overlapping source VPCs. This integration simplifies outbound security architectures by eliminating the need for separate NAT management.
- **[Fast failover with Amazon Route 53 Private Endpoint Health Checks](https://aws.amazon.com/blogs/networking-and-content-delivery/fast-failover-with-amazon-route-53-private-endpoint-health-checks/)** — Amazon Route 53 Private Endpoint Health Checks deliver native, fast DNS failover for private endpoints inside a VPC, removing the need for custom CloudWatch and Lambda control loops. The post walks through setup steps and resilience patterns enabled by this private-only health check capability.
- **[Introducing resource context for firewall policies with AWS Transit Gateway](https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-resource-context-for-firewall-policies-with-aws-transit-gateway/)** — AWS Transit Gateway now shares AWS resource context—including VPCs, subnets, security groups, and attachments—with third-party firewalls, enabling policy authoring based on resource organization rather than IP addresses. The post demonstrates how to create a Gateway Load Balancer network function attachment and enable context sharing.
- **[Connect business units with AWS Cloud WAN and Amazon VPC Lattice](https://aws.amazon.com/blogs/networking-and-content-delivery/connect-business-units-with-aws-cloud-wan-and-amazon-vpc-lattice/)** — AWS Cloud WAN and Amazon VPC Lattice can be used together to connect workloads across subsidiaries, divisions, and acquired business units that have overlapping IP ranges, firewall rule sprawl, and tightly coupled routing. The post presents three design patterns tailored to different operational models.

## 2026-11-19 · Weekly summary

- **[New Site-to-Site VPN connections will default to recommended cryptography](https://aws.amazon.com/blogs/networking-and-content-delivery/new-site-to-site-vpn-connections-will-default-to-recommended-cryptography/)** — Starting March 1, 2027, new AWS Site-to-Site VPN connections will default to recommended cryptographic algorithms only (IKEv2, AES256-GCM-16, SHA2-384, and Diffie-Hellman group 20), while existing connections remain unaffected. The post explains what changes, how to identify impacted tunnels, and how to audit and migrate before the deadline.
- **[Introducing network calls in Amazon CloudFront Functions](https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-network-calls-in-amazon-cloudfront-functions/)** — Amazon CloudFront Functions now supports network calls, enabling edge logic at every CloudFront location to fetch external data in addition to existing capabilities like request redirection, origin routing, and header modification. This significantly expands the scope of business logic that can be executed at the edge with low latency.
- **[Choosing the right network architecture for Amazon Bedrock AgentCore](https://aws.amazon.com/blogs/networking-and-content-delivery/choosing-the-right-network-architecture-for-amazon-bedrock-agentcore/)** — This post compares two Amazon Bedrock AgentCore options for accessing private resources in Amazon VPCs—AgentCore runtime VPC support and AgentCore Gateway with VPC Lattice—and provides guidance on selecting the right architecture based on access patterns and account structure. It is particularly relevant for enterprises scaling AI agents from pilot to production.
- **[Hybrid DNS with Amazon Route 53 Global Resolver for private connections on AWS Cloud WAN](https://aws.amazon.com/blogs/networking-and-content-delivery/hybrid-dns-with-amazon-route-53-global-resolver-for-private-connections-on-aws-cloud-wan/)** — Amazon Route 53 Global Resolver extends resilient anycast DNS resolution to on-premises and branch-office clients over AWS Cloud WAN private connections, with automatic multi-Region failover, per-segment DNS views, and centralized query logging—all without per-site configuration. This simplifies hybrid DNS architecture and improves resiliency across distributed environments.

## 2026-11-17 · Weekly summary

- **[Introducing 1:1 NAT on AWS Transit Gateway and AWS Cloud WAN](https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-11-nat-on-aws-transit-gateway-and-aws-cloud-wan/)** — AWS Transit Gateway and AWS Cloud WAN now support 1:1 NAT, enabling connectivity between networks with overlapping IP address spaces. Through native Regional Private NAT Gateway integration, each network is assigned a unique IP range without requiring renumbering or a separate NAT solution.
- **[Building a unidirectional edge layer for third-party connectivity on AWS with Amazon VPC Lattice](https://aws.amazon.com/blogs/networking-and-content-delivery/building-a-unidirectional-edge-layer-for-third-party-connectivity-on-aws-with-amazon-vpc-lattice/)** — By combining Amazon VPC Lattice and AWS PrivateLink, enterprises can exchange services with partners, vendors, and external platforms in both ingress and egress directions without establishing a routed network path. This approach enables secure third-party connectivity while avoiding the broader exposure that comes with bidirectional network connectivity.

## 2026-11-14 · Weekly summary

- **[Monitoring global traffic with AWS Cloud WAN Flow Logs](https://aws.amazon.com/blogs/networking-and-content-delivery/monitoring-global-traffic-with-aws-cloud-wan-flow-logs/)** — AWS Cloud WAN Flow Logs capture flow-level traffic across your global network at the core network, edge, and attachment scopes, and can publish logs to Amazon CloudWatch Logs, Amazon S3, or Amazon Data Firehose. The post covers how to query and analyze cross-segment and cross-Region traffic and drops using Amazon Athena and CloudWatch Logs Insights.

## 2026-11-10 · Weekly summary

- **[Authenticate external gRPC clients with Amazon VPC Lattice](https://aws.amazon.com/blogs/networking-and-content-delivery/authenticate-external-grpc-clients-with-amazon-vpc-lattice/)** — This post addresses the gap between external gRPC clients using JWTs and Amazon VPC Lattice's reliance on SigV4 signatures by building an ingress layer where an Application Load Balancer validates JWTs and an Amazon ECS proxy translates that identity into SigV4. The approach enforces per-service authorization via VPC Lattice auth policies while preserving end-to-end gRPC over HTTP/2.

## 2026-11-06 · Weekly summary

- **[Introducing device posture assessment for AWS Client VPN](https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-device-posture-assessment-for-aws-client-vpn/)** — AWS Client VPN now supports device posture assessment, allowing administrators to register a device trust provider (CrowdStrike, Jamf, or JumpCloud), write a Cedar policy, and enforce device health as a condition of tunnel access at connect time and throughout the session. Shadow mode and connection logs enable safe policy testing before enforcement.
- **[Introducing tunnel endpoints for private access to network segments](https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-tunnel-endpoints-for-private-access-to-network-segments/)** — Tunnel endpoints, a new VPC endpoint type powered by AWS PrivateLink, enable an application in one VPC to privately access an entire CIDR block range in another VPC. The network owner shares the CIDR block once, making all current and future resources within that range reachable without additional configuration.

## 2026-11-04 · Weekly summary

- **[Introducing change-based throttling for Amazon Route 53 APIs](https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-change-based-throttling-for-amazon-route-53-apis/)** — Amazon Route 53 now applies change-based throttling and has doubled its default API request rate from 5 to 10 requests per second. The post explains the new per-account model with separate request-rate and change-throughput limits, along with best practices for automating DNS management at scale.
- **[Use Bring Your Own ASN (BYOASN) to enforce data sovereignty on AWS Direct Connect public VIFs](https://aws.amazon.com/blogs/networking-and-content-delivery/use-bring-your-own-asn-byoasn-to-enforce-data-sovereignty-on-aws-direct-connect-public-vifs/)** — SaaS providers can assign a distinct ASN per Region on AWS Direct Connect public VIFs using BYOASN, giving end customers a standard BGP AS_PATH signal to enforce data sovereignty without relying on fragile per-Region prefix lists.
- **[Securing autonomous fleet communications at scale with mTLS over QUIC using Network Load Balancer passthrough](https://aws.amazon.com/blogs/networking-and-content-delivery/securing-autonomous-fleet-communications-at-scale-with-mtls-over-quic-using-network-load-balancer-passthrough/)** — This post shows how to architect end-to-end mutual TLS (mTLS) authentication over QUIC using AWS Network Load Balancer passthrough mode, routing QUIC traffic to quic-go server pods on Amazon EKS via the AWS Load Balancer Controller with per-device certificate authentication for latency-sensitive fleet workloads such as autonomous drones.

## 2026-10-30 · Weekly summary

- **[Designing a Geo-Segmented AWS Cloud WAN with Service Insertion](https://aws.amazon.com/blogs/networking-and-content-delivery/designing-geo-segmented-aws-cloud-wan-with-service-insertion/)** — This post presents a deployable four-segment, multi-Region AWS Cloud WAN reference architecture that keeps regional traffic in-region for data residency while enabling centralized security inspection across geographies. It covers geo-restricted segments combined with Network Function Groups, along with dual-hop versus single-hop trade-offs and key NFG constraints.

## 2026-10-27 · Weekly summary

- **[Your AWS Networking and Content Delivery Guide to re:Invent 2026](https://aws.amazon.com/blogs/networking-and-content-delivery/your-aws-networking-and-content-delivery-guide-to-reinvent-2026/)** — The AWS Networking and Content Delivery (CDN) team has released a guide for re:Invent 2026, taking place November 30 through December 4 in Las Vegas, Nevada. The five-day event offers sessions covering the future direction of cloud networking.

## 2026-10-21 · Weekly summary

- **[Use private domain-name targets with Amazon VPC Lattice](https://aws.amazon.com/blogs/networking-and-content-delivery/use-private-domain-name-targets-with-amazon-vpc-lattice/)** — VPC Lattice now supports private domain-name targets, allowing resource configurations to point to names that resolve only within a Route 53 private hosted zone or an on-premises DNS server. The post covers how to select a DNS resolution type and source, and walks through two deployment patterns for sharing a private service across accounts.

## 2026-10-20 · Weekly summary

- **[How Amazon CloudFront Secures and Accelerates the AWS MCP Server](https://aws.amazon.com/blogs/networking-and-content-delivery/how-amazon-cloudfront-secures-and-accelerates-the-aws-mcp-server/)** — The AWS MCP Server runs in production behind Amazon CloudFront, leveraging more than 750 Points of Presence to handle millions of tool calls per month from hundreds of thousands of AWS accounts, with CloudFront delivering both security and performance acceleration at the edge.

## 2026-10-08 · Weekly summary

- **[Cross-account canary routing with Amazon VPC Lattice and Amazon API Gateway](https://aws.amazon.com/blogs/networking-and-content-delivery/cross-account-canary-routing-with-amazon-vpc-lattice-and-amazon-api-gateway/)** — When migrating a monolith to microservices across separate AWS accounts, this post explains how to combine Amazon VPC Lattice and Amazon API Gateway to shift a precise slice of live traffic to a new service in a different account. The approach enables safe, incremental migration while preserving per-account isolation and independent ownership.

## 2026-10-07 · Weekly summary

- **[Provisioning AWS Interconnect – Multicloud with the Kiro Agentic IDE](https://aws.amazon.com/blogs/networking-and-content-delivery/provisioning-aws-interconnect-multicloud-with-the-kiro-agentic-ide/)** — This post explores how to use the Kiro agentic IDE to provision private multicloud interconnects between AWS and other cloud providers such as Google Cloud, Microsoft Azure, and Oracle Cloud Infrastructure. It addresses the increasingly common scenario where workloads span multiple clouds due to acquisitions or legacy footprints, and shows how agentic tooling can streamline the network engineer's connectivity workflow.

## 2026-10-06 · Weekly summary

- **[Powering predictable costs with AWS Direct Connect flat-rate pricing](https://aws.amazon.com/blogs/networking-and-content-delivery/powering-predictable-costs-with-aws-direct-connect-flat-rate-pricing/)** — AWS Direct Connect now offers a flat-rate pricing option, allowing organizations to maintain consistent networking costs regardless of data transfer volume, similar to traditional leased lines and MPLS links. This makes it a compelling choice for organizations seeking on-premises-style cost predictability after migrating to the cloud.
- **[Protect MCP Endpoints at the Edge with Amazon CloudFront and AWS WAF](https://aws.amazon.com/blogs/networking-and-content-delivery/protect-mcp-endpoints-at-the-edge-with-amazon-cloudfront-and-aws-waf/)** — AWS WAF combined with Amazon CloudFront provides a practical way to secure and observe Model Context Protocol (MCP) endpoints at the edge, as MCP has become the standard communication protocol for AI agents. The 2026-07-28 MCP revision redesigned the protocol as stateless, making edge-based protection via CloudFront and WAF more straightforward to implement.

## 2026-10-01 · Weekly summary

- **[Simplify VPC Flow Logs with EC2 Resource Tags and Next-Hop Metadata](https://aws.amazon.com/blogs/networking-and-content-delivery/simplify-vpc-flow-logs-with-ec2-resource-tags-and-next-hop-metadata/)** — Version 11 of Amazon VPC Flow Logs introduces EC2 resource tags and next-hop metadata fields, enabling simplified network traffic analysis without the need to build custom enrichment pipelines.

## 2026-09-29 · Weekly summary

- **[Routing UDP Traffic to On-Premises Network Load Balancer Targets](https://aws.amazon.com/blogs/networking-and-content-delivery/routing-udp-to-on-premises-network-load-balancer-targets/)** — This post explains how workloads remaining on premises—such as virtual desktop gateways and IPsec VPN headends—can leverage the AWS global network by routing UDP traffic through a Network Load Balancer to on-premises targets.

## 2026-09-26 · Weekly summary

- **[AI Best Practices for AWS Network Operations with AI Agents and MCP](https://aws.amazon.com/blogs/networking-and-content-delivery/ai-best-practices-for-aws-network-operations-with-ai-agents-and-mcp/)** — This post outlines best practices for using AI Agents and the Model Context Protocol (MCP) to enable intelligent, automated event response in AWS network operations, covering AWS DevOps Agent and Amazon Bedrock AgentCore for 24/7 ops teams as well as agentic diagnostics for individual engineers during development and triage.

## 2026-09-17 · Weekly summary

- **[Choosing the right inspection architecture for AWS Network Firewall](https://aws.amazon.com/blogs/networking-and-content-delivery/choosing-the-right-inspection-architecture-for-aws-network-firewall/)** — AWS Network Firewall now offers three deployment patterns—Traditional Inspection VPC, Multiple VPC Endpoints (launched May 2025), and Transit Gateway Native Attachment (launched July 2025)—and this post helps networking teams select the right architecture for compliance, threat detection, and traffic filtering in multi-VPC, multi-account environments.

## 2026-09-09 · Weekly summary

- **[How AWS unified its routing control plane to improve network availability and performance](https://aws.amazon.com/blogs/networking-and-content-delivery/how-aws-unified-its-routing-control-plane-to-improve-network-availability-and-performance/)** — AWS unified its routing control plane across 39 Regions, 123 Availability Zones, and over 750 Points of Presence to improve the availability and performance of its border network. The post explains the motivation and networking implications of this consolidation, which affects all traffic paths including API calls, Amazon CloudFront streaming, and Amazon Route 53 resolution.

## 2026-09-05 · Weekly summary

- **[When and How to Centralize AWS PrivateLink Interface Endpoints with Amazon VPC Lattice](https://aws.amazon.com/blogs/networking-and-content-delivery/when-and-how-to-centralize-aws-privatelink-interface-endpoints-with-amazon-vpc-lattice/)** — In large multi-account AWS environments, provisioning the same AWS PrivateLink interface endpoints separately in each Amazon VPC leads to increased costs, inconsistent endpoint policies, and operational overhead. Centralizing endpoints with Amazon VPC Lattice addresses these challenges by enabling consistent policy management and reducing redundant provisioning across VPCs and accounts.

## 2026-09-03 · Weekly summary

- **[Reduce Traffic Interruptions with Gateway Load Balancer TCP Reset](https://aws.amazon.com/blogs/networking-and-content-delivery/reduce-traffic-interruptions-with-gateway-load-balancer-tcp-reset/)** — Previously, when a firewall or security appliance behind a Gateway Load Balancer (GWLB) failed, TCP connections could hang for minutes while retry and exponential backoff mechanisms ran their course. The new TCP Reset feature allows GWLB to immediately send TCP RST packets upon failure, significantly reducing traffic interruption time.

## 2026-09-01 · Weekly summary

- **[Implementing Encryption in Transit Across Connectivity Patterns with VPC Encryption Controls](https://aws.amazon.com/blogs/networking-and-content-delivery/implementing-encryption-in-transit-across-connectivity-patterns-with-vpc-encryption-controls/)** — This post explains how to use VPC Encryption Controls to consistently enforce encryption in transit across various network paths, including Amazon EC2 instance fleets. Security and compliance teams can apply policies that block unencrypted traffic between any two nodes, strengthening network security governance.
- **[AWS and Microsoft Azure Collaborate to Expand Multicloud Networking](https://aws.amazon.com/blogs/networking-and-content-delivery/aws-and-microsoft-azure-collaborate-to-expand-multicloud-networking/)** — AWS and Microsoft Azure have announced a collaboration to simplify high-performance private connectivity between the two clouds, making multicloud networking more accessible. This initiative significantly reduces the complex, time-consuming provisioning process that previously required navigating multiple connectivity providers and physical infrastructure.

## 2026-08-27 · Weekly summary

- **[Building Multi-Region Active-Active Architectures with CloudFront VPC Origins and Advanced Routing](https://aws.amazon.com/blogs/networking-and-content-delivery/building-multi-region-active-active-architectures-with-cloudfront-vpc-origins-and-advanced-routing/)** — This post explores how to build a multi-region active-active architecture using Amazon CloudFront VPC Origins (launched November 2024), covering advanced traffic routing, session consistency, and automated failover to maintain regional availability.

## 2026-08-25 · Weekly summary

- **[CloudFront Functions Unified Logging](https://aws.amazon.com/blogs/networking-and-content-delivery/cloudfront-functions-unified-logging/)** — CloudFront Functions now supports unified logging to Amazon CloudWatch Logs, allowing developers to view function execution details—such as token validation results and origin response headers—in a single location. This improvement addresses the observability gap that previously required collecting logs from multiple sources like CloudFront Realtime Logs.
- **[Shared DNS Views for Multi-Account Environments with Amazon Route 53 Global Resolver](https://aws.amazon.com/blogs/networking-and-content-delivery/shared-dns-views-for-multi-account-environments-with-amazon-route-53-global-resolver/)** — Amazon Route 53 Global Resolver's DNS views feature enables networking teams to maintain centralized control over shared name resolution while allowing application teams to independently manage their own DNS records across multi-account architectures. This capability helps organizations strike the right balance between central governance and team autonomy in complex DNS environments.

## 2026-08-22 · Weekly summary

- **[Gain Visibility into Client-Side Network Failures with NEL](https://aws.amazon.com/blogs/networking-and-content-delivery/gain-visibility-into-client-side-network-failures-with-nel/)** — Network Error Logging (NEL) enables you to capture client-side network failures—such as DNS resolution errors and TCP timeouts—that never appear in server logs. This provides meaningful observability into connectivity issues on shared infrastructure like CDNs that are otherwise difficult to attribute to a specific origin.

## 2026-08-15 · Weekly summary

- **[Zero-trust networking for agentic AI with Amazon VPC Lattice](https://aws.amazon.com/blogs/networking-and-content-delivery/zero-trust-networking-for-agentic-ai-with-amazon-vpc-lattice/)** — This post explores how Amazon VPC Lattice can enable AI agents to securely access sensitive data residing in private Amazon VPCs without internet exposure, using a zero-trust networking architecture. It addresses the limitations of traditional networking approaches by implementing identity-aware access control tailored for agentic AI workloads.

## 2026-08-14 · Weekly summary

- **[Introducing the Next-Generation AWS VPN Client with CLI Support and Admin Controls](https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-the-next-generation-aws-vpn-client-with-cli-support-and-admin-controls/)** — AWS has announced a next-generation AWS VPN Client rebuilt from the ground up on OpenVPN3, introducing a fully functional CLI and enterprise administrative controls. The new client maintains full backward compatibility with existing AWS Client VPN endpoints while enabling greater automation and improved security posture for enterprises.

## 2026-08-12 · Weekly summary

- **[Deployment Models for AWS Network Firewall: Transit Gateway Attachment and Multiple VPC Endpoints](https://aws.amazon.com/blogs/networking-and-content-delivery/deployment-models-for-aws-network-firewall-transit-gateway-attachment-and-multiple-vpc-endpoints/)** — This post explores two key deployment models for AWS Network Firewall—centralized inspection via Transit Gateway attachment and distributed deployment using multiple VPC endpoints—addressing the operational complexity of centralized designs and the cost and management challenges of per-VPC firewall deployments. Practical reference architectures are provided to help customers scale their firewall deployments effectively.

## 2026-08-11 · Weekly summary

- **[Building Real-Time Applications with WebSocket Using Amazon VPC Lattice](https://aws.amazon.com/blogs/networking-and-content-delivery/building-real-time-applications-with-websocket-using-amazon-vpc-lattice/)** — This post explores architecture patterns and traffic flows for implementing WebSocket connectivity through Amazon VPC Lattice services with TLS listeners and resources. It covers both East-West (intra-AWS) and North-South (Internet-to-AWS) connectivity scenarios, comparing the tradeoffs to help you choose the right approach for your workload.

## 2026-08-05 · Weekly summary

- **[Reintroducing Network Firewall Proxy for Secure Egress Connectivity](https://aws.amazon.com/blogs/networking-and-content-delivery/reintroducing-network-firewall-proxy-for-secure-egress-connectivity/)** — AWS Network Firewall is moving toward general availability as an explicit proxy, following customer feedback gathered during the re:Invent 2025 preview. This allows teams to control egress traffic using their existing Network Firewall security policies without managing a separate proxy product.
- **[Measuring Network Latency to an AWS Region Before Deployment](https://aws.amazon.com/blogs/networking-and-content-delivery/measuring-network-latency-to-aws-region-before-deployment/)** — This post explains how to measure actual network latency to AWS Regions before deployment, rather than relying solely on geographic proximity. In complex real-world scenarios, empirical latency measurements are essential for selecting the optimal Region.

## 2026-07-25 · Weekly summary

- **[How Amazon CloudFront Delivered Traffic for the FIFA World Cup 2026](https://aws.amazon.com/blogs/networking-and-content-delivery/how-amazon-cloudfront-delivered-traffic-for-the-fifa-world-cup-2026/)** — When Spain scored in extra time during the FIFA World Cup Final on July 19, tens of millions of streams surged simultaneously, and Amazon CloudFront handled over 117 Tbps of traffic at that moment. This case study illustrates how CloudFront's edge network absorbs massive, instantaneous traffic spikes during large-scale global events.
- **[Centralized VPC Inspection with Amazon VPC Route Server and AWS Transit Gateway](https://aws.amazon.com/blogs/networking-and-content-delivery/centralized-vpc-inspection-with-amazon-vpc-route-server-and-aws-transit-gateway/)** — This post presents a centralized inspection architecture where spoke VPC traffic is routed through AWS Transit Gateway to a dedicated inspection VPC, where firewall appliances examine it before forwarding. Amazon VPC Route Server simplifies dynamic route management within the inspection VPC, reducing the operational complexity of enforcing security at scale.

## 2026-07-23 · Weekly summary

- **[Protect Amazon Route 53 Domains During Account Lifecycle Events: Best Practices for Domain Governance in Multi-Account Organizations](https://aws.amazon.com/blogs/networking-and-content-delivery/protect-amazon-route-53-domains-during-account-lifecycle-events-best-practices-for-domain-governance-in-multi-account-organizations/)** — Failing to properly manage Amazon Route 53 registered domains during AWS account decommissioning can trigger website outages, email failures, and SSL certificate validation errors. This post outlines domain governance best practices to safeguard domains throughout the full account lifecycle in multi-account organizations.
- **[Selecting the Right AWS Private Connectivity Options: A Decision Framework](https://aws.amazon.com/blogs/networking-and-content-delivery/selecting-the-right-aws-private-connectivity-options-a-decision-framework/)** — With private connectivity choices now spanning AWS Direct Connect, AWS Direct Connect SiteLink, and AWS Interconnect, selecting the wrong option can result in over-provisioning, slow time to market, or costly rework. This post provides a structured decision framework to help identify the most suitable private connectivity option based on use case requirements.
- **[Consolidate Dual-Stack Architectures with Listener Rules for Network Load Balancer](https://aws.amazon.com/blogs/networking-and-content-delivery/consolidate-dual-stack-architectures-with-listener-rules-for-network-load-balancer/)** — AWS has launched listener rules for Network Load Balancer (NLB), enabling a single dual-stack NLB to route IPv6 client traffic to IPv6 targets and IPv4 client traffic to IPv4 targets based on source IP address type. The feature requires no protocol translation and fully preserves source IP for both address families, simplifying dual-stack architectures.

## 2026-07-22 · Weekly summary

- **[How Magnite Uses Amazon VPC Route Server and BGP to Build Dynamic Hybrid-Cloud Routing](https://aws.amazon.com/blogs/networking-and-content-delivery/how-magnite-uses-amazon-vpc-route-server-and-border-gateway-protocol-bgp-to-build-dynamic-hybrid-cloud-routing/)** — Magnite, the largest independent sell-side advertising company, leverages Amazon VPC Route Server and BGP to enable dynamic routing between AWS and its own data centers, handling over a trillion ad requests per day. This approach delivers deterministic traffic steering and fast failover, treating network behavior as a first-class part of the application.

## 2026-07-21 · Weekly summary

- **[Introducing the LBC Ingress-to-Gateway API Migration Toolkit](https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-the-lbc-ingress-to-gateway-api-migration-toolkit/)** — The new Ingress-to-Gateway API migration toolkit for AWS Load Balancer Controller (LBC) automates the error-prone process of rewriting annotations, path rules, and TLS configuration when moving from Ingress resources to the Gateway API. It provides a guided, validated migration path that reduces the risk of disrupting production traffic during the transition.

## 2026-07-18 · Weekly summary

- **[Building an Extranet on AWS: Secure, Scalable Partner Connectivity](https://aws.amazon.com/blogs/networking-and-content-delivery/building-extranet-on-aws-secure-scalable-partner-connectivity/)** — This post presents a secure, scalable, and resilient architecture pattern for modern extranet connectivity between external partners and AWS infrastructure, addressing common challenges such as overlapping IP address spaces, added costs, and communication inconsistencies. The reference architecture is designed to minimize the pitfalls typically encountered in conventional extranet designs.

## 2026-07-17 · Weekly summary

- **[Prevent VPN Traffic Leaks with Client VPN Route Enforcement in AWS Client VPN](https://aws.amazon.com/blogs/networking-and-content-delivery/prevent-vpn-traffic-leaks-with-client-vpn-route-enforcement-in-aws-client-vpn/)** — AWS Client VPN now supports Client VPN Route Enforcement, which prevents administrator-defined routes from being altered on connected client devices. This helps eliminate unintended traffic leaks and ensures routing integrity is maintained across remote access connections.

## 2026-07-16 · Weekly summary

- **[Setting Up Layer 2 Networking on Amazon EC2](https://aws.amazon.com/blogs/networking-and-content-delivery/setting-up-layer-2-networking-on-amazon-ec2/)** — This post explains how to run workloads that depend on Layer 2 network communication on Amazon EC2, even though Amazon VPC does not natively support L2 networking. It covers practical approaches for migrating L2-dependent workloads such as industrial control systems to AWS.
- **[Fine-Grained Amazon Route 53 Access with IAM Condition Keys (Part 3)](https://aws.amazon.com/blogs/networking-and-content-delivery/fine-grained-amazon-route-53-access-with-iam-condition-keys-part-3/)** — This third installment in the series continues exploring how IAM condition keys can enable fine-grained Amazon Route 53 access control for federated users in shared environments. The approach reduces operational overhead and avoids overly broad permissions that tend to grow as organizations scale.
- **[Private AI Agent with WebSocket Streaming over CloudFront VPC Origins and Next-Generation OpenSearch Serverless for Knowledge Retrieval](https://aws.amazon.com/blogs/networking-and-content-delivery/private-ai-agent-with-websocket-streaming-over-cloudfront-vpc-origins-and-the-next-generation-of-opensearch-serverless-for-knowledge-retrieval/)** — This post demonstrates how to build a private AI agent that combines WebSocket streaming via CloudFront VPC Origins with next-generation OpenSearch Serverless for knowledge retrieval, using partner contract review as a practical example. The architecture keeps sensitive documents private while enabling secure, real-time AI inference without exposing data to the public internet.

## 2026-07-14 · Weekly summary

- **[Automating CIDR Expansion: Reducing IP Exhaustion Downtime](https://aws.amazon.com/blogs/networking-and-content-delivery/automating-cidr-expansion-reducing-ip-exhaustion-downtime/)** — This post introduces a serverless automation solution that monitors Amazon VPC IP utilization and automatically adds secondary CIDRs with new subnets when exhaustion risk is detected. Built on AWS Lambda, Step Functions, and IPAM, it supports three operating modes—full IPAM management, IPAM for subnets only, or no IPAM—and can be deployed with a single SAM command.

## 2026-07-09 · Weekly summary

- **[How United Airlines Solved IP Exhaustion with Private NAT Gateway](https://aws.amazon.com/blogs/networking-and-content-delivery/how-united-airlines-solved-ip-exhaustion-with-private-nat-gateway/)** — United Airlines faced IP address exhaustion across hundreds of AWS VPCs and resolved it by adopting Private NAT Gateway, enabling cross-VPC communication even in overlapping CIDR environments while achieving the scalability needed for real-time flight operations.

## 2026-07-08 · Weekly summary

- **[Intelligent Failover Using AWS Lambda@Edge and Amazon DynamoDB](https://aws.amazon.com/blogs/networking-and-content-delivery/intelligent-failover-using-aws-lambdaedge-and-amazon-dynamodb/)** — This post presents an intelligent failover solution that dynamically redirects users to alternate endpoints during regional disruptions. By combining Lambda@Edge with DynamoDB, it maintains persistent user-endpoint relationships while ensuring high availability across regions.

## 2026-07-07 · Weekly summary

- **[How IAG Accelerated Service-to-Service Communication with Amazon VPC Lattice](https://aws.amazon.com/blogs/networking-and-content-delivery/how-iag-accelerated-service-to-service-communication-with-amazon-vpc-lattice/)** — Insurance Australia Group (IAG), the largest general insurer in Australia and New Zealand, adopted Amazon VPC Lattice to streamline microservice-to-microservice communication on its serverless digital engineering platform. The solution enabled unified networking patterns and consistent governance while simplifying and accelerating service-to-service connectivity.

## 2026-07-01 · Weekly summary

- **[Phased AWS Transit Gateway to AWS Cloud WAN Migration with Terraform and Network MCP Server](https://aws.amazon.com/blogs/networking-and-content-delivery/phased-aws-transit-gateway-to-aws-cloud-wan-migration-with-terraform-and-network-mcp-server/)** — This post outlines a six-phase Terraform approach for migrating from AWS Transit Gateway to AWS Cloud WAN across multiple Regions, using AWS Network MCP Server for validation. The structured phased method helps reduce operational risk during complex multi-Region network transitions.
- **[Intelligent VPN Observability: Decoding AWS Site-to-Site VPN Logs](https://aws.amazon.com/blogs/networking-and-content-delivery/intelligent-vpn-observability-decoding-aws-site-to-site-vpn-logs/)** — This post addresses the challenge of manually correlating BGP state transitions and IKE phase changes across hundreds of log entries when an AWS Site-to-Site VPN connection degrades. By automating log analysis to identify root causes such as prefix quota violations, AS path loops, or hold timer expiries, teams can significantly reduce recovery time.

## 2026-06-30 · Weekly summary

- **[AWS Cloud WAN Routing Policy: Real-World Global Network Scenarios – Part 2](https://aws.amazon.com/blogs/networking-and-content-delivery/aws-cloud-wan-routing-policy-real-world-global-network-scenarios-part-2/)** — This second installment builds on Part 1's introduction to AWS Cloud WAN routing policies, exploring real-world global network scenarios using the three core components—match conditions, actions, and route summarization—to fine-tune route propagation and path selection. It provides practical guidance for applying routing policies in complex multi-Region network environments.
- **[Extending NLB Health Checks for RADIUS Using an Amazon ECS Witness](https://aws.amazon.com/blogs/networking-and-content-delivery/extending-nlb-health-checks-for-radius-using-an-amazon-ecs-witness/)** — Standard Network Load Balancer health checks only verify RADIUS server reachability, not actual authentication capability, meaning a server with a failed identity store continues to receive traffic. This post presents an open-source reference solution that addresses this gap using a single Amazon ECS witness to run application-layer RADIUS probes and reconcile NLB target group membership directly.

## 2026-06-23 · Weekly summary

- **[VPC Resource Gateways: Implementation Patterns and Use Cases](https://aws.amazon.com/blogs/networking-and-content-delivery/vpc-resource-gateways-implementation-patterns-and-use-cases/)** — Introduces implementation patterns and use cases for VPC resource gateways when you need cross-VPC service connectivity in environments that don't fit the AWS PrivateLink provider-consumer model or that have overlapping IP address space. Covers how to solve complex networking problems that VPC peering or AWS Transit Gateway alone cannot address.
- **[Extending SD-WAN segmentation into AWS Cloud WAN – Part 2](https://aws.amazon.com/blogs/networking-and-content-delivery/extending-sd-wan-segmentation-into-aws-cloud-wan-part-2/)** — Part 2 of a two-part series on extending SD-WAN segmentation into AWS Cloud WAN. Building on the GRE-based Connect attachments from Part 1, it explains how to maintain strict network segmentation in multi-tenant and regulated environments, focusing on integrating SD-WAN with AWS cloud networks while meeting security and compliance requirements.
- **[Extending SD-WAN segmentation into AWS Cloud WAN – Part 1](https://aws.amazon.com/blogs/networking-and-content-delivery/extending-sd-wan-segmentation-into-aws-cloud-wan-part-1/)** — Part 1 of a two-part series showing how organizations in multi-tenant or regulated environments, or those running multiple business units, can deploy SD-WAN virtual appliances and extend network segmentation through AWS Cloud WAN. Covers an architecture that consolidates segmented environments under a single, scalable global network.
- **[Best practices for securing your IPv6 infrastructure on AWS using VPC Block Public Access](https://aws.amazon.com/blogs/networking-and-content-delivery/best-practices-for-securing-your-ipv6-infrastructure-on-aws-using-vpc-block-public-access/)** — Covers best practices and considerations for protecting private IPv6 resources on AWS while keeping connectivity models flexible. Explains how to use VPC Block Public Access to securely configure IPv6 network and application infrastructure.
- **[Securing zero trust access with AWS Verified Access and AWS Network Firewall](https://aws.amazon.com/blogs/networking-and-content-delivery/securing-zero-trust-access-with-aws-verified-access-and-aws-network-firewall/)** — Introduces a zero trust solution that combines AWS Verified Access and AWS Network Firewall to provide identity-based access control and fine-grained traffic inspection, addressing the excessive network access granted by traditional VPNs. Explains how to limit access to internal applications to the intended scope and strengthen security.
- **[Deploying internal DNS zones for internet-facing load balancers](https://aws.amazon.com/blogs/networking-and-content-delivery/deploying-internal-dns-zones-for-internet-facing-load-balancers/)** — Covers how to configure internal DNS using private hosted zones for internet-facing Elastic Load Balancing. Explains DNS deployment patterns suited to various ELB types including Network Load Balancer, Application Load Balancer, and Gateway Load Balancer.
- **[Extending AWS DevOps Agent network investigations with S3 logs and custom MCP on Amazon Bedrock AgentCore](https://aws.amazon.com/blogs/networking-and-content-delivery/extending-aws-devops-agent-network-investigations-with-s3-logs-and-custom-mcp-on-amazon-bedrock-agentcore/)** — Shows how, when a 502 error occurs on an AWS Application Load Balancer, to go beyond API-level investigation by connecting logs stored in Amazon S3 and a custom MCP to Amazon Bedrock AgentCore to analyze the root cause. Presents a practical approach to extending investigation scope with AI-based agents during networking incident response.
