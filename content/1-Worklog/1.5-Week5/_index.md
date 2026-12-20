---
title: "Week 5 Worklog"
date: 2024-10-30
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---


### Week 5 Objectives:

* Learn about the Shared Responsibility Model
* Learn the overview of AWS IAM and the methods for managing identities and controlling access to AWS resources following the principle of least privilege
* Learn about Amazon Cognito, and distinguish between User Pool and Identity Pool in authenticating and authorizing application users
* Learn about AWS Organizations and AWS IAM Identity Center (SSO) to manage multiple AWS accounts and centralize access control
* Learn about AWS KMS and AWS Security Hub, and understand the role of data encryption and security checks on AWS
* Study the labs on IAM Role, IAM Permission Boundary, Resource Tag, Security Hub, SSO and KMS

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn about the Shared Responsibility Model <br> - Learn about AWS Identity and Access Management (IAM) <br> - Learn about IAM Policy, Identity-based Policy, Resource-based Policy, and the principle that an explicit Deny takes precedence<br> - Learn about IAM Role, Assume Role, and AWS STS | 26/10/2026 | 26/10/2026 | <https://youtu.be/tsobAlSg19g?si=DbBHDXgPNlJbEpeJ/> <br> <br> <https://youtu.be/N_vlJGAqZxo?si=LNdi8krah0IeTM2x/> |
| 3 | - Learn about Amazon Cognito <br> - Learn about AWS Organizations <br>- Learn about AWS IAM Identity Center (SSO) | 27/10/2026 | 27/10/2026 | <https://youtu.be/pZ2fgEFK3Vs?si=OdzBr02cuOCBXnh8/> <br> <br> <https://youtu.be/5oQY8Rogz9Y?si=mKh3ZOJXP91xtBk1/> <br> <br> <https://youtu.be/NW1xrMkNMjU?si=NjqligIsU8520lzV/> |
| 4 | - Learn about AWS Key Management Service (KMS) <br>- Learn about AWS Security Hub | 28/10/2026 | 28/10/2026 | <https://youtu.be/GMihNQojhZc?si=oJ-ox8CHuUPVx4R2/> <br> <br> <https://youtu.be/clj2E0rNBEs?si=kgyooMztlK_-NpCR/> |
| 5 | - **Practice:**<br>&emsp; + Create IAM Group, IAM User, IAM Role, and Assume Role<br>&emsp; + Create an EC2 admin user, an RDS admin user, and an admin group; configure Switch Role and IAM Role Condition to restrict by IP and time<br>&emsp; + Learn how to use Access Key and IAM Role for applications running on EC2<br>&emsp; + Create a permission-limiting Policy, set up an IAM Permission Boundary, and check the permissions of an IAM User<br>&emsp; + Use Tags via the Console and CLI, filter resources by Tag, and learn about Resource Groups.<br>&emsp; + Learn how to manage EC2 through Resource Tags using IAM Policy and IAM Role | 29/10/2026 | 29/10/2026 | <https://youtu.be/0SdpD2GPYz4?si=g1pWssjWcD56pWeV> |
| 6 | - **Practice:**<br>&emsp; + Learn the steps to enable AWS Security Hub and track the score of each security standard.<br>&emsp; + Learn how to create an AWS Account in AWS Organizations, set up an OU, and configure and verify AWS IAM Identity Center (SSO)<br>&emsp; + Study the KMS Workshop: environment setup, encryption with AWS KMS, Key Policy, best practices, and monitoring KMS usage | 30/10/2026 | 30/10/2026 | <https://youtu.be/0SdpD2GPYz4?si=g1pWssjWcD56pWeV> |


### Week 5 Achievements:

* Understood the basics of the Shared Responsibility Model:
    * AWS responsibility: responsible for compute, storage, database, networking services, physical hardware, and the global infrastructure (Regions, AZs, Edge Locations)
    * Customer responsibility: responsible for configuration, applying best practices, and using the services to secure applications and data
    * The division of responsibility by type of service:
        * Infrastructure services (for example: Amazon EC2): the customer is responsible for configuring almost everything, from the operating system, firewall, and patching to applications and data
        * Hybrid managed services (for example: RDS): AWS manages the database and the operating system, while the customer focuses on connecting to and using the service, optimizing queries, and developing applications
        * Fully managed services (for example: Amazon S3): AWS manages the infrastructure, while the customer focuses on encryption, choosing the service, and deciding where to place data to optimize costs

* Understood the role of AWS IAM in controlling access to AWS services and resources:
  * Root Account: has full access; understood the precautions for protecting credentials and limiting the use of the Root Account for day-to-day tasks.
  * IAM User and IAM Group: understood how to organize users and assign permissions through IAM Policy, and that an IAM User has no permissions by default.
  * IAM Policy: understood the Policy structure (JSON format), distinguished Identity-based Policy from Resource-based Policy, and understood the principle that an explicit Deny takes precedence over Allow.
  * IAM Role: understood the Assume Role mechanism and how AWS STS provides temporary credentials; understood the role of IAM Role in access between AWS accounts and for applications running on EC2.

* Understood that Amazon Cognito is a service that supports authentication, authorization, and user management for web and mobile applications:
  * User Pool: supports user sign-up, sign-in, and authentication, including sign-in through third-party identity providers.
  * Identity Pool: supports granting access to AWS services.
  * Understood how to combine User Pool and Identity Pool to access AWS resources.

* Understood the role of AWS Organizations in centrally managing multiple AWS Accounts, organizing accounts by Organizational Unit (OU), and Consolidated Billing.
* Understood the purpose of Service Control Policy (SCP) in limiting the maximum permissions of IAM Users and IAM Roles in member accounts.
* Understood that AWS IAM Identity Center (SSO) supports centralized access management, and understood the roles of Identity Source and Permission Set in granting permissions to Users and Groups across multiple AWS Accounts.

* Understood that AWS KMS is a service for creating and managing encryption keys to protect data on AWS. Understood the roles of the Customer Managed Key (CMK) and the Data Key in the data encryption and decryption process.

* Understood that AWS Security Hub supports continuous checking of security configurations against AWS best practices and industry standards such as PCI DSS; understood the purpose of the security score in identifying resources that need attention.

* Understood the process for practicing identity management and security topics on AWS:
  * Create IAM User, IAM Group, IAM Role, and configure Assume Role.
  * Configure IAM Role Condition to restrict access by IP and time; learned how to use IAM Role for applications on EC2.
  * Set up IAM Permission Boundary to limit the maximum permissions of an IAM User.
  * Use Tags and Resource Groups to organize resources.
  * Enable Security Hub, track the security score, and learned the process of setting up SSO on AWS Organizations.
  * Gained a basic understanding of the steps in the KMS Workshop: defining the Key Policy, encryption and monitoring KMS usage.