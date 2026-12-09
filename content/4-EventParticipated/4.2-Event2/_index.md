---
title: "Event 2"
date: 2026-10-02
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Fireside Chat with Dr. Werner Vogels: Navigating the Future of Cloud & AI in Vietnam

### Event Details

* **Date:** Friday, October 2, 2026
* **Location:** 26th Floor, Bitexco Financial Tower, 02 Hai Trieu Street, Saigon Ward, Ho Chi Minh City
* **Role:** Attendee
* **Speaker & Hosts:**
  * **Dr. Werner Vogels** – Vice President & Chief Technology Officer (CTO), Amazon
  * **Nguyen Gia Hung** – Solutions Architect Manager, AWS Vietnam
  * **My Nguyen** – Sr. Prototyping Architect, AWS Vietnam

### Key Takeaways

#### 1. Designing for Extreme Scale & The Origin of **Dynamo**
* **Dr. Werner Vogels** reflected on a major database outage Amazon experienced during a peak holiday shopping season over two decades ago. Analyzing actual workload access patterns revealed that roughly 70% of requests were simple key-value lookups, 20% targeted single tables, and only about 10% truly required relational joins.
* Those findings catalyzed **Dynamo** and laid the conceptual foundation for **Amazon DynamoDB**, a lasting reminder that storage architecture should fit real access patterns rather than forcing every workload into a single database model.

#### 2. Systems Thinking & Communication Skills
* Challenging the stereotype of the isolated developer, **Dr. Werner Vogels** emphasized that systems thinking and communication are essential engineering skills.
* Stakeholders often arrive with a pre-packaged solution (such as *"we need to use AI for this"*). A strong engineer's real responsibility is to ask probing questions and uncover the underlying business problem before selecting a technology stack.

#### 3. AI Code Generation & Engineering Accountability
* Addressing generative and `Agentic AI`, he compared AI code generators to an imprecise natural-language compiler: they dramatically accelerate prototyping, yet engineers remain fully accountable for edge-case testing, security verification, and production reliability.

#### 4. Vietnam's Cloud & AI Momentum
* He highlighted Vietnam's rapid digital adoption and young engineering talent pool, encouraging students to invest deeply in distributed systems and cloud fundamentals.

### Event Photo

![Fireside Chat with Dr. Werner Vogels](/images/4-Event/event1-2026-10-02.jpg)

### Personal Reflection

* From a **Data Engineering** standpoint, the **Dynamo** story reinforced a practical habit for me: always examine data volume, read/write frequency, and query patterns before choosing AWS storage or compute services.
* Early in my FCAJ internship, building a solid grasp of core primitives (`IAM`, `VPC`, `Compute`, `Storage`) and reading official AWS documentation matter far more than chasing complex services prematurely.
* I treat AI-generated code or infrastructure snippets as drafts to accelerate exploration, always reviewing, testing, and understanding every detail before deployment.
