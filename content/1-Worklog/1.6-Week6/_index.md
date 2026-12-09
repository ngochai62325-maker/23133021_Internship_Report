---
title: "Week 6 Worklog"
date: 2026-11-09
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

* Study serverless ingestion and messaging services: **AWS Lambda**, **EventBridge Scheduler**, **SQS/DLQ**, and **SSM Parameter Store**.
* Understand S3 partitioning, **AWS Glue**, **Amazon Athena**, and **Amazon QuickSight** in a Data Lakehouse workflow.
* Practice designing scheduled data ingestion pipelines and optimizing storage formats on Amazon S3.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Studied **AWS Lambda** & event-driven patterns on Skill Builder: <br>&emsp; + Built Python (`boto3`) handlers, configured Execution Roles, timeout, and memory <br>&emsp; + Inspected execution logs in Amazon CloudWatch | 11/09/2026 | 11/09/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/lambda-python.html> <br> <https://skillbuilder.aws/> |
| 3 | - Studied **Amazon EventBridge Scheduler** (hourly triggers) and **Amazon SQS + Dead-Letter Queue (DLQ)** for buffering and failure isolation <br> - Practiced storing API keys as `SecureString` in **AWS Systems Manager (SSM) Parameter Store** instead of hard-coding secrets | 11/10/2026 | 11/10/2026 | <https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html> <br> <https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html> |
| 4 | - Studied **Amazon S3 Partitioning** (`year=/month=/day=`), **AWS Glue Data Catalog / ETL**, **Amazon Athena**, and **Amazon QuickSight** <br> - Reviewed Data & Analytics guides on Cloud Journey | 11/11/2026 | 11/11/2026 | <https://cloudjourney.awsfcaj.com/6-dataandanalytic/> <br> <https://docs.aws.amazon.com/athena/latest/ug/partitions.html> |
| 5 | - Studied the **Medallion architecture (Bronze – Silver – Gold)** and serverless Data Lakehouse design patterns on AWS <br> - Learned folder layout conventions, Parquet/JSON formats, and query cost optimization with Amazon Athena | 11/12/2026 | 11/12/2026 | <https://docs.aws.amazon.com/decision-guides/latest/decision-guides/analytics-on-aws-how-to-choose.html> <br> <https://docs.aws.amazon.com/athena/latest/ug/columnar-storage.html> |
| 6 | - Practiced calling external REST APIs with Python (`requests` / `urllib`) and uploading JSON payloads to Amazon S3 via `boto3` <br> - Studied API rate-limit handling, retries with exponential backoff, and timezone normalization (`UTC+7`) | 11/13/2026 | 11/13/2026 | <https://docs.aws.amazon.com/boto3/latest/reference/services/s3.html> <br> <https://docs.aws.amazon.com/sdkref/latest/guide/feature-retry-behavior.html> |

### Week 6 Achievements:

* Understood how to combine EventBridge Scheduler, Lambda, SSM Parameter Store, and SQS/DLQ for scheduled data ingestion.
* Understood multi-layer Data Lakehouse organization and S3 partitioning best practices for analytical queries.
* Practiced ingesting external API data into Amazon S3 with Python, including rate-limit handling and retry logic.
