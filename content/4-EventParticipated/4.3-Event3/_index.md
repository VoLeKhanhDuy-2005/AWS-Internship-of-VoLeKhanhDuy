---
title: "Event 3"
date: 2026-12-12
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Event Report: "FCAJ X FPTU: CLOUD MASTERY"
- Time: 09:00 - 12/12/2026
- Location: 26th Floor, Bitexco Building, 02 Hai Trieu Street, Saigon Ward, Ho Chi Minh City
- Role: Attendee

### Purpose of the Event

- Provide a practical perspective on Cloud operations in enterprises.
- Share the process of securing source code, as well as strategies for safe deployment and release.
- Introduce the journey of modern CloudOps automation following the Build - Break - Heal model.
- Guide the design of a Multi-Account network architecture on AWS (using VPC Peering and AWS Transit Gateway) based on a real-world banking industry scenario.
- In-depth analysis of High Availability (HA), availability metrics, and how to avoid common design mistakes in production environments.

### List of Speakers

- Duy Khánh - FCJ Admin
- Phúc Khang - FCAJ Member
- Lê Lực - CloudOps Engineer at LPC Corporation
- Duy Khiêm - CloudOps Engineer at Styl Solution
- Hoàng Hiếu - CloudOps Engineer at LPC Corporation

### Highlights

#### 1. From Secure Code to Safe Release (Duy Khánh)

- Presented an overview of CloudOps: Managing cloud infrastructure for multiple teams in parallel, cost management, access control, compliance governance, monitoring, and incident handling.
- Presented the Shift-Left Security model with Snyk: Moving security testing earlier, right from the code-writing stage, to reduce the cost of fixing bugs. Snyk supports static code scanning, scanning for CVE vulnerabilities in libraries/dependencies with patch suggestions, scanning container base images, and IaC configurations.
- Presented safe deployment strategies: Big Bang, Rolling, Blue/Green, Canary, and separating Deploy from Release with Feature Flags.

#### 2. CloudOps Automation: Build - Break - Heal (Phúc Khang)
- Build: Treat infrastructure as a product, using Backstage to create a Golden Path combined with security guardrails.
- Break: Apply Chaos Engineering with AWS Fault Injection Service to proactively inject failures within a controlled scope.
- Heal: Build a self-healing loop (CloudWatch Alarm measuring error rate -> EventBridge -> Step Functions decision -> Lambda/SSM Automation rolls back ECS -> re-verification).

#### 3. Multi-Account Networking: VPC Peering & AWS Transit Gateway (Lê Lực & Duy Khiêm)

- Multi-Account architecture in banking: Separate accounts by business function to ensure security, isolate risk, and separate costs.
- Presentation on VPC & VPC Peering:
  - Review of CIDR block, Subnet, AZ, Route Table, Security Group, NACL, and the packet encryption mechanism optimized with AWS Nitro Card hardware.
  - VPC Peering: Direct connection between VPCs without going through the Internet. However, it does not support transitive routing and is hard to manage at large scale.
  - AWS Transit Gateway: Acts as a central Hub, shared across the entire Organization using AWS RAM. Connects Hybrid Cloud with on-premises infrastructure via Site-to-Site VPN or AWS Direct Connect.
  - Selection criteria: With fewer than 3 VPCs, prefer VPC Peering to optimize cost; with 3 or more VPCs, or when environment separation/on-premises connectivity is needed, use Transit Gateway to reduce operational overhead.

#### 4. High Availability (HA) in Enterprises (Hoàng Hiếu)

- Failure levels & Gray Failure: Distinguish clear failures (losing 1 instance, losing an entire AZ) from gray failures - when Health Checks still report green but real users cannot access the service.
- Availability metrics: RTO (Recovery Time Objective), RPO (Recovery Point Objective), SLO (Service Level Objective), and the Availability formula based on MTBF and MTTR.
- Pre-provisioning load-bearing capacity ($N / (N-1)$) so the system can handle the load immediately when 1 AZ is lost, without waiting for additional resources to be provisioned.
- Using ARC Zonal Shift, AWS FIS, and AWS Resilience Hub to verify in practice the ability to recover when an AZ is lost.

### What I Learned

- Shift-Left Security: The earlier security vulnerabilities are detected and handled in the development process, the more maintenance cost is saved.
- Proactive failure verification: Don't wait for incidents to happen before handling them, but proactively test breaking the system in a controlled manner.
- Clearly distinguishing between Deploy and Release, and knowing how to choose a deployment strategy.
- Understanding the limitations of VPC Peering and how to design a network architecture with AWS Transit Gateway for Multi-Account systems.
- Knowing how to calculate availability and configure Health Checks accurately to avoid cascading failures.

### Experience at the Event
- Throughout the sessions there were quick quiz questions to reinforce knowledge on the spot, especially the "Live or Crash" game, which helped me visually recognize and grasp the key information of each session.
- At the end of the program, the entire hall took part in a Quiz Boss Battle game on a game platform developed by the FCAJ team themselves, creating an extremely exciting atmosphere.

#### Some photos from the event

![Photo of attending Event 3](/images/4-EventParticipated/event3.jpg)