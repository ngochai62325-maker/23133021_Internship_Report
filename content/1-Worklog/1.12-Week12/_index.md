---
title: "Week 12 Worklog"
date: 2026-12-21
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Week 12 Objectives:

* Present the live **Workshop Demo** / project Q&A (following the **12/20/2026** submission deadline) and incorporate mentor/reviewer feedback.
* Verify all AWS resource **Clean-up** steps (`terraform destroy`) and confirm zero unexpected charges in **AWS Budgets / Billing**.
* Wrap up lessons learned and complete internship offboarding procedures by **01/01/2027**.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon – Tue | - Reviewed the **Demo Workshop** script for my assigned scope (Ingestion architecture, Bronze layer, and Terraform IaC) and prepared answers for anticipated Q&A topics (Serverless design, SQS + DLQ buffering, S3 Lifecycle cost optimization) <br> - Rehearsed (dry-run) my Demo segment, checking pacing and transitions between architecture diagrams and the AWS Management Console | 12/21/2026 | 12/22/2026 | <https://docs.aws.amazon.com/wellarchitected/latest/framework/cost-optimization.html> |
| Wed – Thu | - Completed the **Demo Workshop** presentation for the Ingestion & Bronze layer of **Serverless Urban AQI & Weather Data Lakehouse on AWS**, answering technical Q&A and noting reviewer feedback <br> - Executed full AWS **Clean-up** for the Ingestion infrastructure via `terraform destroy` (EventBridge Scheduler, Lambda, SQS/DLQ, SSM Parameter, CloudWatch Alarm, IAM Roles, and S3 bucket) and verified zero orphaned resources in `ap-southeast-2` | 12/23/2026 | 12/24/2026 | <https://developer.hashicorp.com/terraform/cli/commands/destroy> |
| 6 | - Checked **AWS Billing & Cost Management** and **AWS Budgets** to verify zero unexpected charges after infrastructure teardown <br> - Archived learning notes and consolidated key AWS engineering takeaways from the internship | 12/25/2026 | 12/25/2026 | <https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html> |
| Mon – Fri *(Final week)* | - Reflected on the 12-week **First Cloud AI Journey (FCAJ)** internship, summarizing lessons learned in Cloud architecture and team collaboration <br> - Completed final wrap-up and internship offboarding (**01/01/2027**) | 12/28/2026 | 01/01/2027 | <https://cloudjourney.awsfcaj.com/> |

### Week 12 Achievements:

* Successfully presented the team's **Demo Workshop** and incorporated mentor feedback.
* Completed 100% AWS resource teardown via `terraform destroy` and confirmed zero unexpected charges in AWS Billing/Budgets.
* Completed the 12-week **First Cloud AI Journey (FCAJ)** internship (**10/01/2026 – 01/01/2027**).
