---
title: "Week 9 Worklog"
date: 2026-12-01
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

* Finalize and publish the technical blog post on AWS IAM Role & STS AssumeRole to AWS Study Group.
* Verify `sts:AssumeRole`, `sts:ExternalId` (Confused Deputy), and Least Privilege hands-on on AWS.
* Build and refactor the Bronze-layer data ingestion pipeline (OpenAQ & Open-Meteo) for the **Urban AQI & Weather Lakehouse on AWS** project.
* Audit collected Bronze datasets and provision the Amazon S3 Bronze Lakehouse bucket using Terraform IaC.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Reviewed the **AWS IAM Role & STS AssumeRole** blog draft, prepared the Lambda (`boto3`) hands-on test scenario, and double-checked Trust Policy condition keys | 11/30/2026 | 11/30/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_manage-assume.html> |
| 3 | - Refined the **AWS IAM Role & STS AssumeRole** blog post for Facebook <br> - Redesigned the Cross-Account `AssumeRole` architecture diagram in draw.io <br> - **Practice:** <br>&emsp; + Created S3 bucket and `DemoAuditRole` (`s3:GetObject`, `sts:ExternalId`) <br>&emsp; + Used AWS Lambda (Python 3.12) to test `sts:AssumeRole` and S3 Least Privilege <br>&emsp; + Cleaned up lab resources <br> - Published the blog post and diagram to AWS Study Group | 12/01/2026 | 12/01/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/confused-deputy.html> <br> <https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html> |
| 4 | - Synced the team's project repository and created a dedicated development branch for the Ingestion module <br> - Inspected OpenAQ v3 API endpoints and the public `openaq-data-archive` S3 bucket to design the Bronze-layer download scripts | 12/02/2026 | 12/02/2026 | <https://docs.openaq.org/> |
| 5 | - Built and refactored the historical Bronze data ingestion pipeline for **Urban AQI & Weather Lakehouse**: <br>&emsp; + Queried OpenAQ v3 API to filter 34 valid monitoring stations across Vietnam <br>&emsp; + Downloaded hourly compressed AQI archives (`.csv.gz`) from the public `openaq-data-archive` S3 bucket <br>&emsp; + Downloaded hourly weather JSON data from Open-Meteo Archive API with retry logic and rate-limit (HTTP 429) handling <br> - Added station-splitting logic so team members could run parallel downloads <br> - Added an environment configuration template and excluded raw data files from Git tracking | 12/03/2026 | 12/03/2026 | <https://docs.openaq.org/> <br> <https://open-meteo.com/en/docs/historical-weather-api> |
| 6 | - Completed historical Bronze data collection across all 34 monitoring stations in Vietnam (9,755 OpenAQ `.csv.gz` files with 2,224,104 rows and 102 Open-Meteo weather JSON files) <br> - Built a Bronze data audit script to inspect file counts, row counts, null values, anomalies, and date coverage, exporting a summary audit report <br> - Flagged 4 stations with negative measurements for downstream Data Quality handling in the Silver layer <br> - Initialized Terraform IaC configuration for the Amazon S3 Bronze Lakehouse bucket with public access blocking | 12/04/2026 | 12/04/2026 | <https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket> <br> <https://pandas.pydata.org/docs/> |
| Sun | - Finalized the Terraform IaC configuration for the Amazon S3 Bronze Lakehouse bucket with public access blocking and bucket URI output <br> - Ran `terraform apply` to provision the S3 Bronze Lakehouse bucket on AWS <br> - Updated `.gitignore` to exclude local Terraform state and provider artifacts, then pushed the configuration to the project repository | 12/06/2026 | 12/06/2026 | <https://developer.hashicorp.com/terraform/cli/commands/apply> <br> <https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket_public_access_block> |

### Week 9 Achievements:

* Finalized and published the technical blog post on **AWS IAM Role, STS AssumeRole, and Confused Deputy mitigation** to AWS Study Group along with its architecture diagram in draw.io.
* Verified `sts:AssumeRole`, `sts:ExternalId`, and Least Privilege hands-on on AWS using Lambda (`boto3`).
* Built a modular historical Bronze ingestion pipeline supporting parallel downloads for both OpenAQ and Open-Meteo.
* Completed historical Bronze data collection and auditing across 34 stations in Vietnam (9,755 OpenAQ files, 2,224,104 rows, and 102 weather JSON files), flagging 4 stations with negative readings for Silver-layer Data Quality handling.
* Finalized the Terraform IaC configuration and provisioned the Amazon S3 Bronze Lakehouse bucket with public access blocking on AWS.
