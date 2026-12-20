---
title: "Blog 4"
date: 2024-01-01
weight: 4
chapter: false
pre: " <b> 3.4. </b> "
---

# AWS Continuum - When AI Joins Code Security

**Author:** [Võ Lê Khánh Duy](https://www.facebook.com/volekhanhduy/)

In the era of AI Coding Agents, the speed of software development is soaring. On the flip side, however, AI also helps attackers find and exploit vulnerabilities faster. So how can security keep pace with the speed of software development?

AWS Continuum is one of AWS's answers to this problem.

### What is AWS Continuum?

![AWS Continuum](/images/3-BlogsPosted/post4.jpg)

AWS Continuum is an automated security service that applies AI to detect, prioritize, validate, and remediate security risks throughout the software lifecycle, from development to the operating environment.

Instead of just detecting vulnerabilities and sending alerts, Continuum aims for a closed-loop security process:

Discover -> Prioritize -> Validate -> Remediate

What stands out is that these activities are carried out based on the real context of the system and within the scope of controls set by the enterprise.

### What can AWS Continuum do?

#### 1. Continuum for Code Vulnerabilities

More than just a source code scanning tool, Continuum builds a Context Graph that connects source code with AWS resources, network paths, identity chains, dependencies, and the runtime environment context.

Based on that, the service can:

- Detect vulnerabilities in source code.
- Verify exploitability in an isolated sandbox environment.
- Assess the scope and level of impact on the enterprise.
- Prioritize the vulnerabilities that truly need to be addressed.
- Propose patches through Pull Requests for Developers to review.

AWS also uses multiple Frontier AI Models specialized in cybersecurity and selects the model suited to each task, instead of requiring customers to build and manage their own AI systems.

#### 2. Continuum for Penetration Testing

The service uses specialized AI Agents to perform on-demand penetration testing, analyze application context, and build multi-step attack scenarios.

The testing scope is not limited to the OWASP Top 10 but also includes vulnerabilities related to business logic.

The results provide evidence of exploitability, reproduction instructions, impact assessment, and remediation recommendations.

One interesting point is that the application being tested does not necessarily have to run on AWS. The service supports on-premises, hybrid cloud, and multicloud environments.

#### 3. Continuum for Software Supply Chain

Focuses on protecting the software supply chain by checking for and blocking malicious open-source packages, or packages containing known actively exploited vulnerabilities, before they are installed.

AWS also provides runtime container images that have been patched for high and critical severity vulnerabilities.

This feature is especially noteworthy as AI Coding Agents increasingly take part in selecting and installing dependencies.

#### 4. Continuum for Agents

Helps enterprises discover AI Agents running on AWS, Microsoft Azure, and Google Cloud, including Shadow Agents that have not been officially registered or managed.

Agents discovered on Amazon EKS can be brought into the AWS Agent Registry for centralized management.

As enterprises deploy more and more AI Agents, knowing how many Agents they have and who owns them becomes an important part of AI Governance policy.

#### 5. Continuum for Threats

Focuses on detecting, investigating, and responding to ongoing threats.

Continuum combines data from Amazon GuardDuty, enterprise telemetry, and Amazon's threat intelligence to build a complete picture of an attack.

Initial response actions require human approval. Enterprises can decide the level of automation that fits their security policy.

### What makes AWS Continuum different?

Imagine your Security Scanner finds two vulnerabilities:

- Vulnerability A has Critical severity but sits in a test application with no external access path.
- Vulnerability B has Medium severity but could form an attack chain leading to the payment system or customer data.

If you only look at the severity score, the Security team might prioritize vulnerability A.

But when you consider exploitability, network paths, access permissions, and the actual impact on the business, vulnerability B needs to be handled first.

That is the approach AWS Continuum is pursuing: shifting from managing a list of vulnerabilities to managing real risk.

### AWS Continuum Pricing

AWS applies a Pay-as-you-go model, with no upfront cost or minimum commitment.

Pricing as of 15/12/2026:

- **Code Vulnerabilities:** Context fee from 200 USD/month per 1 million lines of code for the first 10 million lines of code.
- **Penetration Testing:** 50 USD/task-hour.

Note that task-hour is the total processing time of the tasks, not the actual elapsed time from the start to the end of a pentest session. Many tasks can run in parallel, making the total task-hours higher than the user's waiting time.

### References

- [AWS Continuum - Overview](https://aws.amazon.com/vi/continuum/)
- [AWS Continuum - Features](https://aws.amazon.com/continuum/features/)
- [AWS Continuum - Pricing](https://aws.amazon.com/continuum/pricing/)
- [AWS Continuum - FAQs](https://aws.amazon.com/continuum/faqs/)
- [AWS Continuum - User Guide](https://docs.aws.amazon.com/continuum/latest/userguide/what-is-continuum.html)
- [Original post on AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2371936080238017)