---
title: "Week 3 Worklog"
date: 2026-10-16
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---


### Week 3 Objectives:

* Gain an overview of VPC Peering, its purpose in connecting two VPCs through the AWS private network and the requirements for establishing a VPC Peering connection
* Gain an overview of AWS Backup and Amazon SNS and understand their roles in protecting system data
* Create an automated Backup Plan for resources running on AWS
* Configure notifications when backup and restore jobs are completed
* Test backup and restore operations, and clean up resources to avoid unnecessary costs
* Learn about the latest updates to the AWS Well-Architected Framework: the Cloud Foundations and Cloud Workloads structure and the new best practices

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Gain an overview of VPC Peering: its purpose and the requirements for establishing a connection <br>- **Practice:**<br>&emsp; + Provision the required resources using a CloudFormation Template<br>&emsp; + Create Security Groups for EC2 instances in both VPCs<br>&emsp; + Launch EC2 instances in each VPC and test connectivity between the instances<br>&emsp; + Configure Network Access Control Lists (NACLs) to control network traffic<br>&emsp; + Create a VPC Peering Connection between My VPC and HG VPC and accept the connection request from HG VPC<br>&emsp; + Configure Route Tables in both VPCs to route traffic through the VPC Peering Connection<br>&emsp; + Test connectivity between two EC2 instances using their private IP addresses<br>&emsp; + Learn about and configure Cross-Peer DNS to enable DNS resolution between the two VPCs<br>&emsp; + Test connectivity using DNS and clean up AWS resources after completing the hands-on lab | 10/12/2026 | 10/12/2026 | <https://youtu.be/sllYqAECBoM?si=DOWRfulve1rODLxw> <br> <br> <https://000019.awsfcaj.com/> <br> <br> <https://000019.awsfcaj.com/vi/2-prerequiste/2.1-launchcloudformation/> <br> <br> <https://000019.awsfcaj.com/vi/2-prerequiste/2.2-createsecuritygroup/> <br> <br> <https://000019.awsfcaj.com/vi/2-prerequiste/2.3-createec2/> <br> <br> <https://000019.awsfcaj.com/vi/3-updatenetworkacl/> <br> <br> <https://000019.awsfcaj.com/vi/4-vpcpeering/> <br> <br> <https://000019.awsfcaj.com/vi/5-routetables/> <br> <br> <https://youtu.be/H8o5TSzb_l4?si=chtv0Ho-ltUro8y7> <br> <br> <https://youtu.be/Va6_jUcwYlA?si=KE2pnZ_wIpXs6fGX> |
| 3 | - Learn about virtual servers and related services on AWS: <br>&emsp; + Amazon Elastic Compute Cloud (EC2) <br>&emsp; + Amazon EFS/FSx <br>&emsp; + Amazon Lightsail <br>&emsp; + AWS Application Migration Service (MGN) | 10/13/2026 | 10/13/2026 | <https://youtu.be/-t5h4N6vfBs?si=rgAsRZYFgpHnhDyK/> <br> <br> <https://youtu.be/e7XeKdOVq40?si=FrfRlRzacp8PwXIr> <br> <br> <https://youtu.be/yAR6QRT3N1k?si=Kjo94g0Grtsf61Tz/> <br> <br> <https://youtu.be/hKr_TfGP7NY?si=cXkpR9iWIG0GU2jD//> <br> <br> <https://youtu.be/6IHNDJ85aoQ?si=jPsojbP0VA3S9i0x/> <br> <br> <https://youtu.be/_v_43Wi7zjo?si=ge996tzYgvdwoQo-/> <br> <br> <https://youtu.be/Ew3QRaKJQSA?si=-bNX3EEbZtRg8QRG/> <br> <br> <https://youtu.be/bbLcPitXJSY?si=r7xROtAobStY83YC/> <br> <br> <https://youtu.be/hFVYG8WqfU0?si=H40oORT-_DvhsICJ/> |
| 4 | - **Practice:**<br>&emsp; + Create an S3 Bucket and deploy the infrastructure using a CloudFormation Stack, including an EC2 instance, an SNS Topic and a Lambda Function<br>&emsp; + Create a Backup Plan with a daily backup schedule and configure a dedicated Backup Vault<br>&emsp; + Configure backups for S3 ACLs and Object Tags and assign resources to the Backup Plan using Resource Tags<br>&emsp; + Configure SNS notifications for the Backup Vault using AWS CLI in AWS CloudShell<br>&emsp; + Verify email notifications when backup and restore operations are completed<br>&emsp; + Perform an On-demand Backup for an EC2 instance and monitor the Backup Job status<br>&emsp; + Check Lambda Function logs in CloudWatch to verify that the restore operation was completed successfully<br>&emsp; + Review the configuration and clean up AWS resources after completing the hands-on lab | 10/14/2026 | 10/14/2026 | <https://000013.awsfcaj.com/vi/1-introduce/> <br> <br> <https://000013.awsfcaj.com/vi/2-prerequiste/> <br> <br> <https://000013.awsfcaj.com/vi/3-createbackupplan/> <br> <br> <https://000013.awsfcaj.com/vi/4-enablenoti/> <br> <br> <https://000013.awsfcaj.com/vi/5-testrestore/> <br> <br> <https://000013.awsfcaj.com/vi/6-cleanup/> |
| 5 | - Gain an overview of Amazon S3: Buckets, Objects, storage classes, security, Versioning, and common use cases<br>- **Practice:**<br>&emsp; + Create an S3 Bucket and upload website files to the bucket<br>&emsp; + Configure Static Website Hosting and verify access through the Website Endpoint<br>&emsp; + Configure public access permissions and Block Public Access settings for the S3 Bucket<br>&emsp; + Use Amazon CloudFront to distribute the static website and configure secure access to Amazon S3<br>&emsp; + Enable Bucket Versioning, manage Object versions and practice moving Objects within the Bucket<br>&emsp; + Configure Cross-Region Replication between two S3 Buckets in different AWS Regions and verify data replication<br>&emsp; + Learn about security best practices, performance optimization, cost optimization, and troubleshooting common Amazon S3 issues<br>&emsp; + Learn useful AWS CLI commands and clean up resources after completing the hands-on lab | 10/15/2026 | 10/15/2026 | |
| 6 | - Learn about the updates to the AWS Well-Architected Framework:<br>&emsp; + The new structure: Well-Architected Cloud Foundations and Well-Architected Cloud Workloads.<br>&emsp; + The new best practices for each pillar | 10/16/2026 | 10/16/2026 | <https://aws.amazon.com/vi/blogs/architecture/announcing-updates-to-the-aws-well-architected-framework-3/?refid=44307514-e1f3-460c-9905-c9d33f83ba5c/> |


