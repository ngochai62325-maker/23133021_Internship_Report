---
title: "Event 3"
date: 2026-10-31
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# First Cloud AI Journey: Community Day (FCAJ Community Day)

### Event Details

* **Date:** Saturday, October 31, 2026 (08:30 – 12:30)
* **Location:** 26th Floor, Bitexco Financial Tower, 02 Hai Trieu Street, Saigon Ward, Ho Chi Minh City
* **Role:** Attendee

### Key Takeaways

#### 1. AWS Learning Roadmap & Student Resources (**Truong Minh Tuan** – FCAJ)
* The opening session outlined a structured way for students to learn AWS using three core channels: **AWS Study Group** (step-by-step hands-on labs in Vietnamese), **AWS Skill Builder** (theory courses, practice exams, and guided labs), and **AWS Builder Center** (community articles and student events).
* He walked through **Student Verification** to unlock **AWS Skill Builder** benefits and certification voucher pathways, while emphasizing disciplined resource `clean up` after every lab to protect AWS credits.

#### 2. Building a Software Factory with `Agentic AI` (**Henry Duc Bui** – Head of Engineering at CloudThinker)
* Shared practical lessons from integrating AI Agents into a 5–6 engineer team's SDLC, automating and merging nearly 3,000 Pull/Merge Requests per month.
* Key practices included involving AI early in solution discussions using divergent prompts while humans retain final decision-making, coordinating multiple repositories from a shared control folder with clear agent guidelines, enforcing **End-to-End Testing** with visual before/after verification prior to auto-merge, and resolving CI/CD compute bottlenecks via test caching and dedicated runners (cutting CI/CD runtimes by 70–80%).

#### 3. Serverless in Practice, Modern Lambda & Asynchronous Decoupling
* **Serverless Pitfalls & Fixes (Phuc Khang – FCAJ Alumna):** Lessons from building a real-time Serverless web game (`AWS Lambda`, `Amazon DynamoDB`, `Amazon SQS`, `Amazon EventBridge`, `API Gateway`, and `Amazon Cognito`). Notable takeaways included replacing frequent `Amazon SQS` polling with `Amazon EventBridge` scheduled triggers to avoid Free Tier request spikes, assigning separate **Least Privilege** **IAM Roles** per function, storing secrets in **AWS Systems Manager Parameter Store** or **AWS Secrets Manager** instead of plain environment variables, and adopting Infrastructure as Code (IaC) over manual Console provisioning.
* **AWS Lambda Web Function / Adapter (Thinh Nguyen – Styl Solutions):** Explored running containerized web apps on `AWS Lambda` with **Multi-concurrency** (up to 128 concurrent requests per instance), **Amazon CloudFront** integration via **Origin Access Control (OAC)**, and **CPU processing time** billing (40–70% compute savings), balanced against container startup overhead for small single-purpose tasks.
* **Decoupling Workloads with `Amazon SQS` (Cam Dao – FCAJ):** Demonstrated using message queues to decouple long-running jobs (such as `Amazon Bedrock` invocations), contrasting **Standard Queues** and **FIFO Queues**, tuning **Visibility Timeout**, enabling **Long Polling** (up to 20 seconds) to reduce empty requests, and routing failed messages to a **Dead Letter Queue (DLQ)**.

#### 4. Starting & Sustaining Open-Source Contributions (**Hung Tran** – Cloud Native Engineer at NAB, Top 25 AWS CDK Contributor)
* Framed open-source contribution in three phases: going from zero to the first PR, experimenting across 1–20 PRs to find the right project fit, and building long-term consistency beyond 20 PRs.
* Practical tips included picking `good first issue` tickets or structured refactors, keeping PRs small and single-purpose for faster maintainer review, proactively monitoring **AWS "What's New"** to contribute new features or regions to SDK/IaC tools, and communicating patiently with maintainers.

### Event Photo

![First Cloud AI Journey: Community Day](/images/4-Event/event2-2026-10-31.jpg)

### Personal Reflection

* This event delivered the most directly applicable takeaways for building **Serverless Data Pipelines** on AWS: from decoupling with `Amazon SQS` (**Long Polling**, **DLQ**) and securing configuration via **Parameter Store** to enforcing **Least Privilege** **IAM Roles** and managing infrastructure cleanly through IaC.
* The open-source session also reinforced my habits around writing concise commits, keeping Pull Requests focused, and maintaining a clean repository structure during team collaboration.
