---
title: "Week 10 Worklog"
date: 2026-11-30
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives

* Work with the Design group to receive the detailed design (13-step flow, DynamoDB/S3 structure, multi-layer security) as the basis for building the backend.
* Create 4 Amazon DynamoDB tables, load sample data, and create an Amazon Cognito User Pool.
* Create two AWS Lambda functions (API and Worker), a Lambda Layer, and attach an Amazon SQS trigger to the Worker.
* Create a REST API on Amazon API Gateway with a Cognito Authorizer, CORS, and deploy the prod stage.
* Test the entire flow with a smoke test and hand off to the Design group for testing in Week 11.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Follow the Design group as they finalize the 13-step flow and the DynamoDB/S3 structure; only work ahead on items that do not depend on the detailed design.<br>- Check the model in Tokyo using AWS CloudShell.<br>- Create the nova-sonic-layer/python folder, install aws-sdk-bedrock-runtime[awscrt], zip it as nova-sonic-layer.zip, and create the Lambda Layer nova-sonic-dependencies.<br>- Draft an endpoint table with sample requests and responses for Person 2 so the frontend can use mock data before the API is deployed. | 30/11/2026 | 30/11/2026 | <https://aws.amazon.com/bedrock/><br><https://docs.aws.amazon.com/lambda/latest/dg/chapter-layers.html> |
| 3 | - Receive the handoff design from the Design group; cross-check the 4 DynamoDB tables (keys, attributes, VoiceSessions item types) and the session quota.<br>- Create 4 tables: Topics, VoiceSessions, Transcripts, Mistakes; enable TTL for VoiceSessions.<br>- Receive the Amazon CloudFront domain from Person 2, create the Cognito User Pool; send the User Pool ID and App Client ID to Person 2 so the frontend can configure sign-in. | 01/12/2026 | 01/12/2026 | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html><br><https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html><br><https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-managed-login.html> |
| 4 | - Use CloudShell to load 3 sample topics and the SYSTEM/CONFIG item.<br>- Receive the Audio bucket name and the two Lambda roles from Person 2, create the Lambda functions speakapp-api and speakapp-analyze-worker; attach the nova-sonic-dependencies layer to the Worker.<br>- Pre-declare the environment variables that do not depend on SQS and the Sonic role. | 02/12/2026 | 02/12/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/getting-started.html><br><https://docs.aws.amazon.com/lambda/latest/dg/configuration-envvars.html> |
| 5 | - Receive the SQS URL for speakapp-tasks and the ARN of speakapp-sonic-role from Person 2; complete the environment variables for the Lambda API, paste the code lambda_api_hoan_chinh.py, Deploy, and test with a test event (GET /api/health).<br>- Declare the environment variables for the Worker, paste the code lambda_worker_hoan_chinh.py, Deploy; after Person 2 sends and receives a test message, attach the SQS trigger speakapp-tasks (batch size = 1, maximum concurrency = 2).<br>- Create the REST API speakapp-api: resources /api, health, topics, voice-sessions and the {sessionId} branches (heartbeat, resume, complete, cancel, mistakes, audio-upload-url), me/quota; create the methods with Lambda proxy integration pointing to speakapp-api. | 03/12/2026 | 03/12/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html><br><https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html><br><https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html> |
| 6 | - Create the Cognito Authorizer speakapp-cognito-user-pool-authorizer (token source Authorization, scope openid), attach it to the methods (except GET /api/health); enable CORS for the resources called from the browser; Deploy the prod stage; verify that POST /api/voice-sessions without a token returns 401.<br>- Create the log groups /aws/lambda/speakapp-api and /aws/lambda/speakapp-analyze-worker with 30-day retention.<br>- Run a full-flow smoke test with the JWT of a test account; record and fix errors.<br>- Hand off the backend to the Design group for testing in Week 11; explain the VoiceSessions flow and how secondsUsed is calculated via heartbeat. | 04/12/2026 | 04/12/2026 | <https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html><br><https://docs.aws.amazon.com/apigateway/latest/developerguide/how-to-cors.html><br><https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/Working-with-log-groups-and-streams.html> |

### Week 10 Achievements

* Received the detailed design from the Design group and built the backend in accordance with the finalized design.
* Completed the 4 DynamoDB tables, TTL for VoiceSessions, 3 sample topics, and the SYSTEM/CONFIG item.
* Completed the Cognito User Pool with the Return URL set to the CloudFront domain; the frontend has received the sign-in parameters.
* Created and deployed the Lambda API and Lambda Worker with the Layer, and the SQS trigger is working (batch size = 1, concurrency = 2).
* The REST API speakapp-api has all endpoints, the Cognito Authorizer, CORS, and the prod stage; CloudFront can call the API via /api/*.
* The log groups of both Lambda functions retain logs for 30 days; the full-flow smoke test passed, ready for the Design group to test.