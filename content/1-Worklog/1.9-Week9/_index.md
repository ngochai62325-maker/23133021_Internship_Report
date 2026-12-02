---
title: "Week 9 Worklog"
date: 2026-12-01
weight: 1
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

* Finalize the technical blog post and architecture diagram on AWS IAM Role & STS AssumeRole and publish it to the AWS Study Group community.
* Hands-on verification of temporary credentials (`sts:AssumeRole`), Confused Deputy mitigation (`sts:ExternalId`), and Least Privilege enforcement on AWS.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | *(To be updated)* | 11/30/2026 | 11/30/2026 | |
| 3 | - Reviewed, refined, and finalized the technical blog post **"AWS IAM Role & STS AssumeRole: Issuing Temporary Credentials Safely and Preventing Confused Deputy"** (improved readability for Facebook, added `sts:ExternalId` JSON `Condition` snippet) <br> - Redesigned the Cross-Account `AssumeRole` architecture diagram in draw.io following AWS Architecture Icons guidelines (`EC2`, `AWS STS`, `IAM Role`, `Amazon S3`, `Trust Policy`, `Permissions Policy`) and exported a clean white-background PNG <br> - **Hands-on verification on AWS (Lambda + IAM + STS + S3):** <br>&emsp; + Created an S3 bucket with `test.txt` and configured `DemoAuditRole` (Permissions Policy allowing only `s3:GetObject`, Trust Policy enforcing `sts:ExternalId`) <br>&emsp; + Created an AWS Lambda function (Python 3.12), adjusted timeout to 15s, and granted `sts:AssumeRole` to the Lambda Execution Role <br>&emsp; + Verified all 4 test cases: missing `ExternalId` returned `AccessDenied`; valid `ExternalId` issued 1-hour temporary credentials; `s3:GetObject` succeeded; `s3:DeleteObject` returned `AccessDenied` (Least Privilege) <br>&emsp; + Cleaned up lab resources after verification <br> - Formatted and published the blog post with the architecture diagram to the **AWS Study Group** community | 12/01/2026 | 12/01/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/confused-deputy.html> <br> <https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html> <br> <https://www.facebook.com/groups/awsstudygroupfcj> |
| 4 | *(To be updated)* | 12/02/2026 | 12/02/2026 | |
| 5 | *(To be updated)* | 12/03/2026 | 12/03/2026 | |
| 6 | *(To be updated)* | 12/04/2026 | 12/04/2026 | |

### Week 9 Achievements:

* Finalized and published the technical blog post on **AWS IAM Role, AWS STS (`sts:AssumeRole`), and Confused Deputy mitigation** to the AWS Study Group community.
* Produced a clean Cross-Account `AssumeRole` architecture diagram in draw.io compliant with AWS Architecture Icons guidelines.
* Completed hands-on verification on AWS using AWS Lambda + Python (`boto3`):
  * Missing `sts:ExternalId` → blocked with `AccessDenied`.
  * Valid `sts:ExternalId` → successfully issued 1-hour temporary credentials.
  * S3 access with temporary credentials: `s3:GetObject` succeeded while `s3:DeleteObject` was blocked with `AccessDenied` (Least Privilege enforced).
