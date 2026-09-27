<div align="center">

# Ricardo Porto

### Backend Engineer · Python · Cloud · Applied AI

I build **secure APIs, reliable business workflows and AI-powered applications** with Python and PostgreSQL. My projects combine backend engineering, automated testing and reproducible cloud delivery. I also develop Java/Spring Boot services and React interfaces.

**Based in Dublin, Ireland · Open to backend, cloud and applied AI opportunities in Ireland and the UK**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ricardoportoie/)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Java](https://img.shields.io/badge/Java-21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)

</div>

## Portfolio at a glance

Five projects demonstrating **backend systems, applied AI and cloud delivery**, with source code, tests and documented design decisions. The [live browser game](https://game.ricardoporto.dev/) adds a hands-on example of frontend engineering.

| Project | Business problem | Engineering evidence |
| --- | --- | --- |
| [**JobHunter AI**](https://github.com/ricardoportoIE/jobhunter-ai) | Turn career evidence and vacancies into reviewed application material | FastAPI, structured LLM outputs, semantic retrieval, durable workflows and AI cost controls |
| [**Job Application Tracker**](https://github.com/ricardoportoIE/job-application-tracker) | Organise applications, companies and hiring timelines | Python/FastAPI, user isolation, Terraform and a validated AWS deployment |
| [**Resource Lending API**](https://github.com/ricardoportoIE/resource-lending-api) | Manage shared assets, loans and reservation queues | Java/Spring, concurrency control, transactional workflows, Outbox and observability |
| [**GDA Environmental Reporting**](https://github.com/ricardoportoIE/gda-environmental-reporting-platform) | Submit, locate and review environmental reports | Django/React, PostGIS, access control, end-to-end and accessibility testing |
| [**Chronicles of Eldoria**](https://github.com/ricardoportoIE/chronicles-of-eldoria-game) · [Play online](https://game.ricardoporto.dev/) | Deliver responsive browser gameplay across desktop and mobile layouts | JavaScript, Canvas 2D, browser input, accessibility checks and automated performance budgets |

## Featured engineering work

### JobHunter AI
**Python · FastAPI · PostgreSQL · OpenAI API · React · TypeScript · Docker · AWS**

[![CI](https://github.com/ricardoportoIE/jobhunter-ai/actions/workflows/ci.yml/badge.svg)](https://github.com/ricardoportoIE/jobhunter-ai/actions/workflows/ci.yml)

An AI career assistant that matches vacancies to documented experience and generates application drafts for review.

- **Evidence-led AI:** structured LLM outputs, semantic retrieval and evidence validation, combined with deterministic scoring and human review.
- **Workflow reliability:** durable checkpoints, content-scoped approvals, idempotency and recovery from uncertain outcomes, validated through local application rehearsals.
- **Cost controls:** atomic AI budget reservations, configuration-aware caching and usage reconciliation.
- **Secure integrations:** owner-scoped data access and optional read-only Gmail OAuth with PKCE and encrypted credentials.
- **Verification:** API, frontend and browser tests, database recovery checks and GitHub Actions quality gates.

**Deployment evidence:** a local Docker application, plus a completed temporary AWS EC2 deployment using Terraform. Backup recovery and scheduled termination were validated before resource teardown.

[Explore the code](https://github.com/ricardoportoIE/jobhunter-ai) · [AI evaluations](https://github.com/ricardoportoIE/jobhunter-ai/blob/main/docs/evals/luna-migration.md) · [Workflow and recovery](https://github.com/ricardoportoIE/jobhunter-ai/blob/main/docs/phase-6/operations.md) · [AWS validation](https://github.com/ricardoportoIE/jobhunter-ai/blob/main/docs/phase-5/validation.md)

### Job Application Tracker
**Python · FastAPI · PostgreSQL · React · TypeScript · AWS · Terraform**

[![Backend CI](https://github.com/ricardoportoIE/job-application-tracker/actions/workflows/backend-ci.yml/badge.svg)](https://github.com/ricardoportoIE/job-application-tracker/actions/workflows/backend-ci.yml)
[![Terraform CI](https://github.com/ricardoportoIE/job-application-tracker/actions/workflows/terraform-ci.yml/badge.svg)](https://github.com/ricardoportoIE/job-application-tracker/actions/workflows/terraform-ci.yml)

A full-stack recruitment workflow application with an end-to-end cloud deployment case study.

- JWT authentication, user-scoped ownership, SQLAlchemy models and Alembic migrations.
- Terraform infrastructure with private ECS Fargate and PostgreSQL RDS, HTTPS ingress through ALB/ACM, ECR and Secrets Manager.
- Least-privilege runtime database access, hardened containers, structured logs and protected Prometheus metrics.
- Independent backend, frontend, Terraform and Docker quality gates.

**Deployment evidence:** deployed and validated in AWS `eu-west-1`, including authentication and database persistence. The temporary environment was then destroyed with Terraform to control cost.

[Explore the code](https://github.com/ricardoportoIE/job-application-tracker) · [AWS validation evidence](https://github.com/ricardoportoIE/job-application-tracker/tree/main/docs/evidence) · [Architecture decisions](https://github.com/ricardoportoIE/job-application-tracker/tree/main/docs/adr)

### Resource Lending API
**Java 21 · Spring Boot · Spring Security · PostgreSQL · React · TypeScript**

[![CI](https://github.com/ricardoportoIE/resource-lending-api/actions/workflows/ci.yml/badge.svg)](https://github.com/ricardoportoIE/resource-lending-api/actions/workflows/ci.yml)

A modernised academic application for lending individually tracked assets, with a borrower console and staff operations dashboard.

- **Domain correctness:** explicit loan state transitions, role-based policies, FIFO reservations and audit events.
- **Concurrency:** pessimistic locking and database constraints, backed by PostgreSQL Testcontainers tests for simultaneous claims.
- **Reliable commands and integration:** persistent idempotency keys, response replay and transactional Outbox notifications with retries.
- **Security and visibility:** access-token revocation, rotating refresh tokens, recovery flows, OpenTelemetry, Prometheus, Grafana and Jaeger.
- **Verification:** JUnit, MockMvc, JaCoCo, Vitest, Testing Library and accessibility checks, with container builds and security workflows.

**Scope:** a containerised modular monolith. Cloud hosting, shared rate limiting and a production email provider remain extension points.

[Explore the code](https://github.com/ricardoportoIE/resource-lending-api) · [Architecture](https://github.com/ricardoportoIE/resource-lending-api/blob/main/docs/architecture.md) · [Testing strategy](https://github.com/ricardoportoIE/resource-lending-api/blob/main/docs/testing.md) · [Threat model](https://github.com/ricardoportoIE/resource-lending-api/blob/main/docs/threat-model.md)

### GDA Environmental Reporting Platform
**Python · Django REST Framework · React · TypeScript · PostGIS · Redis**

[![CI](https://github.com/ricardoportoIE/gda-environmental-reporting-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/ricardoportoIE/gda-environmental-reporting-platform/actions/workflows/ci.yml)

A rebuilt final-year project connecting public reporting with secure staff case management.

- PostGIS-backed locations, interactive maps and nearby-report queries.
- Session authentication, CSRF protection, object-level authorisation and validated evidence uploads.
- Controlled case transitions with auditable history.
- Backend and frontend coverage gates, Playwright journeys, accessibility checks and containerised delivery.

[Explore the code](https://github.com/ricardoportoIE/gda-environmental-reporting-platform) · [Validation record](https://github.com/ricardoportoIE/gda-environmental-reporting-platform/blob/main/docs/VALIDATION.md) · [Deployment guide](https://github.com/ricardoportoIE/gda-environmental-reporting-platform/blob/main/docs/DEPLOYMENT.md)

### Chronicles of Eldoria
**JavaScript · Canvas 2D · Three.js · Vite · Vitest · Playwright Core**

[![Quality gate](https://github.com/ricardoportoIE/chronicles-of-eldoria-game/actions/workflows/quality.yml/badge.svg)](https://github.com/ricardoportoIE/chronicles-of-eldoria-game/actions/workflows/quality.yml)

A modernised academic survival game with a playable browser demo, demonstrating modular frontend engineering and measurable quality gates.

- **Architecture and rendering:** ES Modules, independently testable gameplay rules, a frame-rate-independent Canvas loop, collision geometry and vector-based movement.
- **Interaction and accessibility:** responsive desktop and portrait layouts, keyboard/pointer/touch controls, focus management and automated axe-core checks.
- **Verification:** Vitest with 100% coverage thresholds for `src/game`, Chromium desktop/mobile viewport journeys, production performance budgets and security checks.
- **Delivery:** a Vite build hosted on Netlify at a custom domain configured through Cloudflare DNS; a lazily loaded Three.js visual enhancement.

[Play online](https://game.ricardoporto.dev/) · [Explore the code](https://github.com/ricardoportoIE/chronicles-of-eldoria-game) · [Testing strategy](https://github.com/ricardoportoIE/chronicles-of-eldoria-game/blob/main/QUALITY.md) · [CI results](https://github.com/ricardoportoIE/chronicles-of-eldoria-game/actions/workflows/quality.yml)

## Technical skills demonstrated

| Area | Technologies and practices |
| --- | --- |
| **Backend** | Python, FastAPI, Django REST Framework, Java, Spring Boot, Spring Data JPA, Hibernate, REST APIs, OpenAPI, Pydantic |
| **Applied AI** | OpenAI Responses API, structured outputs, embeddings, semantic retrieval, evidence validation, human approval, AI cost controls |
| **Data** | SQL, PostgreSQL, PostGIS, Redis, SQLAlchemy, Alembic, Flyway, transactions and locking |
| **Cloud and delivery** | AWS ECS Fargate, EC2, RDS, ECR, ALB, S3, CloudWatch, IAM, Secrets Manager, Terraform, Docker, GitHub Actions, Netlify, Cloudflare DNS |
| **Security** | Spring Security, JWT, refresh-token rotation, OAuth with PKCE, RBAC, ownership checks, CSRF, least privilege |
| **Testing** | Pytest, JUnit, MockMvc, Testcontainers, JaCoCo, Vitest, Testing Library, Playwright, axe-core, browser performance budgets |
| **Observability** | Structured logging, correlation IDs, health checks, Micrometer, OpenTelemetry, Prometheus, Grafana, Jaeger |
| **Frontend** | React, TypeScript, JavaScript, Vite, ES Modules, Canvas 2D, Three.js enhancements, responsive interfaces, API integration |
| **Engineering practice** | Modular monoliths, state machines, durable workflows, Outbox, idempotency, ADRs, threat modelling and documented trade-offs |

## How I approach engineering

I make transaction boundaries and access rules explicit, test failure paths and document architectural trade-offs. For AI features, I validate model outputs, ground suggestions in approved evidence and keep consequential actions behind human review.

My focus is **backend reliability, cloud delivery and practical AI integration**. Each repository documents what is implemented, how it is tested and where further work is needed.

## Let's connect

Interested in **Backend Engineer, Software Engineer and Applied AI Engineer** roles. I also bring full-stack experience with React and TypeScript.

[Connect on LinkedIn](https://www.linkedin.com/in/ricardoportoie/) · [Browse my repositories](https://github.com/ricardoportoIE?tab=repositories)
