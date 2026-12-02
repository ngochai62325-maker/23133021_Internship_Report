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

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | *(To be updated)* | 11/30/2026 | 11/30/2026 | |
| 3 | - Refined the **AWS IAM Role & STS AssumeRole** blog post for Facebook <br> - Redesigned the Cross-Account `AssumeRole` architecture diagram in draw.io <br> - **Practice:** <br>&emsp; + Created S3 bucket and `DemoAuditRole` (`s3:GetObject`, `sts:ExternalId`) <br>&emsp; + Used AWS Lambda (Python 3.12) to test `sts:AssumeRole` and S3 Least Privilege <br>&emsp; + Cleaned up lab resources <br> - Published the blog post and diagram to AWS Study Group | 12/01/2026 | 12/01/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/confused-deputy.html> <br> <https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html> |
| 4 | *(To be updated)* | 12/02/2026 | 12/02/2026 | |
| 5 | *(To be updated)* | 12/03/2026 | 12/03/2026 | |
| 6 | *(To be updated)* | 12/04/2026 | 12/04/2026 | |

### Week 9 Achievements:

* Finalized and published the blog post on **AWS IAM Role, STS AssumeRole, and Confused Deputy mitigation** to AWS Study Group.
* Completed the Cross-Account `AssumeRole` architecture diagram following AWS Architecture Icons guidelines in draw.io.
* Verified hands-on on AWS using Lambda + Python (`boto3`):
  * Missing `sts:ExternalId` blocked (`AccessDenied`).
  * Valid `sts:ExternalId` issued temporary credentials (1h).
  * `s3:GetObject` succeeded, `s3:DeleteObject` blocked (`AccessDenied`).
