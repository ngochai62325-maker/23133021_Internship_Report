---
title: "Week 8 Worklog"
date: 2026-11-23
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

* Deep-dive into **Trust Policy vs. Permissions Policy** evaluation in `sts:AssumeRole` (Same-account and Cross-account).
* Analyze both **Confused Deputy** scenarios and write the complete technical blog draft.
* Design the Cross-Account `AssumeRole` diagram in draw.io and align on the team's Git repository structure.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Studied how AWS evaluates `sts:AssumeRole` permissions: <br>&emsp; + Same-account behavior (specific Principal ARN vs. `root` + `aws:PrincipalArn` condition) <br>&emsp; + Cross-account requirement where both caller identity policy and target Trust Policy must allow the call | 11/23/2026 | 11/23/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_manage-assume.html> <br> <https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html> |
| 3 | - Analyzed two **Confused Deputy** scenarios: <br>&emsp; + Third-Party SaaS access and why `sts:ExternalId` works without being a secret <br>&emsp; + AWS Service Principals and scoping with `aws:SourceArn` / `aws:SourceAccount` <br> - Outlined the technical blog post for AWS Study Group | 11/24/2026 | 11/24/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/confused-deputy.html> <br> <https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_common-scenarios_third-party.html> |
| 4 | - Drafted the full technical blog post <br> - Added JSON Condition policy examples and cross-checked technical accuracy against AWS Docs | 11/25/2026 | 11/25/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_common-scenarios_third-party.html> |
| 5 | - Designed the Cross-Account `AssumeRole` flow diagram in **draw.io**, refining layout and arrows to clearly show the STS call and temporary credentials issuance | 11/26/2026 | 11/26/2026 | <https://app.diagrams.net/> |
| 6 | - Finalized the technical blog draft and supporting architecture diagram <br> - Aligned with the team on the repository folder structure, `.gitignore` rules, and branching workflow ahead of repo initialization <br> - Received the **$20 AWS Credit** milestone from AWS Builder Center | 11/27/2026 | 11/27/2026 | <https://docs.github.com/en/get-started/using-git/about-git> |

### Week 8 Achievements:

* Completed the technical blog draft on **AWS IAM Role, STS AssumeRole & Confused Deputy** grounded in official AWS Docs.
* Finished the supporting Cross-Account `AssumeRole` architecture diagram in draw.io.
* Agreed with the team on the directory layout and Git branching workflow for the team's project repository.
* Received the **$20 AWS Credit** milestone (`11/27/2026`) to support upcoming AWS deployment and testing.
