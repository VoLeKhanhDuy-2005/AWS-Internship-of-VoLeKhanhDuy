---
title: "Week 11 Worklog"
date: 2026-12-07
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives

* Support the Design group in testing as real users, receive feedback, and fix the backend.
* Verify that the backend works correctly with AWS WAF and Amazon CloudWatch alarms (configured by Person 2): valid requests still pass through, and AWS Lambda errors and DLQ messages trigger alarms.
* Complete the AI & Backend report section (section 5.1) on Hugo with supporting screenshots.
* Conduct a cross-review with the Design group on service names, figures, workflows, and costs; clean up the backend resources.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Support the Design group in testing the main flow on the deployed frontend (HTTPS, Amazon Cognito sign-up and sign-in, topic list, microphone permission, voice conversation); monitor the Amazon CloudWatch Logs of speakapp-api and speakapp-analyze-worker to handle incidents promptly.<br>- Work with Person 2: hand back the Cognito parameters and the API endpoint, and verify the APIs routed through Amazon CloudFront. | 07/12/2026 | 07/12/2026 | [AI Speakapp Workshop overview document](/vi/2-proposal/) |
| 3 | - Receive feedback from the Design group's edge-case scenarios and cross-check against the backend: the maxSeconds counter, the limit of 1 session per user, the resume limit, cancel, complete with automatic retry up to 3 times, transcripts, and the mistake history.<br>- Fix the code and Lambda environment variables based on the test results, and redeploy. | 08/12/2026 | 08/12/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/configuration-envvars.html> |
| 4 | - After the Design group completes testing, work with Person 2 to finalize security and monitoring.<br>- Verify the alarms from the backend side: intentionally trigger an error in the Lambda API to fire speakapp-api-errors; send a message with an invalid schema so the Worker fails 3 times, the message goes to the DLQ (dead-letter queue), and the alarm sends an email.<br>- Check the Worker's behavior: JSON schema validation, conditional writes that prevent duplicate mistakes, and the analysisStatus values of Transcripts. | 09/12/2026 | 09/12/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics.html> |
| 5 | - Compile the AI & Backend configuration report, convert it to Hugo markdown, and organize the supporting screenshots and the two backend code files.<br>- Review the Design group's final cost estimate. | 10/12/2026 | 10/12/2026 | <https://calculator.aws/#/estimate?id=77dce1f3537fc0b300520069348b2ce48b5f00ff> |
| 6 | - Work with the Design group on a cross-review: cross-check service names, figures, and workflows across the Proposal, the Workshop Overview, and the configuration report.<br>- Test the entire system with the team: sign-in, requesting a voice session, conversation, and saving transcripts and the mistake history.<br>- Clean up the backend resources in dependency order, taking screenshots at each step: Amazon API Gateway speakapp-api, the two Lambda functions, the nova-sonic-dependencies layer, the Cognito User Pool, the 4 DynamoDB tables, and 2 log groups.<br>- Review the report, cross-check the screenshots and finalize the worklog. | 11/12/2026 | 11/12/2026 | [AI Speakapp Workshop overview document](/vi/2-proposal/) |

### Week 11 Achievements

* Supported the Design group in successfully testing the main flow (sign-in, voice conversation, session limits, mistake history); fixed and redeployed the backend based on feedback.
* Confirmed that the backend works correctly with AWS WAF; the Lambda error and DLQ alarms were verified via email.
* Completed the AI & Backend report (5.1) on Hugo with supporting screenshots and the source code of the two Lambda functions.
* Figures are aligned with the Design group, and costs were reviewed against the estimate of USD 76.50/month.
* Finished cleaning up the backend resources in the correct dependency order.