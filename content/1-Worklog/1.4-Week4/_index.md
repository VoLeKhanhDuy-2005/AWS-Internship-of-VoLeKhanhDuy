---
title: "Week 4 Worklog"
date: 2026-10-23
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives:

* Gain an overview of Amazon S3: concepts, characteristics, how it works, S3 Access Points, storage classes, and data lifecycle management
* Learn about static website hosting & CORS on S3, access control mechanisms, Amazon Glacier, and Object Lock
* Learn about AWS Snow Family: purpose and main devices
* Learn about disaster recovery strategies and the main recovery strategies on AWS
* Learn about AWS Backup: concepts, characteristics, and notes for cost optimization
* Learn how to use the VM Import/Export service to import virtual machines from a virtualization environment into Amazon EC2 and vice versa
* Learn how to use Amazon FSx for Windows File Server to provide shared storage

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 2   | - Learn the overview of Amazon S3 <br>- Learn about static website hosting & CORS on S3<br>- Learn about access control mechanisms<br>- Learn about Amazon S3 Glacier and Object Lock. | 19/10/2026 | 19/10/2026 | <https://youtu.be/_yunukwcAwc?si=NFxIUPppigcONm5w/> <br> <br> <https://youtu.be/mPBjB6Ltl_Q?si=yyGb74_4TaX8jWhE/> |
| 3   | - **Practice:**<br>&emsp; + Use the VM Import/Export service to import virtual machines from a virtualization environment into Amazon EC2 and vice versa.<br>&emsp; + Clean up the related resources after completing the lab | 20/10/2026 | 20/10/2026 | <https://000014.awsfcaj.com/vi/1-deploy-application-server/> <br> <br> <https://000014.awsfcaj.com/vi/2-import-vm-to-aws/> <br> <br> <https://000014.awsfcaj.com/vi/3-export-vm-from-aws/> <br> <br> <https://000014.awsfcaj.com/vi/4-clean-up/> |
| 4   | - Learn the overview of AWS Snow Family:<br>&emsp; + Purpose <br>&emsp; + Use cases.<br>&emsp; + Main devices<br>- Learn about AWS Storage Gateway:<br>&emsp; + Hybrid Storage model combining on-premises storage systems with AWS.<br>&emsp; + File Gateway and the NFS, SMB protocols.<br>&emsp; + Volume Gateway and the iSCSI protocol.<br>&emsp; + Tape Gateway and the virtual tape storage mechanism | 21/10/2026 | 21/10/2026 | <https://youtu.be/YXn8Q_Hpsu4?si=22-2X8JCW28cCVhV/> |
| 5   | - Learn about Disaster Recovery strategies:<br>&emsp; + Recovery Time Objective (RTO).<br>&emsp; + Recovery Point Objective (RPO).<br>&emsp; + Backup and Restore.<br>&emsp; + Pilot Light.<br>&emsp; + Low Capacity Active-Active.<br>&emsp; + Full Capacity Active-Active.<br>- Learn the overview of AWS Backup:<br>&emsp; + Centralized management and automation of backup tasks.<br>&emsp; + AWS services supported for backup.<br>&emsp; + Scheduling, configuring policies, and monitoring backup jobs.<br>&emsp; + Setting backup retention periods to optimize storage costs. | 22/10/2026 | 22/10/2026 | <https://youtu.be/YXn8Q_Hpsu4?si=l28KdBJsCOTt9oaC/> |
| 6   | - Learn about Amazon FSx for Windows File Server:<br>&emsp; + Concepts and purpose.<br>&emsp; + Ability to provide shared file storage.<br>&emsp; + How to use Amazon FSx for Windows File Server to provide shared storage.<br>- Summarize and review knowledge of storage, backup, data recovery, and virtual machine migration on AWS. | 23/10/2026 | 23/10/2026 | <https://000025.awsfcaj.com/> |


### Week 4 Achievements:

* Understood the overview of Amazon S3:
  * An object storage service
  * Suitable for Write Once Read Many (WORM) data
  * Unlimited storage capacity, with a maximum size of 5 TB per object
  * Data is replicated across 3 Availability Zones within the same Region by default
  * Supports automatic event triggering
  * High data durability and availability
  * Supports Multipart Upload for uploading large files
  * How it works: uses HTTP PUT to upload and GET to download
  * Access Points: allow creating multiple access points with different hostnames pointing to a single bucket, making it easy to assign separate permissions to each application
  * Storage Classes: S3 Standard (frequently accessed data), S3 Standard - Infrequent Access (IA) (infrequently accessed data), S3 Intelligent-Tiering (automatically moves objects between storage classes based on actual access patterns to save costs), S3 One Zone - IA (infrequently accessed data, stored in only 1 AZ), Glacier / Archive Classes (long-term storage, rarely accessed)
  * Object Lifecycle Management: allows setting rules to automatically transition data between storage classes or delete data after a certain period (counted from the date the object was created)

