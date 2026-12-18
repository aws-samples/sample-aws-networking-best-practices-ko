---
hide:
  - toc
---
# AWS Japan Tech Blog — Networking

Networking-related posts from the [AWS Japan Tech Blog](https://aws.amazon.com/jp/blogs/news/) (Japanese), summarized weekly (every Friday) with a focus on recent articles. Follow each link for the original article. Most recent items appear first.

<!-- NEWS:INSERT -->

## 2026-12-18 · Weekly summary

- **[Logging Strategies for Security Incident Response on AWS](https://aws.amazon.com/jp/blogs/news/logging-strategies-for-security-incident-response/)** — This post covers the logs to collect across each layer—account, OS and application, database, network, access, and serverless—for effective security incident response in AWS environments, along with guidance on enabling AWS CloudTrail, AWS Config, VPC Flow Logs, and Amazon CloudWatch Logs and their storage options. It also explains how to analyze logs using Amazon Athena and provides sample SQL queries useful for investigations.

## 2026-12-16 · Weekly summary

- **[Mathematically Verify Network Configurations with Automated Reasoning](https://aws.amazon.com/jp/blogs/news/using-mathematics-to-validate-network-configurations/)** — This article introduces a method for statically verifying network segmentation in large-scale WANs built with AWS Cloud WAN, using AWS's automated reasoning tool Tiros. By converting configurations from route tables, attachments, and policy documents into logical propositions, it validates the absence of unintended paths between segments across all modeled routes—without relying on packet sampling.

## 2026-12-09 · Weekly summary

- **[Introducing 1:1 NAT for AWS Transit Gateway and AWS Cloud WAN](https://aws.amazon.com/jp/blogs/news/introducing-11-nat-on-aws-transit-gateway-and-aws-cloud-wan/)** — AWS Transit Gateway and AWS Cloud WAN now integrate with Regional Private NAT Gateway to deliver managed 1:1 NAT. This enables static, stateless address translation for scenarios such as overlapping VPC CIDRs, multi-cloud connectivity conflicts, and duplicate CIDR advertisements from multiple partner VPNs—without requiring network renumbering or custom NAT solutions.

## 2026-11-28 · Weekly summary

- **[Introducing AWS Network Firewall Automated Internet Firewall Mode (Preview)](https://aws.amazon.com/jp/blogs/news/aws-network-firewall-introduces-automated-internet-firewall-mode-preview/)** — AWS Network Firewall's new automated internet firewall mode (preview) applies centrally defined rules at each VPC's internet gateway, with built-in NAT for outbound-only IPv4 connectivity. This eliminates the need to deploy per-VPC firewall endpoints or NAT gateways, simplifying network architecture.
- **[Introducing AWS Network Firewall Context-Aware Rules: Traffic Matching Based on AWS Resources Instead of IP Addresses](https://aws.amazon.com/jp/blogs/news/introducing-context-aware-rules-for-aws-network-firewall/)** — AWS Network Firewall now supports context-aware rules that match traffic based on source and destination AWS resources—such as VPCs, subnets, security groups, and Transit Gateway attachments—rather than IP addresses. This allows rules to automatically follow short-lived workloads like VPC-attached Lambda functions that scale out and change IPs frequently.
- **[Introducing AWS Network Firewall Next Generation Policy: Separate Engines for Access Control and Threat Prevention](https://aws.amazon.com/jp/blogs/news/introducing-aws-network-firewall-next-generation-policy/)** — AWS Network Firewall's Next Generation Policy separates the firewall engine for access control from the IPS engine for threat prevention, giving each its own independent rule capacity. Compared to Classic policies, this enables more flexible policy management by allowing domain allowlists and threat prevention to be configured and combined independently.

## 2026-11-27 · Weekly summary

- **[Introducing the New AWS WAF Security Analytics Dashboard: Investigate and Respond to Traffic Across All Protection Packs in a Single Page](https://aws.amazon.com/jp/blogs/news/introducing-the-new-aws-waf-security-analytics-dashboard/)** — The AWS WAF Security Analytics Dashboard lets you investigate and respond to traffic across all web ACLs, regional resources, and Amazon CloudFront distributions from a single global page. It supports dimensions such as hosts and labels, along with controls like filters and grouping, enabling use cases such as traffic spike investigation and rule tuning to reduce false positives.
- **[Simplify Onboarding with the Targeted Inspection Level of AWS WAF Bot Control](https://aws.amazon.com/jp/blogs/news/introducing-simplified-onboarding-for-aws-waf-bot-control-at-the-targeted-inspection-level/)** — The targeted inspection level of AWS WAF Bot Control now offers simplified onboarding and bot confidence levels (High, Medium, Low), allowing you to set actions per confidence tier instead of writing label rules. On Amazon CloudFront, a single toggle enables Targeted bot control, and automatic SDK integration often eliminates the need for application code changes.

## 2026-11-25 · Weekly summary

- **[Weekly Generative AI with AWS – Week of November 16, 2026](https://aws.amazon.com/jp/blogs/news/weekly-genai-20261116/)** — This week's edition covers 12 articles including a case study by BTM Co. on rebuilding a log analysis agent with Amazon Bedrock AgentCore, Reverse Spec Flow for generating AI-ready specs from existing code, the general availability of Kiro for VS Code, and VPC connectivity for cloud sessions. Service updates include 27 items such as OpenAI GPT-6.2 Astra/Sol on Amazon Bedrock, 5,000 free web searches in AgentCore, hybrid search for Amazon S3 Vectors, and voice cloning in Amazon Polly, along with 9 Kiro changelog entries.

## 2026-11-22 · Weekly summary

- **[Kiro Cloud Sessions Now Support Private Network Access](https://aws.amazon.com/jp/blogs/news/private-networks/)** — Kiro cloud sessions can now connect to administrator-configured VPCs, enabling access to resources within private networks that were previously unreachable. This extends cloud session connectivity beyond the public internet to internal network resources.

## 2026-11-17 · Weekly summary

- **[Weekly AWS – Week of November 9, 2026](https://aws.amazon.com/jp/blogs/news/aws-weekly-20261109/)** — This week's AWS roundup highlights the launch of next-generation firewall (NGFW) policies for AWS Network Firewall and the expansion of AWS Network Security Manager to the AWS European Sovereign Cloud and 31 additional regions. Other notable updates include Amazon S3 Access Points for Amazon FSx reaching more regions and AWS Secrets Manager gaining cross-account replication support.

## 2026-11-16 · Weekly summary

- **[Malware Analysis on AWS: Building a Secure Environment](https://aws.amazon.com/jp/blogs/news/malware-analysis-on-aws-setting-up-a-secure-environment/)** — This post covers how to build a secure, compliance-ready environment for malware analysis on AWS, leveraging Amazon VPC network isolation and egress traffic blocking, IAM permission boundaries, SCPs, and monitoring via Amazon GuardDuty and AWS CloudTrail. From a networking perspective, VPC-based network segmentation and outbound traffic restriction are highlighted as critical defense layers.

## 2026-11-13 · Weekly summary

- **[Securing Access to AWS Quick from Corporate Networks with AWS PrivateLink](https://aws.amazon.com/jp/blogs/news/securing-quick-access-from-corporate-networks-with-aws-privatelink/)** — This post explains how to connect AWS Quick to data sources behind corporate firewalls or on-premises environments without traversing the public internet. It covers a combined architecture using AWS PrivateLink-based VPC endpoints, VPC connectivity, and IAM Identity Center for identity-based access control.
- **[Embedding the AWS Quick Chat Agent into Enterprise Applications](https://aws.amazon.com/jp/blogs/news/embed-amazon-quick-suite-chat-agents-in-enterprise-applications/)** — AWS Quick's embedded chat feature enables interactive AI directly within existing enterprise applications. This post introduces a one-click deployable solution that securely embeds the AWS Quick chat agent into a corporate portal using Amazon CloudFront, Amazon Cognito, Amazon API Gateway, and AWS Lambda.

## 2026-11-09 · Weekly summary

- **[Weekly AWS – Week of November 2, 2026](https://aws.amazon.com/jp/blogs/news/aws-weekly-20261102/)** — This week's AWS updates include Amazon Textract adding Japanese language support in the Tokyo Region, Amazon Inspector supporting AMI vulnerability scanning, AWS Lambda supporting self-managed Kafka queues, and Amazon DynamoDB bulk put items reaching GA. From a networking perspective, Amazon CloudFront's support for quota increases via Service Quotas is a notable addition.
- **[Protecting Hybrid Workloads with Amazon Route 53 Resolver DNS Firewall](https://aws.amazon.com/jp/blogs/news/securing-hybrid-workloads-using-amazon-route-53-resolver-dns-firewall/)** — This post explains how to extend Amazon Route 53 Resolver DNS Firewall protection to on-premises workloads, enabling a unified DNS security policy across hybrid AWS environments. It covers DNS query flows for private connectivity via AWS Direct Connect and AWS Site-to-Site VPN, as well as centralized multi-account management using AWS Firewall Manager and AWS Security Hub.
- **[Introducing Route 53 Resolved IP Validation for AWS Network Firewall: Domain-Based Non-Web Traffic Control and SNI Spoofing Prevention](https://aws.amazon.com/jp/blogs/news/introducing-route-53-resolved-ip-validation-for-aws-network-firewall/)** — Released on October 21, 2026 at no additional cost, Route 53 Resolved IP Validation for AWS Network Firewall validates outbound connection destinations against IP addresses returned by Amazon Route 53 Resolver. This enables domain-name-based filtering of non-web traffic such as SFTP and SSH, and prevents SNI spoofing without requiring TLS inspection.
- **[Defending Against Advanced DNS Threats with Amazon Route 53 Resolver DNS Firewall](https://aws.amazon.com/jp/blogs/news/protect-against-advanced-dns-threats-with-amazon-route-53-resolver-dns-firewall/)** — DNS queries within Amazon VPC follow a unique path that bypasses controls such as security groups and AWS Network Firewall, making them susceptible to threats like DNS tunneling and domain generation algorithms (DGA). This post explains how to use Amazon Route 53 Resolver DNS Firewall Advanced for real-time detection, deploy recommended rule groups via AWS CloudFormation, and integrate with AWS Security Hub for comprehensive DNS security.

## 2026-11-03 · Weekly summary

- **[Designing Highly Available Oracle Database on Amazon EVS and FSx for ONTAP](https://aws.amazon.com/jp/blogs/news/architect-highly-available-oracle-database-on-amazon-evs-and-fsx-for-ontap/)** — This post explains how to migrate Oracle Database to AWS using Amazon Elastic VMware Service (Amazon EVS) and Amazon FSx for NetApp ONTAP while preserving existing VMware operational workflows. It covers how storage, compute, networking, and disaster recovery layers work together to achieve high availability, cross-Region DR, and sub-millisecond storage latency.

## 2026-10-29 · Weekly summary

- **[Securing MCP Endpoints at the Edge with Amazon CloudFront and AWS WAF](https://aws.amazon.com/jp/blogs/news/protect-mcp-endpoints-at-the-edge-with-amazon-cloudfront-and-aws-waf/)** — With MCP redesigned as a stateless HTTP request/response protocol, Layer 7 inspection, transformation, and optimization via AWS WAF can now be applied to MCP endpoints deployed behind Amazon CloudFront or an ALB—without any server-side code changes. This post walks through nine practical security and observability use cases enabled by the updated MCP specification.

## 2026-10-27 · Weekly summary

- **[Achieve Predictable Costs with AWS Direct Connect Flat-Rate Pricing](https://aws.amazon.com/jp/blogs/news/powering-predictable-costs-with-aws-direct-connect-flat-rate-pricing/)** — AWS Direct Connect now offers a flat-rate pricing option, allowing customers to use dedicated network connections at a fixed cost regardless of data transfer volume. This makes networking costs more predictable for workloads with variable traffic patterns.

## 2026-10-20 · Weekly summary

- **[Threat Breakdown: How Subdomain Takeover Works and How to Defend Against It](https://aws.amazon.com/jp/blogs/news/threat-tactic-spotlight-subdomain-takeover/)** — This post explains how attackers exploit dangling DNS records to redirect traffic to attacker-controlled resources, covering targets such as S3, CloudFront, and Elastic Beanstalk. It introduces proactive detection via AWS Config custom rules, a standard procedure to delete DNS records first, and notification and remediation using Security Hub and SNS.
- **[Real-Time Malware Defense: Leveraging AWS Network Firewall Active Threat Defense](https://aws.amazon.com/jp/blogs/news/real-time-malware-defense-leveraging-aws-network-firewall-active-threat-defense/)** — AWS Network Firewall's Active Threat Defense uses threat intelligence from Amazon's MadPot honeypot network to automatically deploy protection rules within 30 minutes. It blocks attacks across DNS, HTTP, TLS SNI, and IP layers using a layered defense model, and integrates with Amazon GuardDuty—including a real-world case blocking a CVE-2025-48703 exploit deploying the Mythic C2 framework.
- **[Preventing Data Exfiltration: Egress Controls for Cloud Workloads on AWS](https://aws.amazon.com/jp/blogs/news/prevent-data-exfiltration-aws-egress-controls-for-cloud-workloads/)** — To prevent data exfiltration via outbound traffic, this post demonstrates a layered egress control approach built on a hub-and-spoke architecture, combining AWS Network Firewall and Amazon Route 53 Resolver DNS Firewall for preventive controls. It also covers data perimeters using SCPs, RCPs, and VPC endpoint policies, detective controls via Amazon GuardDuty and AWS Security Hub, and applicability to agentic AI workloads.
- **[Secure Network Architecture for Generative AI Applications Built with AWS Services](https://aws.amazon.com/jp/blogs/news/build-secure-network-architectures-for-generative-ai-applications-using-aws-services/)** — This post presents a defense-in-depth reference architecture for generative AI applications, combining private connectivity to Amazon Bedrock via AWS PrivateLink, edge protection with AWS WAF and AWS Shield, perimeter defense using AWS Network Firewall, and monitoring through Amazon GuardDuty to address threats such as DDoS attacks, SQL injection, and malicious bots.

## 2026-10-19 · Weekly summary

- **[Implementing Least-Privilege Access in Amazon Bedrock](https://aws.amazon.com/jp/blogs/news/implementing-least-privilege-access-for-amazon-bedrock/)** — This article explains how to apply the principle of least privilege across the model selection, adaptation, testing, and production phases of generative AI applications built on Amazon Bedrock. It covers policy examples using SCPs, VPC endpoint policies, KMS key policies, Amazon Bedrock Guardrails, and Amazon Bedrock Agents, along with periodic permission reviews via IAM Access Analyzer.

## 2026-10-17 · Weekly summary

- **[Detecting Multi-Stage Attacks on AWS: A Guide to Cross-Service Signal Correlation](https://aws.amazon.com/jp/blogs/news/detecting-multi-stage-attacks-on-aws-a-guide-to-cross-service-signal-correlation/)** — This guide explains how to layer business context—such as data classification, access patterns, and resource ownership—on top of Amazon GuardDuty's enhanced threat detection to reveal the full picture of multi-stage attacks. It covers four correlation patterns using CloudTrail, VPC Flow Logs, and Route 53 Resolver query logs in CloudWatch Logs Insights, along with automation via Lambda, Amazon SNS, and EventBridge Scheduler.
- **[Accelerating SAP Network Troubleshooting from Hours to Minutes: An Agentic AI Approach](https://aws.amazon.com/jp/blogs/news/accelerate-sap-network-troubleshooting-from-hours-to-minutes-agentic-ai-approach/)** — This post demonstrates how combining Kiro-CLI with AWS MCP Servers enables an agentic AI approach that reduces complex SAP network troubleshooting from hours to minutes. Five real-world scenarios—including cross-AZ latency analysis, 504 error root-cause analysis, security group drift detection, and capacity forecasting—are covered using VPC Flow Logs, security groups, and Transit Gateway diagnostics via natural-language prompts.

## 2026-10-16 · Weekly summary

- **[Extending Data Perimeters to the AWS Management Console with Private Access](https://aws.amazon.com/jp/blogs/news/extend-your-data-perimeter-to-the-aws-management-console-with-private-access/)** — AWS Management Console private access is now generally available, supporting VPCs without internet connectivity by routing all console traffic—including authentication flows, static assets, and console-specific APIs—through AWS PrivateLink VPC endpoints. Combining VPC endpoint policies with Resource Control Policies (RCPs) enables organizations to enforce a stronger data perimeter.

## 2026-10-15 · Weekly summary

- **[AWS STS Session Token Size Limit Simplified with Monitoring Support](https://aws.amazon.com/jp/blogs/news/aws-sts-simplifies-session-token-size-limits-and-adds-session-token-size-monitoring/)** — AWS STS session token size limits have been consolidated into a single 4,096-byte limit, expanding the capacity available for session policies and session tags. Token sizes are now reported via API responses, Amazon CloudWatch metrics, and AWS CloudTrail events, and the MinimumSessionTokenSize parameter can be used to validate the maximum token size that infrastructure components such as load balancers and databases can handle.

## 2026-10-14 · Weekly summary

- **[Amazon GuardDuty Extended Threat Detection Adds Five New Indicators to Enhance Attack Sequence Detection](https://aws.amazon.com/jp/blogs/news/guardduty-extended-threat-detection-has-added-five-new-indicators-to-surface-attack-sequences/)** — Amazon GuardDuty's extended threat detection now includes five new indicators sourced from Amazon Inspector, Amazon VPC Reachability Analyzer, Amazon Macie, and AWS Security Hub, correlating vulnerability, reachability, misconfiguration, and sensitive data signals with weak runtime findings. This consolidates low-level noise into CRITICAL-severity, actionable attack sequence findings to streamline incident response.

## 2026-10-06 · Weekly summary

- **[Weekly AWS – Week of September 28, 2026](https://aws.amazon.com/jp/blogs/news/aws-weekly-20260928/)** — This week's AWS updates include the GA of Palo Alto Networks Advanced DNS Security in Amazon Route 53 Resolver DNS Firewall, logical air-gap vault support for Amazon FSx for NetApp ONTAP in AWS Backup, and direct Apache Iceberg/Parquet querying from Aurora PostgreSQL. From a networking perspective, the enhanced DNS security integration and expanded multi-Region support for AWS IAM Identity Center are particularly noteworthy.

## 2026-09-25 · Weekly summary

- **[Weekly AWS – Week of September 14, 2026](https://aws.amazon.com/jp/blogs/news/aws-weekly-20260914/)** — This week's AWS updates include AWS Direct Connect flat-rate pricing for dedicated connections, the launch of AWS PrivateLink Tunnel Endpoint, and source IP preservation support for SFTP servers behind a Network Load Balancer in AWS Transfer Family. Additional highlights cover a new AgentCore Runtime in Amazon Bedrock AgentCore, expanded Amazon S3 Files support for Amazon ECS on EC2, and several Amazon Connect enhancements.

## 2026-09-24 · Weekly summary

- **[Implementing mTLS Authentication for SAP S/4HANA with Amazon CloudFront](https://aws.amazon.com/jp/blogs/news/implement-mtls-authentication-with-amazon-cloudfront-for-sap-s-4hana/)** — This post explains an architecture that uses Amazon CloudFront's mTLS verify mode to validate client certificates at the edge, combined with ALB passthrough and SAP ICM X.509 authentication to achieve passwordless SSO. Internal testing showed the approach reduces initial login time by approximately 40–50% by minimizing global TLS handshake latency.

## 2026-09-19 · Weekly summary

- **[Integrating SAP Commerce Cloud with SAP Cloud ERP Private on AWS – A Practical, Proven Approach](https://aws.amazon.com/jp/blogs/news/integrating-sap-commerce-cloud-with-sap-cloud-erp-private-on-aws-a-practical-and-proven-approach/)** — With the end of mainstream maintenance for SAP Commerce (SAP Hybris) 2205 approaching, this post outlines proven architectural best practices for integrating SAP Commerce Cloud SaaS with SAP Cloud ERP Private on AWS. It covers four key areas—Region selection, latency optimization using Amazon CloudFront, AWS Global Accelerator, and Amazon Route 53, and security—along with e-commerce expansion through Buy with Prime and Amazon MCF integration.

## 2026-09-15 · Weekly summary

- **[Introduction to Automated Reasoning](https://aws.amazon.com/jp/blogs/news/a-gentle-introduction-to-automated-reasoning/)** — This article explains automated reasoning in an accessible way using simple C and Python examples, covering why it can verify in milliseconds what exhaustive testing would take over 1,300 years, and why a 'Don't know' answer is unavoidable due to the halting problem. It also highlights AWS use cases such as IAM Access Analyzer and VPC Reachability Analyzer.

## 2026-09-13 · Weekly summary

- **[Event-Driven Pipeline Orchestration with Amazon MWAA and Airflow 3.0](https://aws.amazon.com/jp/blogs/news/event-driven-pipeline-orchestration-with-amazon-mwaa-and-airflow-3-0/)** — This post explains how to combine Apache Airflow 3.0's Asset Watcher with Amazon SQS to achieve event-driven orchestration across multiple Amazon MWAA environments and AWS accounts. Replacing polling-based sensors with event-driven triggers reduces inter-environment orchestration latency from minutes to seconds, with best practices covering cross-account IAM and Amazon VPC networking.

## 2026-08-29 · Weekly summary

- **[Analyzing Application Load Balancer Logs with Amazon CloudWatch Logs](https://aws.amazon.com/jp/blogs/news/analyze-application-load-balancer-logs-with-amazon-cloudwatch-logs/)** — Amazon CloudWatch Logs now supports ALB access logs, connection logs, and health check logs as Vended Logs, delivering them directly as structured JSON. This enables per-request, per-connection, and per-target observability with dashboards, Log Analytics, alarms, and Contributor Insights for streamlined troubleshooting.

## 2026-08-25 · Weekly summary

- **[Weekly AWS – Week of August 17, 2026](https://aws.amazon.com/jp/blogs/news/aws-weekly-20260817/)** — AWS Direct Connect announced inbound prefix control and expansion to up to 1,000 routes per VIF, marking a notable networking update this week, alongside broader improvements such as a visual file editor in AWS CloudShell, increased Amazon ECR replication rule limits, and AWS Glue 6.0 GA with a 30% price reduction.

## 2026-08-21 · Weekly summary

- **[Natural Language Queries with Oracle Database 26ai: Getting Started with Select AI on Amazon RDS for Oracle Using Amazon Bedrock](https://aws.amazon.com/jp/blogs/news/natural-language-queries-on-oracle-database-26ai-getting-started-with-select-ai-on-amazon-rds-for-oracle-with-amazon-bedrock/)** — Oracle Database 26ai is now available on Amazon RDS for Oracle, enabling Select AI to query relational data using natural language via Amazon Bedrock foundation models. The post covers the end-to-end setup, from configuring VPC interface endpoints and IAM credentials to creating DBMS_CLOUD_AI profiles and running natural language queries.
