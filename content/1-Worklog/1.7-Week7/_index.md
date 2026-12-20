---
title: "Week 7 Worklog"
date: 2026-11-13
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

* Review fundamental database concepts and distinguish between RDBMS/NoSQL and OLTP/OLAP
* Learn about Amazon RDS, Amazon Aurora, Amazon Redshift, and Amazon ElastiCache
* Practice launching RDS, and backing up and restoring data
* Practice schema conversion and migrating an Oracle database to Aurora (PostgreSQL-compatible) using AWS SCT and AWS DMS

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 2   | - Review basic database concepts:<br>&emsp; + Primary Key, Foreign Key, Index, Partition, Execution Plan, Log, Buffer.<br>&emsp; + RDBMS vs. NoSQL, OLTP vs. OLAP. | 09/11/2026 | 09/11/2026 | <http://www.youtube.com/watch?v=OOD2RwWuLRw> |
| 3   | - Learn about Amazon RDS and Amazon Aurora:<br>&emsp; + RDS: Automated Backup, Multi-AZ, Read Replica.<br>&emsp; + Aurora: Cluster Volume, Backtrack, Fast Cloning, Global Database. | 10/11/2026 | 10/11/2026 | <http://www.youtube.com/watch?v=qbrobQZrokY> |
| 4   | - Learn about Amazon Redshift and Amazon ElastiCache:<br>&emsp; + Redshift: MPP architecture, Columnar Storage, Redshift Spectrum.<br>&emsp; + ElastiCache: Redis, Memcached, caching logic. | 11/11/2026 | 11/11/2026 | <http://www.youtube.com/watch?v=UvdiRW34aNI> |
| 5   | - **Practice:** Amazon RDS<br>&emsp; + Create a VPC, Security Group, DB Subnet Group, RDS, and EC2.<br>&emsp; + Deploy an application, back up and restore data.<br>&emsp; + Clean up resources. | 12/11/2026 | 12/11/2026 | <https://000005.awsfcaj.com/vi/> |
| 6   | - **Practice:** Database Schema Conversion & Migration<br>&emsp; + Prepare the environment and install SCT.<br>&emsp; + Convert the Oracle schema to Aurora (PostgreSQL-compatible).<br>&emsp; + Migrate data using DMS and clean up resources. | 13/11/2026 | 13/11/2026 | <https://000043.awsfcaj.com/> |

### Week 7 Achievements:

* Grasped fundamental database concepts:
  * Primary Key, Foreign Key, Normalization, Index, Partition, Execution Plan, Log, Buffer
  * RDBMS (fixed schema, ACID, vertical scaling) and NoSQL (dynamic schema, BASE, horizontal scaling)
  * OLTP serves transaction processing, while OLAP (Data Warehouse) serves analytics

* Understood Amazon RDS and Amazon Aurora:
  * RDS is a managed relational database service used for OLTP, supporting Automated Backup, Multi-AZ (synchronous, automatic failover), and Read Replica (asynchronous, offloads read traffic)
  * Aurora replicates at the storage layer across 3 AZs, has no replication lag, delivers higher performance than RDS, and adds Backtrack, Fast Cloning, and Global Database

* Understood Amazon Redshift and Amazon ElastiCache:
  * Redshift is a data warehouse for OLAP, using MPP architecture and columnar storage; Redshift Spectrum queries data on S3
  * ElastiCache is an in-memory cache (Redis, Memcached) placed in front of the DB to speed up reads, and requires designing the caching logic yourself

* Practiced with Amazon RDS:
  * Learned how to create an RDS instance in a VPC with a DB Subnet Group and connect it to an application on EC2
  * Learned how to back up and restore using Snapshots and clean up resources

* Practiced schema conversion and data migration:
  * SCT converts the schema and code objects into a format compatible with the target DB
  * DMS migrates data from the source to the target while the source DB remains operational
  * Learned the workflow: install SCT, convert the schema, create a replication instance, endpoints, and a migration task, verify the data, and clean up resources