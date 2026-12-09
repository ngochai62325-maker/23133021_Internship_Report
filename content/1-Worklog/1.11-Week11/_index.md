---
title: "Week 11 Worklog"
date: 2026-12-14
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

* Integrate **Bronze** ingestion outputs with the team's **Silver** and **Gold** processing layers.
* Run end-to-end validation and verify logs, metrics, and alarms in **Amazon CloudWatch**.
* Estimate monthly operating costs with **AWS Pricing Calculator**, record/prepare the **Demo**, and finalize all bilingual report sections (**Worklog**, **Proposal**, **Blogs**, **Events**, **Workshop**, **Self-evaluation**, **Feedback**).
* Deploy the report to GitHub Pages, review deliverables, and submit on **FCAJ Portal** / **FCAJ Submission** by the deadline (**12/20/2026**).

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Verified data integration from S3 Bronze and SQS into the **Silver** layer (schema alignment, Parquet format, and time partitioning) <br> - Reconciled record counts and validated handling rules for negative/missing values between Bronze inputs and the Silver layer | 12/14/2026 | 12/14/2026 | <https://docs.aws.amazon.com/glue/latest/dg/populate-catalog-methods.html> |
| 3 | - Tested downstream data flow from **Bronze** through **Silver** to **Gold** with verification queries in **Amazon Athena** <br> - Executed end-to-end pipeline checks from EventBridge Scheduler → Ingestion Lambda → SQS → downstream processing; monitored logs, metrics, and CloudWatch Alarm status | 12/15/2026 | 12/15/2026 | <https://docs.aws.amazon.com/athena/latest/ug/what-is.html> |
| 4 | - Prepared and reviewed monthly Serverless operating cost estimates (focusing on Ingestion and S3 Bronze storage) on **AWS Pricing Calculator** against AWS Free Tier limits <br> - Finalized the **Proposal** section (problem statement, architecture, technical solution, cost estimation) in both Vietnamese and English | 12/16/2026 | 12/16/2026 | <https://calculator.aws/> |
| 5 | - Consolidated and finalized all **Workshop** chapters (from Ingestion and ETL to querying/visualization and resource Clean-up) <br> - Prepared the Demo script and recorded a walkthrough video demonstrating the live Ingestion & Bronze layer workflow on the AWS Console | 12/17/2026 | 12/17/2026 | <https://docs.aws.amazon.com/wellarchitected/latest/framework/framework.html> |
| 6 | - Completed the remaining report sections: **Blogs Posted**, **Events Participated**, **Self-evaluation**, and **Feedback** across both Vietnamese and English versions <br> - Proofread text, table formatting, diagrams/screenshots, and reference links across the entire report | 12/18/2026 | 12/18/2026 | <https://cloudjourney.awsfcaj.com/> |
| Sat | - Reviewed full bilingual consistency (VI/EN) across all 7 report sections and verified site rendering <br> - Deployed the finalized report to **GitHub Pages** and verified live browser access | 12/19/2026 | 12/19/2026 | <https://docs.github.com/en/pages> |
| Sun | - Performed final checks on all report links, badge verification, blog posts, event records, and project deliverables <br> - Submitted the complete internship report package on **FCAJ Portal / FCAJ Submission** by the **12/20/2026** deadline | 12/20/2026 | 12/20/2026 | <https://cloudjourney.awsfcaj.com/> |

### Week 11 Achievements:

* Integrated and validated the end-to-end data pipeline from **Bronze** to **Silver** and **Gold**, confirming stable operation in CloudWatch.
* Completed the AWS Pricing Calculator cost estimate, Demo script/video, and all 7 bilingual report sections.
* Deployed the report to GitHub Pages and submitted on **FCAJ Portal / FCAJ Submission** on time (**12/20/2026**).
