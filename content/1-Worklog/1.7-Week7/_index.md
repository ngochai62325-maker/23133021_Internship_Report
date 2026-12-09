---
title: "Week 7 Worklog"
date: 2026-11-16
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

* Review the 6 pillars of the **AWS Well-Architected Framework**, focusing on **Security** and **Cost Optimization** for serverless workloads.
* Practice drawing standard AWS architecture diagrams in **draw.io** using official AWS Architecture Icons.
* Learn **Terraform IaC** basics for AWS, pick a technical blog topic, and attend the 11/21 community event.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Studied the **AWS Well-Architected Framework** overview and its 6 cloud architecture pillars <br> - Reviewed serverless design patterns for minimizing operational overhead and scaling automatically with demand | 11/16/2026 | 11/16/2026 | <https://docs.aws.amazon.com/wellarchitected/latest/framework/framework.html> |
| 3 | - Deep-dived into the **Security** and **Cost Optimization** pillars of the AWS Well-Architected Framework: <br>&emsp; + Least-Privilege IAM Users/Roles and secret management with SSM Parameter Store <br>&emsp; + Cost optimization strategies for serverless services within AWS Free Tier limits | 11/17/2026 | 11/17/2026 | <https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html> <br> <https://docs.aws.amazon.com/wellarchitected/latest/framework/cost-optimization.html> |
| 4 | - Practiced drawing AWS architecture diagrams in **draw.io** using official **AWS Architecture Icons** <br> - Modeled event-driven data ingestion flows: EventBridge Scheduler → Lambda → SSM / SQS (+ DLQ) → Amazon S3 | 11/18/2026 | 11/18/2026 | <https://app.diagrams.net/> <br> <https://aws.amazon.com/architecture/icons/> |
| 5 | - Studied **Terraform IaC** fundamentals for AWS: `provider "aws"`, `aws_s3_bucket`, variables/outputs, and `.gitignore` rules for `.terraform/` and `*.tfstate` | 11/19/2026 | 11/19/2026 | <https://developer.hashicorp.com/terraform/tutorials/aws-get-started> |
| 6 | - Selected the technical blog topic: **AWS IAM Role, STS AssumeRole & Confused Deputy Mitigation** <br> - Collected official reference material from AWS IAM User Guide and AWS STS API Reference | 11/20/2026 | 11/20/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_manage-assume.html> <br> <https://docs.aws.amazon.com/IAM/latest/UserGuide/confused-deputy.html> |
| Sat | - Attended the AWS/FCAJ community event at the Bitexco office (11/21/2026): listened to practical sharing sessions and exchanged ideas with other intern teams | 11/21/2026 | 11/21/2026 | <https://hcm-rules.awsfcaj.com/> |

### Week 7 Achievements:

* Solidified Security (Least Privilege, secret management) and Cost Optimization principles from the AWS Well-Architected Framework.
* Practiced creating clean AWS architecture diagrams in draw.io using official AWS Architecture Icons.
* Learned Terraform fundamentals to provision S3, EventBridge, Lambda, and SQS as code.
* Locked in the blog topic and AWS Docs references, and attended the 11/21 community event to network and exchange Workshop preparation ideas with other teams.