### Week 3 Achievements:

* Understood the concept, purpose, and requirements of VPC Peering, particularly the requirement that the two VPCs must not have overlapping CIDR blocks.

* Learned how to create and configure AWS resources required for network connectivity, including CloudFormation Stacks, EC2 instances, Security Groups, and Network ACLs.

* Practiced creating a VPC Peering Connection between two VPCs and configuring Route Tables to establish routing between them.

* Successfully verified connectivity between two EC2 instances using private IP addresses without routing traffic through the Internet.

* Successfully configured Cross-Peer DNS to enable DNS resolution between the two VPCs.

* Learned how to clean up AWS resources after completing the hands-on lab.

* Gained a basic understanding of virtual servers and related services on AWS:
  * Amazon Elastic Compute Cloud (EC2): understood the similarities and differences between EC2 instances and traditional servers, Instance Types and their impact on EC2 configurations (CPU/GPU, Memory, Network, and Storage), the purpose of Amazon Machine Images (AMIs), and basic concepts related to backups, Key Pairs, Elastic Block Store (EBS), Instance Store, User Data, Instance Metadata, EC2 Auto Scaling, and pricing options (On-Demand Instances, Reserved Instances, Savings Plans, and Spot Instances).
  * Amazon EFS/FSx: understood the purpose of these file storage services.
  * Amazon Lightsail: understood its low-cost pricing model suitable for lightweight workloads, backup capabilities, and dedicated VPC environment that can be connected through VPC Peering.
  * AWS Application Migration Service (MGN): understood its benefits, including migrating on-premises workloads to AWS and supporting the establishment of disaster recovery environments on the AWS Cloud.

* Understood AWS Backup as a centralized data protection service that enables automated backups for various AWS resources, such as Amazon EC2 instances.

* Understood the roles of RTO (Recovery Time Objective) and RPO (Recovery Point Objective) when designing backup strategies for different workloads.

* Successfully deployed the lab infrastructure using CloudFormation, including an EC2 instance, an SNS Topic, and a Lambda Function.

* Successfully created a Backup Plan, including:
  * A daily Backup Rule.
  * A dedicated Backup Vault.
  * Tag-based resource assignment.

* Successfully configured and verified SNS notifications for the Backup Vault using AWS CLI in AWS CloudShell.

* Performed an On-demand Backup and received an email notification when the backup operation was completed.

* Understood the automated restore testing mechanism using AWS Lambda: when a backup operation is completed, Lambda initiates the restore process. Once the restore operation is completed, the newly created resources are cleaned up, and notifications are sent at each stage.

* Learned how to view Lambda Function logs in Amazon CloudWatch to verify restore results.

* Successfully cleaned up all resources in the appropriate order (SNS Subscriptions, SNS Topics, Backup Vaults, Backup Plans, CloudFormation Stacks, CloudWatch Logs, and S3 Buckets) to avoid unexpected costs.

* Understood the latest updates to the AWS Well-Architected Framework:
  * The Framework keeps its 6 pillars but is now split into two parts: Cloud Foundations (account- and organization-level decisions, 45 best practices) and Cloud Workloads (individual workloads, 216 best practices, down from 307), making each review faster and easier to automate
  * Best practices on business strategy, people, and organizational processes were removed
  * Added new best practices on secure coding, cyber resilience for backup data, using AI/generative AI for operations and measuring resource usage efficiency