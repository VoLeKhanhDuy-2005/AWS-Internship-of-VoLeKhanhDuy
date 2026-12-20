---
title: "Blog 3"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# BEYOND RETRY: BUILDING A SELF-HEALING DATA RECONCILIATION PIPELINE FOR AWS SERVERLESS SYSTEMS

**Author:** [Nguyễn Tấn Thành](https://www.facebook.com/tan.thanh.302451/)

The audio file was clearly uploaded to Amazon S3 successfully, so why is the application stuck in the "processing" state forever?

This is a situation that can occur in Serverless systems that use many AWS services. An operation may succeed in one service but fail in another, leaving the data state across components inconsistent.

For example, an application lets users upload audio files to Amazon S3, while session information and processing status are stored in Amazon DynamoDB. After the file is uploaded successfully, an AWS Lambda function responsible for updating the session status in DynamoDB runs into an error.

The system can retry through Amazon SQS, but if all attempts fail, the message is eventually moved to a Dead-Letter Queue (DLQ). At that point, the file still exists on S3 but the metadata in DynamoDB has not been updated.

Retry can handle transient errors, but is it enough to guarantee that data across multiple services is always consistent?

The Self-Healing Data Reconciliation Pipeline architecture aims to detect, classify, and recover inconsistent data states in Serverless applications on AWS.

### WHY ISN'T RETRY ENOUGH?

In an Event-Driven architecture, services usually communicate through events or messages instead of performing every operation in a single transaction. Although this brings scalability and reduces dependencies between components, it also creates some situations that need attention.

**Failure scenario:**

1. The user uploads an audio file to Amazon S3 successfully.
2. S3 emits an event announcing a new object.
3. Lambda receives the event and updates the metadata in DynamoDB.
4. Lambda encounters an error while updating DynamoDB.
5. SQS retries the message according to its configuration.
6. After exceeding the allowed number of receives, the message is moved to the DLQ.

**Result:**

- **Amazon S3:** The audio file still exists.
- **Amazon DynamoDB:** The session still has the UPLOADING status.
- **Application:** Displays a status that does not reflect the actual situation.

The issue is that Retry mainly handles re-executing a failed operation. It does not automatically check and repair data that has diverged between services. Therefore, the system needs an additional Data Reconciliation mechanism.

### SOLUTION ARCHITECTURE

![Self-Healing Data Reconciliation Pipeline architecture](/images/3-BlogsPosted/post3.jpg)

- **Amazon S3:** Stores the audio files.
- **Amazon DynamoDB:** Stores metadata and session status.
- **Amazon EventBridge:** Receives and routes events.
- **Amazon SQS + DLQ:** Buffers messages, retries, and isolates failed messages.
- **AWS Lambda:** Processes events, detects inconsistencies, and recovers data.
- **EventBridge Scheduler:** Triggers reconciliation periodically.
- **Amazon CloudWatch:** Monitors logs, metrics, and alarms.
- **S3 Inventory:** Provides the list of objects for auditing.
- **AWS Glue:** Processes and normalizes data for reconciliation.
- **Amazon Athena:** Queries data for analysis.

The reconciliation process is divided into four steps:

#### 1. DETECTION - DETECTING INCONSISTENT DATA

A Lambda function is triggered periodically through EventBridge Scheduler.

The function:

- Queries DynamoDB to find sessions that have been in the UPLOADING status longer than the defined threshold.
- Uses a DynamoDB GSI to find candidate records.
- Re-reads data from the base table to verify the current status.
- Uses Amazon S3 HeadObject to check whether the corresponding object exists.

Note: A DynamoDB GSI supports eventual consistency, so query results should only be used to identify records to check. Before recovering, the data must be verified again from the base table.

#### 2. CLASSIFICATION - CLASSIFYING INCONSISTENCIES

After checking, the system can classify the following situations:

- S3 has the object, but the DynamoDB session is still in the UPLOADING status.
- S3 has no object, but the DynamoDB metadata still records the object.
- S3 has the object, but DynamoDB cannot find the corresponding metadata.

Classification helps the system choose an appropriate handling approach instead of applying a single recovery action to all cases.

#### 3. RECOVERY - RECOVERING DATA

Records identified as inconsistent are sent to the Recovery Queue.

The Recovery Worker (Lambda) receives the message and:

- Re-reads the current session status.
- Checks whether the object exists on S3.
- Determines the appropriate recovery action.
- Updates DynamoDB using a Conditional Write.

When the object still exists but the metadata has not been updated, the worker can move the session to a status suited to the next step of the process. Using ConditionExpression helps avoid overwriting data if the status has changed after reconciliation detected the inconsistency.

#### 4. PREVENTING DUPLICATE PROCESSING & HANDLING EXCEPTIONS

An important issue in distributed systems is that the same message can be processed multiple times. Therefore, the Recovery Worker must ensure Idempotency:

- Verify the status before performing an update.
- Only act when the conditions are appropriate.
- Avoid creating side effects when receiving the same message again.
- Send cases that cannot be handled automatically to the DLQ or a manual review process.

In addition, a Grace Period should be set to avoid reconciling too early while the original processing flow is still in progress.

Beyond scheduled inconsistency detection, the system can extend its data auditing capability in batches. The proposed components:

- **Amazon S3 Inventory:** Generates periodic reports about the objects in S3.
- **Amazon DynamoDB Export to S3:** Exports DynamoDB data to S3 for analysis. This feature requires DynamoDB Point-in-Time Recovery (PITR).
- **AWS Glue:** Catalogs and processes data from the export sources.
- **Amazon Athena:** Queries data to find inconsistent records.

Processing flow:

S3 Inventory + DynamoDB Export -> S3 -> AWS Glue -> Amazon Athena

For example, you can run queries to find:

- Objects that exist on S3 but have no corresponding metadata.
- Metadata that records an object but the object cannot be found on S3.
- Sessions whose status has not changed for a long time.

A point to distinguish: S3 Inventory is for periodic auditing, not a real-time detection mechanism. Therefore, it complements the reconciliation workflow rather than replacing Event-Driven Processing.

### CONCLUSION

From designing this architecture, three key takeaways can be drawn:

1. Retry re-executes failed operations, but does not guarantee that data across multiple services is always consistent.
2. In an Event-Driven system, duplicate events and duplicate messages are situations that must be accounted for. Processing operations need to be designed so that they can be repeated safely.
3. Event-driven processing reacts quickly to events, while reconciliation checks for and detects inconsistencies that the normal processing flow may miss.

### REFERENCES

- [Amazon S3 Event Notifications](https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.html)
- [Using Lambda with Amazon SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)
- [DynamoDB Condition Expressions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html)
- [Amazon EventBridge Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html)
- [Amazon S3 Inventory](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-inventory.html)
- [Exporting DynamoDB table data to S3](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/S3DataExport.HowItWorks.html)
- [Original post on AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2371631426935149)