* Understood static website hosting & CORS on S3, access control, and Glacier:
  * Static Website: S3 supports hosting static websites
  * CORS (Cross-Origin Resource Sharing): a mechanism that allows resources (such as fonts, JavaScript, etc.) of a web page to be requested from a domain different from the domain of that page
  * S3 access control:
    * Access Control List (ACL): the legacy access control mechanism (attached at both the bucket level and the individual object level)
    * S3 Bucket Policy and IAM Policy: now more commonly used for centralized management by attaching policies directly to the S3 bucket
  * S3 Endpoint & S3 Versioning:
    * S3 Endpoint: allows accessing S3 through the AWS internal network (private IP) instead of going over the internet
    * S3 Versioning: keeps multiple versions of an object, helping to recover data when it is accidentally deleted/overwritten or attacked by ransomware (object encryption)
  * Amazon S3 Glacier: a low-cost storage class for long-term archival data that does not require immediate retrieval. To read data from Glacier, a Retrieve operation must be performed to bring it back to a standard storage class
  * Object Lock: an object locking feature that completely prevents data from being deleted or modified

* Understood the overview of AWS Snow Family:
  * Used for transferring large volumes of data when internet bandwidth is insufficient or the network latency is high. Data is written to a dedicated physical hardware device and then shipped directly to AWS
  * Main devices:
    * AWS Snowball (80 TB)
    * AWS Snowball Edge (100 TB)
    * AWS Snowmobile (up to exabytes)
  * AWS Storage Gateway:
    * A Hybrid Storage solution that combines on-premises storage with AWS capacity
    * Three main connection types:
      * File Gateway (file interface): through the NFS and SMB protocols, data is synchronized directly to S3 as objects
      * Volume Gateway (volume interface): provides block storage through the iSCSI protocol and supports creating EBS Snapshots
      * Tape Gateway (tape interface): provides a virtual tape library through the iSCSI protocol and supports storing data on S3 or Glacier

* Disaster Recovery strategies
  * RTO (Recovery Time Objective): the time required to restore the service to its normal state
  * RPO (Recovery Point Objective): the maximum period of time during which data may be lost
* Four main recovery strategies on AWS
  * Backup and Restore: backing up and restoring data
  * Pilot Light: an Active-Standby model (either the traditional servers or the AWS servers are Active, and when an incident occurs the other side becomes Active)
  * Low Capacity Active-Active: similar to Pilot Light but with about 80% traditional servers and 20% AWS servers
  * Full Capacity Active-Active: both systems operate simultaneously

* Understood the overview of AWS Backup:
  * A centralized backup management service on AWS that can replace traditional backup servers
  * Supports scheduling, policy configuration, and monitoring of backups for Amazon EC2, EBS, RDS, DynamoDB, EFS, and Storage Gateway Volumes
  * It is important to set a reasonable backup retention period to optimize storage costs

* Knew how to use the VM Import/Export service to import virtual machines from a virtualization environment into Amazon EC2 and vice versa:
  * Knew how to create an instance in an on-premises virtualization environment running Ubuntu Desktop
  * Knew how to export a virtual machine from VMware Workstation to prepare for conversion to the AWS platform
  * Knew how to use Amazon S3 to store the virtual machine files exported from the on-premises virtualization environment
  * Knew how to create an IAM role (named vmimport) and import the virtual machine uploaded to the Amazon S3 bucket as an Amazon Machine Image
  * Knew how to deploy an EC2 instance from the newly imported AMI
  * Knew how to create an S3 bucket to store the export, and configure Block Public Access and Access Control List for S3
  * Knew how to export a virtual machine from an EC2 instance and save it to S3
  * Knew how to use the AWS CLI to export a virtual machine from an AMI
  * Cleaned up the resources created in the lab in this order: delete the EC2 instance, delete the AMI, delete the volume, delete the S3 bucket, and keep the IAM role for future use

* Knew how to use Amazon FSx for Windows File Server to provide shared storage
