---
title: "Week 8 Worklog"
date: 2026-11-20
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

* Learn about the Data Lake architecture on AWS and related services: Amazon S3, Amazon Kinesis Data Firehose, AWS Glue, Amazon Athena, Amazon Quick
* Practice building a Data Lake: ingesting, storing, creating a Data Catalog, transforming, analyzing, and visualizing data
* Learn about Amazon DynamoDB and the content of the DynamoDB Immersion Day: hands-on labs and NoSQL data modeling
* Practice basic operations with Amazon DynamoDB using the Console, AWS CloudShell, and Python (AWS SDK)
* Practice analyzing cost and usage performance with AWS Glue and Amazon Athena

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 2   | - Learn about the Data Lake overview.<br>- **Practice:** Data Lake on AWS (part 1)<br>&emsp; + Create an IAM Role and Policy.<br>&emsp; + Create an S3 bucket and a Firehose stream.<br>&emsp; + Generate sample data. | 16/11/2026 | 16/11/2026 | <https://000035.awsfcaj.com/vi/> |
| 3   | - **Practice:** Data Lake on AWS (part 2)<br>&emsp; + Create a Data Catalog using a Glue Crawler and verify the data.<br>&emsp; + Transform the data.<br>&emsp; + Analyze with Athena and visualize with Amazon Quick.<br>&emsp; + Clean up resources. | 17/11/2026 | 17/11/2026 | <https://000035.awsfcaj.com/vi/> |
| 4   | - Learn about the Amazon DynamoDB overview through the DynamoDB Immersion Day:<br>&emsp; + DynamoDB characteristics (key-value, document).<br>&emsp; + Workshop tracks: Hands-on Labs, Advanced Design Patterns, Design Challenges, Change Data Capture, Global Tables, Event Driven Architecture. | 18/11/2026 | 18/11/2026 | <https://000039.awsstudygroup.com/> |
| 5   | - Learn the core concepts of DynamoDB: Primary Key, Secondary Index, Read Consistency, Read/Write Capacity Mode.<br>- **Practice:** Work with Amazon DynamoDB<br>&emsp; + Use the Console and CloudShell: create a table, write, read, update, and query data, create and query a Global Secondary Index.<br>&emsp; + Use the AWS SDK (Python): CRUD operations, query, and scan.<br>&emsp; + Clean up resources. | 19/11/2026 | 19/11/2026 | <https://000060.awsfcaj.com/vi/> |
| 6   | - Learn about AWS Glue and Amazon Athena.<br>- **Practice:** Analyze cost and usage performance with AWS Glue and Amazon Athena<br>&emsp; + Prepare, build, and verify the database.<br>&emsp; + Analyze data, cost, tagging, and cost and usage allocation.<br>&emsp; + Clean up resources. | 20/11/2026 | 20/11/2026 | <https://000040.awsfcaj.com/vi/1-introduce/> |

### Week 8 Achievements:

* Understood the Data Lake overview:
  * It is a centralized data storage architecture on Amazon S3 that holds large volumes of raw, semi-structured, and processed data to support analytics, machine learning, and business intelligence
  * Three key characteristics: ingesting all types of data, multi-user support, and flexible access (batch, interactive SQL, near-real-time, etc.)
  * In the lab: AWS Glue serves as the Data Catalog and ETL tool, Amazon Athena queries data using standard SQL, and Amazon Quick builds dashboards

* Practiced building a Data Lake:
  * Prepared an IAM Role and Policy, created an S3 bucket, a Firehose stream, and sample data (streaming device data from a music company)
  * Created a Data Catalog using a Glue Crawler and verified the ingested data
  * Transformed the data, analyzed it with Athena, and visualized it with Amazon Quick
  * Cleaned up resources after the lab

* Understood the Amazon DynamoDB overview:
  * It is a key-value and document NoSQL database with millisecond latency at any scale
  * The DynamoDB Immersion Day includes these workshops: Hands-on Labs (CLI and Console), Advanced Design Patterns, Design Challenges (trade-offs in data model design), Change Data Capture, Global Tables (multi-Region serverless applications), event-driven architecture with DynamoDB Streams and AWS Lambda, and zero-ETL integration with Amazon OpenSearch Service and Amazon Bedrock
  * It is recommended to start with the Hands-on Labs if you are new to DynamoDB

* Understood and practiced with Amazon DynamoDB:
  * Grasped the core concepts: Primary Key, Secondary Index (Global Secondary Index), naming rules and data types, Read Consistency, and Read/Write Capacity Mode
  * Learned how to create a table, and write, read, update, and query data on the Console and CloudShell, as well as create and query a Global Secondary Index
  * Learned how to configure the AWS CLI and use Python (AWS SDK) to create tables, write, read, update, and delete data, and perform query and scan operations
  * Cleaned up resources after the lab

* Understood and practiced cost and usage performance analysis with AWS Glue and Amazon Athena:
  * AWS Glue is a data preparation service for ETL (Extract - Transform - Load), with AWS Glue Studio for creating and monitoring ETL jobs and AWS Glue DataBrew for cleaning data without writing code
  * Workflow: data on S3 is turned into tables by a Glue Crawler, an ETL job converts it to Parquet format and stores it in S3, a Crawler creates the catalog, and Athena is used to query it
  * Notes: Glue requires GetObject/PutObject permissions on S3, and the S3 bucket storing Athena query results must be in the same Region as Athena
  * In the lab, worked directly with existing Parquet files to analyze cost, tagging, and cost and usage allocation, following the AWS Well-Architected Framework
  * Cleaned up resources after the lab