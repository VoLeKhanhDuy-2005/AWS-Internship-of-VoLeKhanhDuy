---
title: "Week 6 Worklog"
date: 2026-11-06
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

* Learn about AWS Security Hub: concepts, pricing and security standards
* Practice enabling Security Hub, viewing the score of each security standard, and cleaning up resources
* Practice optimizing EC2 costs with AWS Lambda: automatically stopping/starting EC2 instances on a schedule, with Slack notifications
* Learn about and practice resource management using Tags and AWS Resource Groups

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 2   | - Learn about AWS Security Hub and security standards overview.<br>- **Practice:**<br>&emsp; + Enable Security Hub.<br>&emsp; + View the score of each security standard.<br>&emsp; + Clean up resources. | 02/11/2026 | 02/11/2026 | <https://000018.awsfcaj.com/vi/> |
| 3   | - **Practice:** Optimize EC2 costs with Lambda (preparation part)<br>&emsp; + Create a VPC, Security Group, and EC2 instance.<br>&emsp; + Create an Incoming Webhook on Slack.<br>&emsp; + Tag the instance and create an IAM Role for Lambda. | 03/11/2026 | 03/11/2026 | <https://000022.awsfcaj.com/> |
| 4   | - **Practice:** Optimize EC2 costs with Lambda (implementation part)<br>&emsp; + Create 2 Lambda functions (Python) to stop and start EC2 instances on a schedule.<br>&emsp; + Verify the results.<br>&emsp; + Clean up resources. | 04/11/2026 | 04/11/2026 | <https://000022.awsfcaj.com/5-createlambdafunction/> |
| 5   | - Learn about Tags and AWS Resource Groups overview.<br>- **Practice:** Use Tags on the Console<br>&emsp; + Create an EC2 instance with tags.<br>&emsp; + Manage tags on AWS resources.<br>&emsp; + Filter resources by tag. | 05/11/2026 | 05/11/2026 | <https://000027.awsfcaj.com/vi/> |
| 6   | - **Practice:**<br>&emsp; + Use tags with the AWS CLI.<br>&emsp; + Create a Resource Group.<br>&emsp; + Clean up resources. | 06/11/2026 | 06/11/2026 | <https://000027.awsfcaj.com/vi/> |

### Week 6 Achievements:

* Understood the overview of AWS Security Hub:
  * It is a place that aggregates, organizes, and prioritizes security alerts from multiple AWS services (such as GuardDuty, Inspector, Macie) and from partner solutions
  * It displays risks on an intuitive overview dashboard and automatically checks compliance against AWS best practices and industry standards
  * Pricing is based on the number of security checks and the number of attack events found, typically under 1 USD/month when used only for testing

* Practiced with Security Hub:
  * Learned how to enable Security Hub and view the score of each security standard
  * Cleaned up resources after completing the lab

* Practiced optimizing EC2 costs with AWS Lambda:
  * Prepared the environment (VPC, Security Group, EC2), created a Slack Incoming Webhook, tagged the instance with the environment_auto tag, and created an IAM Role granting permissions to Lambda
  * Wrote 2 Lambda functions in Python: one that scans for and stops tagged EC2 instances, and one that starts those instances again
  * The lab used a rate-based schedule (e.g., every 8 and 9 hours) for quick testing; in real production, a cron schedule should be used to run at fixed times (e.g., start at 08:00, stop at 18:00 from Monday to Friday)
  * Verified the results and cleaned up resources after the lab

* Understood and practiced resource management with Tags and Resource Groups:
  * A Tag is a label consisting of a Key and an optional Value attached to AWS resources, used to classify them by purpose, owner, or environment and to quickly identify the resources you need
  * Learned how to create an EC2 instance with tags, manage and filter resources by tag on the Console, and use tags with the AWS CLI
  * AWS Resource Groups let you manage and automate operations for multiple resources at once, and can be created based on Tags or CloudFormation stacks
  * Learned how to create a Resource Group and clean up resources after the lab