---
title: "Week 9 Worklog"
date: 2026-11-23
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives

* Hold a team meeting with the Design group to agree on the SpeakApp topic and the problem scope, and to split the work into a Design group and an Implementation group.
* Understand the 6-layer serverless architecture and the processing flow from the web interface to the voice conversation AI, focusing on the backend.
* Learn about the backend services: Amazon DynamoDB, Amazon Cognito, Amazon API Gateway + AWS Lambda, AWS STS, Amazon SQS + Lambda Worker, and Amazon Bedrock with Nova 2.5 Sonic.
* Draft the least-privilege permission list for the Lambda API and Lambda Worker so that Person 2 can create the IAM roles in Week 10.
* Agree with Person 2 on the connection parameters and the order of provisioning resources based on dependencies.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Hold a team meeting with the Design group: agree on the SpeakApp topic, the problem scope, and the parts outside the workshop scope; split into the Design group and the Implementation group (Person 1 backend, Person 2 DevOps).<br>- Read the workshop overview document, focusing on the Cognito, API, Lambda, and DynamoDB sections.<br>- Sign in to the Console with the IAM user (nguoi1-backend), save the credentials, select the Tokyo Region, and try opening AWS CloudShell. | 23/11/2026 | 23/11/2026 | [AI Speakapp Workshop overview document](/vi/2-proposal/) |
| 3 | - Learn about the voice session request flow (Voice Broker): check the quota, assume the Sonic IAM role via AWS STS with a session policy, and return short-lived credentials to the browser.<br>- Learn about API Gateway with Lambda proxy integration and the Cognito Authorizer for JWT authentication.<br>- Learn about Amazon Bedrock with Nova 2.5 Sonic: used for both voice conversation and error analysis. | 24/11/2026 | 24/11/2026 | <https://youtu.be/pZ2fgEFK3Vs?si=ImZ92teFNgyC4zHw><br><https://aws.amazon.com/bedrock/><br><https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html><br><https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-nova-2-5-sonic.html> |
| 4 | - Learn about DynamoDB: design 4 tables (Topics, VoiceSessions, Transcripts, Mistakes), partition key and sort key; single-table design with multiple item types for VoiceSessions (SESSION, LOCK#ACTIVE, DAY, SYSTEM/CONFIG, SLOT); conditional writes, TransactWriteItems, TTL with ttlDeleteAfter, Query, Scan, ConsistentRead.<br>- Learn about the Cognito User Pool: SPA-type app client, sign-in with email, self-registration, return URL, and JWT structure. | 25/11/2026 | 25/11/2026 | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html><br><https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_TransactWriteItems.html><br><https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis-iam.html><br><https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html><br><https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html> |
| 5 | - Learn about SQS and DLQ (dead-letter queue), and the Lambda SQS trigger (batch size, maximum concurrency) to preserve each user's session quota.<br>- Learn how the Worker calls InvokeModelWithBidirectionalStream (opening and closing a session with the events in the correct order), validates the output JSON against a fixed schema, and uses conditional writes to avoid creating duplicate records.<br>- Draft the least-privilege permission list to send to Person 2: the Lambda API needs DynamoDB (4 tables), SQS send message, S3 PutObject on the audio prefix, sts:AssumeRole for the Sonic role, and logging; the Lambda Worker needs DynamoDB, bedrock:InvokeModel on the same model ARN, receive and delete SQS messages, and logging. | 26/11/2026 | 26/11/2026 | <https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html><br><https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html><br><https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html><br><https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html> |
| 6 | - Agree with Person 2 on the connection parameters: Cognito User Pool ID, App Client ID, API endpoint, and the CORS origin set to the Amazon CloudFront domain; and the values Person 2 will hand back (SQS URL, Audio bucket name, and the two Lambda roles).<br>- Join the consolidation session with the Design group to agree on the 6-layer framework and technical constraints: HTTPS to enable the microphone, STS credentials combined with maxSeconds and heartbeat, separating the two S3 buckets, and a limit of 20 concurrent sessions.<br>- Draft the detailed Week 10 plan in dependency order. | 27/11/2026 | 27/11/2026 | [AI Speakapp Workshop overview document](/vi/2-proposal/)<br><https://youtu.be/pZ2fgEFK3Vs?si=ImZ92teFNgyC4zHw> |

### Week 9 Achievements

* Confirmed Person 1's role as AI & Backend lead and the backend scope of the workshop.
* Understood the Voice Broker flow, how to control quotas with DynamoDB, and the asynchronous error analysis flow via SQS and the Worker.
* Prepared the least-privilege permission list for the Lambda API and Lambda Worker and sent it to Person 2.
* Prepared a table of connection parameters and a dependency table between the two members, ready to receive the detailed design in Week 10.