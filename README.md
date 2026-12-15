<div align="center">

# Ricardo Porto

### Backend / Full-Stack Engineer · Python · Cloud · Applied AI

**Six years of commercial experience** building secure APIs, reliable business workflows and AI-powered applications with human review — from logistics systems handling over one million requests a month to RAG and agentic tools with measured evaluations.

**Based in Dublin, Ireland · Open to Backend, Full-Stack and AI Integration roles across Ireland, the United Kingdom and Europe**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ricardoportoie/)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Java](https://img.shields.io/badge/Java-21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)

</div>

## Experience at a glance

- **Software Engineer — Independent Consultant (Contract / Project-based) since 2020** — Built REST APIs with FastAPI and Django handling **over 1 million requests/month**. Cut p95 latency by ~55%. Cut duplicate updates by ~90% with AWS SQS and Lambda. Cut deployment time from 35 to 12 minutes with Docker, Terraform and GitHub Actions.
- **Software Developer, Internal Systems — Brigada Militar, Brazil (2023–2026)** — Developed features in PHP and React for internal systems used by a statewide workforce of ~20,000, with role-based access control and regression testing. Provided day-to-day support to junior colleagues.
- **Postgraduate specialisation in Artificial Intelligence for Developers**, completed in 2026 · Higher Education Technology Degree in Internet Systems, IFSUL · **SBC Outstanding Student Award 2025**.

## Portfolio at a glance

Seven projects demonstrating **backend systems, applied AI and cloud delivery**, with source code, tests and documented design decisions. The [live browser game](https://game.ricardoporto.dev/) adds a hands-on example of frontend engineering.

| Project | Business problem | Engineering evidence |
| --- | --- | --- |
| [**OpsPilot AI**](https://github.com/ricardoportoIE/opspilot-ai) | Decide hotel refunds and policy exceptions with cited evidence | Hybrid RAG search (PostgreSQL + pgvector), MCP tools, supervisor approval, 40/40 search and 15/15 abstention evaluations |
| [**Autonomous Applicator**](https://github.com/ricardoportoIE/autonomous-applicator) | Prepare tailored job applications without losing human control | FastAPI, Playwright and OpenAI Responses API agents, verified recovery, 100% frontend/backend runtime coverage |
| [**JobHunter AI**](https://github.com/ricardoportoIE/jobhunter-ai) | Turn career evidence and vacancies into reviewed application material | FastAPI, structured LLM outputs, semantic retrieval, durable workflows and AI cost controls |
| [**Job Application Tracker**](https://github.com/ricardoportoIE/job-application-tracker) | Organise applications, companies and hiring timelines | Python/FastAPI, user isolation, Terraform and a validated AWS deployment |
| [**Resource Lending API**](https://github.com/ricardoportoIE/resource-lending-api) | Manage shared assets, loans and reservation queues | Java/Spring, concurrency control, transactional workflows, Outbox and observability |
| [**GDA Environmental Reporting**](https://github.com/ricardoportoIE/gda-environmental-reporting-platform) | Submit, locate and review environmental reports | Django/React, PostGIS, access control, end-to-end and accessibility testing |
| [**Chronicles of Eldoria**](https://github.com/ricardoportoIE/chronicles-of-eldoria-game) · [Play online](https://game.ricardoporto.dev/) | Deliver responsive browser gameplay across desktop and mobile layouts | JavaScript, Canvas 2D, browser input, accessibility checks and automated performance budgets |

## Featured engineering work

### OpsPilot AI
**Python · FastAPI · React · TypeScript · PostgreSQL · pgvector · MCP**

[![CI](https://github.com/ricardoportoIE/opspilot-ai/actions/workflows/ci.yml/badge.svg)](https://github.com/ricardoportoIE/opspilot-ai/actions/workflows/ci.yml)

An operations copilot for a fictional UK hotel group that shows staff which booking facts and policy passages support a refund or exception decision — and routes uncertain cases to a supervisor instead of guessing.

- **Grounded RAG:** hybrid PostgreSQL full-text + pgvector search with cited policy passages; recorded evaluations of **40/40 on hybrid search** and **15/15 on correctly abstaining**.
- **Safe AI actions:** MCP tools separate reservation reads from approved ticket writes, with a supervisor-approval flow before anything is executed.
- **Enterprise controls:** OpenID Connect, property-level access enforcement, audit history and AI usage/cost oversight with daily limits.

[Explore the code](https://github.com/ricardoportoIE/opspilot-ai) · [Read the evaluation](https://github.com/ricardoportoIE/opspilot-ai/blob/main/docs/evaluation.md) · [Follow the walkthrough](https://github.com/ricardoportoIE/opspilot-ai/blob/main/docs/runbook.md)

### Autonomous Applicator
**Python · FastAPI · React · TypeScript · Playwright · OpenAI Responses API**

[![CI](https://github.com/ricardoportoIE/autonomous-applicator/actions/workflows/ci.yml/badge.svg)](https://github.com/ricardoportoIE/autonomous-applicator/actions/workflows/ci.yml)

A local, evidence-led job-application agent that prepares tailored applications under explicit human control — AI proposes, deterministic rules and human approval decide.

- **Bounded agents:** specialised Scout, Link and Bridge agents separate research/preparation from controlled browser execution under one FIFO owner.
- **Verified recovery:** recognised pre-send failures are diagnosed, retried within strict limits and retained locally once a recovery method is confirmed.
- **Verification:** **100% frontend and backend runtime coverage** gates, with a full record of every decision and what was actually sent.

[Explore the code](https://github.com/ricardoportoIE/autonomous-applicator)

### JobHunter AI
**Python · FastAPI · PostgreSQL · OpenAI API · React · TypeScript · Docker · AWS**

[![CI](https://github.com/ricardoportoIE/jobhunter-ai/actions/workflows/ci.yml/badge.svg)](https://github.com/ricardoportoIE/jobhunter-ai/actions/workflows/ci.yml)

An AI career assistant that matches vacancies to documented experience and generates application drafts for review.

- **Evidence-led AI:** structured LLM outputs, semantic retrieval and evidence validation, combined with deterministic scoring and human review.
- **Workflow reliability:** durable checkpoints, content-scoped approvals, idempotency and recovery from uncertain outcomes.
- **Cost and security controls:** atomic AI budget reservations, usage reconciliation, owner-scoped data access and optional read-only Gmail OAuth with PKCE.

**Deployment evidence:** a local Docker application, plus a completed temporary AWS EC2 deployment using Terraform, validated before resource teardown.

[Explore the code](https://github.com/ricardoportoIE/jobhunter-ai) · [AI evaluations](https://github.com/ricardoportoIE/jobhunter-ai/blob/main/docs/evals/luna-migration.md) · [AWS validation](https://github.com/ricardoportoIE/jobhunter-ai/blob/main/docs/phase-5/validation.md)

### Job Application Tracker
**Python · FastAPI · PostgreSQL · React · TypeScript · AWS · Terraform**

[![Backend CI](https://github.com/ricardoportoIE/job-application-tracker/actions/workflows/backend-ci.yml/badge.svg)](https://github.com/ricardoportoIE/job-application-tracker/actions/workflows/backend-ci.yml)
[![Terraform CI](https://github.com/ricardoportoIE/job-application-tracker/actions/workflows/terraform-ci.yml/badge.svg)](https://github.com/ricardoportoIE/job-application-tracker/actions/workflows/terraform-ci.yml)

A full-stack recruitment workflow application with an end-to-end cloud deployment case study.

- JWT authentication, user-scoped ownership, SQLAlchemy models and Alembic migrations.
- Terraform infrastructure with private ECS Fargate and PostgreSQL RDS, HTTPS ingress through ALB/ACM, ECR and Secrets Manager.
- Least-privilege runtime database access, hardened containers, structured logs and protected Prometheus metrics.

**Deployment evidence:** deployed and validated in AWS `eu-west-1`, including authentication and database persistence, then destroyed with Terraform to control cost.

[Explore the code](https://github.com/ricardoportoIE/job-application-tracker) · [AWS validation evidence](https://github.com/ricardoportoIE/job-application-tracker/tree/main/docs/evidence) · [Architecture decisions](https://github.com/ricardoportoIE/job-application-tracker/tree/main/docs/adr)

## Also in the portfolio

- **[Resource Lending API](https://github.com/ricardoportoIE/resource-lending-api)** — Java 21 / Spring Boot concurrency-safe lending with pessimistic locking, Testcontainers, transactional Outbox, JWT/RBAC and OpenTelemetry observability.
- **[GDA Environmental Reporting Platform](https://github.com/ricardoportoIE/gda-environmental-reporting-platform)** — Django/React/PostGIS final-year platform with auditable case workflows, object-level authorisation, Playwright journeys and accessibility checks.
- **[Chronicles of Eldoria](https://github.com/ricardoportoIE/chronicles-of-eldoria-game)** · [Play online](https://game.ricardoporto.dev/) — JavaScript/Canvas survival game with 100% coverage thresholds for core game logic, axe-core accessibility checks and performance budgets.

## Technical skills demonstrated

| Area | Technologies and practices |
| --- | --- |
| **Backend** | Python, FastAPI, Django, Django REST Framework, Java, Spring Boot, REST APIs, OpenAPI/Swagger, GraphQL, gRPC, SQLAlchemy, Alembic, Celery, Express, microservices, event-driven architecture, Pydantic, API design, JWT/RBAC |
| **Frontend** | React, Next.js, TypeScript, Redux, Tailwind CSS, JavaScript, Vite, Canvas 2D, Three.js, responsive interfaces, API integration, component testing, accessibility |
| **Data** | SQL, PostgreSQL, MySQL, PostGIS, pgvector, Redis, DynamoDB, Elasticsearch, dbt, Apache Spark, Flyway, transactions and locking |
| **Messaging and async** | Kafka, RabbitMQ, AWS SQS, Lambda, idempotency, bounded retries, dead-letter queues |
| **Cloud and delivery** | AWS ECS Fargate, EC2, RDS, SQS, Lambda, ECR, ALB, S3, CloudWatch, IAM, Secrets Manager, API Gateway, Step Functions, Terraform, AWS CDK, Docker, GitHub Actions, GitLab CI/CD, Netlify, Cloudflare DNS, Linux |
| **Applied AI** | LLMs, RAG, AI agents, LangChain, prompt engineering, Hugging Face, fine-tuning, Amazon Bedrock, Amazon SageMaker, OpenAI Responses API, hybrid search, pgvector, MCP tools, structured outputs, embeddings, evidence validation, human approval, AI evaluations and cost controls |
| **Security** | Spring Security, JWT, refresh-token rotation, OAuth/OIDC with PKCE, RBAC, ownership checks, CSRF, least privilege |
| **Testing** | Pytest, JUnit, MockMvc, Testcontainers, JaCoCo, Vitest, Jest, Testing Library, Playwright (testing and automation), TDD, unit and integration testing, load testing (JMeter), Postman, mypy, Ruff, axe-core, browser performance budgets |
| **Observability** | Structured logging, correlation IDs, health checks, Micrometer, OpenTelemetry, Prometheus, Grafana, CloudWatch, Jaeger |
| **Engineering practice** | Agile/Scrum, code review, monorepos, modular monoliths, state machines, durable workflows, Outbox, idempotency, ADRs, threat modelling and documented trade-offs |

## How I approach engineering

I make transaction boundaries and access rules explicit, test failure paths and document architectural trade-offs. For AI features, I validate model outputs, ground suggestions in approved evidence, measure when the system should abstain, and keep consequential actions behind human review.

My focus is **backend reliability, cloud delivery and practical AI integration**. Each repository documents what is implemented, how it is tested and where further work is needed.

## Let's connect

Interested in **Backend Engineer, Full-Stack Engineer, Software Engineer and Applied AI / AI Integration Engineer** roles across **Ireland, the United Kingdom and Europe**.

[Connect on LinkedIn](https://www.linkedin.com/in/ricardoportoie/) · [Browse my repositories](https://github.com/ricardoportoIE?tab=repositories)
