---
title: "Week 10 Worklog"
date: 2026-12-07
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

* Complete **Terraform IaC** and the **Lambda handler** for the **Hourly Near Real-Time Ingestion** pipeline (EventBridge Scheduler, Lambda, SSM Parameter Store, SQS + DLQ, CloudWatch Alarm).
* Verify the pipeline end-to-end on the AWS Console (`ap-southeast-2`) and sync historical data to S3 Bronze.
* Write the **5.1 Data Ingestion & Bronze Layer** Workshop documentation in the internship report.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Implemented Terraform IaC for the hourly ingestion pipeline: EventBridge Scheduler, Ingestion Lambda, SSM Parameter Store (`SecureString`), SQS + DLQ, and CloudWatch Alarm <br> - Wrote the Lambda ingestion handler and a sample message payload to fetch OpenAQ + Open-Meteo data and publish to SQS; committed and pushed to the project branch <br> - Drafted Workshop documentation for **5.1 Data Ingestion & Bronze Layer** (Historical Batch, Hourly Pipeline, Console Verification) in the internship report | 12/07/2026 | 12/07/2026 | <https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/scheduler_schedule> <br> <https://docs.aws.amazon.com/lambda/latest/dg/lambda-python.html> |
| 3 | - Provisioned the Hourly Ingestion infrastructure (12 AWS resources) with Terraform in `ap-southeast-2`: S3 Lifecycle transition to Glacier after 90 days, SSM Parameter Store (`SecureString`), SQS + DLQ, CloudWatch Alarm, Least-Privilege IAM Roles, Python 3.12 Lambda, and EventBridge Scheduler (`rate(1 hour)`) <br> - Synced all historical Bronze data (**9,858 objects** across AQI and weather datasets) to Amazon S3 and verified storage integrity | 12/08/2026 | 12/08/2026 | <https://developer.hashicorp.com/terraform/cli/commands/apply> <br> <https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html> |
| 4 | - Ran a Smoke Test via AWS CLI: invoked Ingestion Lambda for 5 cities (Hanoi, Ho Chi Minh City, Da Nang, Hai Phong, Can Tho) and confirmed 5 merged JSON messages were published to SQS <br> - Verified all deployed resources on the AWS Management Console (`ap-southeast-2`): EventBridge Scheduler, Lambda Configuration, CloudWatch Logs, SQS Queue + DLQ (0 failed messages), and CloudWatch Alarm in `OK` state | 12/09/2026 | 12/09/2026 | <https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html> <br> <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Alarms.html> |
| 5 | - Captured AWS Console verification screenshots across all steps (S3 Lifecycle, SSM Parameter Store, EventBridge Scheduler, Lambda Config & Logs, SQS Queues & Sample Message, CloudWatch Alarm) and finalized the bilingual **5.1 Data Ingestion & Bronze Layer** Workshop docs <br> - Documented the JSON payload schema (AQI sub-index values, `UTC+7` timezone) and 5 Bronze cleaning rules in preparation for Silver/Gold ETL handoff | 12/10/2026 | 12/10/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html> |
| 6 | - Consolidated and updated all Ingestion outputs (S3 Bronze URI, SQS queue URL, sample payload schema, and data-cleaning rules) ready for the Silver/Gold ETL stage <br> - Reviewed all Bronze handoff documentation (S3 partitioning conventions, SQS output JSON schema) and prepared integration test cases for Week 11 | 12/11/2026 | 12/11/2026 | <https://docs.aws.amazon.com/glue/latest/dg/what-is-glue.html> |

### Week 10 Achievements:

* Implemented Terraform IaC and the Lambda ingestion handler for hourly scheduling.
* Successfully provisioned 12 AWS resources in `ap-southeast-2`, synced **9,858 objects** of historical data to S3 Bronze, and verified the 5-city Smoke Test with zero DLQ errors.
* Completed the **5.1 Data Ingestion & Bronze Layer** Workshop documentation with AWS Console screenshots and handed off Bronze outputs for Silver/Gold ETL.
