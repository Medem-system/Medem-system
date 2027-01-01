# MEDEM · Engineering Competency Map

**Intelligent Automation & Workflow Architect**

Product Architecture · AI Engineering Orchestration · Financial Systems · Quality Engineering

| Competency | Decision, result and evidence |
| --- | --- |
| Product & Solution Architecture | I specified which values an account handover obtains automatically, which obligations survive and which actions the incoming operator must approve. Operator and participant views were exercised in isolation. [Account handover](https://github.com/Medem-system/Medem-system/blob/main/projects/platform.md) |
| Intelligent Automation & Workflow Architecture | I assigned responsibility for a shared event and for each account’s response. An isolated simulation exercised 11 accounts. A separate two-account demonstration traced one action to a distinct receipt for each account. [Workflow evidence](https://github.com/Medem-system/Medem-system/blob/main/projects/platform.md) |
| SaaS Product Architecture, Monetization & Licensing | I defined the price and term a customer accepts, the proration rule for an upgrade and when paid capacity becomes available. Starter, Professional and Enterprise grant 3, 10 and 50 seats respectively. [Offer and entitlement lifecycle](https://github.com/Medem-system/subscription-licensing-engine/blob/main/design/architecture.md) |
| Financial Systems & Transaction Integrity | I required one ledger effect per payment movement, even when confirmation arrives twice. The synthetic provider can capture a payment before the application records it. Recovery reconciled the €28.06 adjustment once. [Payment and recovery evidence](https://github.com/Medem-system/subscription-licensing-engine/blob/main/evidence/README.md) |
| AI Engineering Orchestration | I set commercial policy, divided implementation into purchase and upgrade work, and reviewed financial records before accepting each slice. Codex implemented scoped changes and exercised failure paths. [Product and implementation responsibilities](https://github.com/Medem-system/subscription-licensing-engine) |
| Quality Engineering & System Reliability | I required evidence for concurrent operations, process loss and migration of a populated database. The billing preview passed 15 distinct automated tests in each of two recorded runs on one machine. [Recorded test scope](https://github.com/Medem-system/subscription-licensing-engine/blob/main/evidence/README.md) |
| Knowledge Architecture & LLM Evaluation | I specified when a handbook answer needs a citation, when conflicting passages require human review and when the system should abstain. A genuine loan citation in a repair answer exposed the need to check semantic relevance. [Development evaluation](https://github.com/Medem-system/rag-knowledge-systems/blob/main/docs/evaluation.md) |
| Research, Data Analysis & Decision Support | I defined the comparison baseline and counted distinct historical cases. A study covered 637 cases. A separate replay matched 318/318 archived decisions and 316/318 earlier research references. [Historical comparison](https://github.com/Medem-system/Medem-system/blob/main/projects/platform-brief.pdf). In Case 06, two of 272 closed demo trades had unknown marker status. The remaining 270 showed no evidence of an improvement, so the marker stayed under observation. [Case 06: Quantitative Research & Evidence-Based Validation](https://github.com/Medem-system/financial-literature-validation) |
| Business Operations & Leadership | I organised work and quality control in a 50-person production department and reconciled orders, payments and refunds as a Shopify operator. That experience informed my requirement to trace accepted terms through to a ledger entry and a change in access. [Public work sample applying this experience](https://github.com/Medem-system/subscription-licensing-engine/blob/main/design/architecture.md) |
| Interactive Automation & Conversational Interfaces | I design command and menu flows that give operators access to backend services within their account permissions. An operator chooses an account and reporting period in Telegram. I specified when the bot must check access, which events should trigger a message and how to suppress a repeat notification. [Telegram workflows and access checks](https://github.com/Medem-system/Medem-system/blob/main/articles/interactive-automation-telegram.md) |
| Intelligent Operations & Knowledge Governance | I define which facts a workflow can reuse, what evidence it needs and when the owner must decide. In Project 04 I kept submitted answers, reviewer suggestions and owner approvals distinct. Four fictional forms demonstrate how a change in the question can require fresh evidence. [Project 04 validation record](https://github.com/Medem-system/intelligent-recruitment-operations/blob/main/evidence/validation-results.md) |

Explore these capabilities by business problem and industry in [Professional Capabilities & Business Applications](articles/professional-capabilities/article-en.md) · [Русская версия](articles/professional-capabilities/article-ru.md) · [Capability index](articles/professional-capabilities/capability-index.md).

## Professional Background & Business Leadership

I bring over a decade of project management and business operations experience. I led a 50-person production department, allocated work, documented procedures and checked output quality. Across about ten years of client website and interface work, I translated business needs into user journeys. From 2018 to 2020 I built and operated Shopify stores, handling orders, payments, refunds and reconciliation. The billing preview uses synthetic payments.

## Professional focus

My core expertise lies in product architecture, intelligent automation, technical business analysis and systems quality assurance.

I design financial and business-critical systems with a focus on commercial logic, operational reliability, transaction integrity, access controls and reconciliation.

My approach combines human-led product ownership and architectural decision-making with AI-assisted engineering, rigorous acceptance criteria and evidence-based release validation.

I turn complex business requirements into structured, testable, auditable and recoverable software solutions.
