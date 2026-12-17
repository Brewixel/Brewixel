# Nikita Ovechenko | .NET Software Engineer

**Focus:** Backend & Full-Stack Development, distributed systems, database performance, reliable background processing

**Experience:** 7+ years in software development · 5+ years of commercial experience

**Impact:** Enterprise systems serving thousands of users · 100K+ records processed using custom background processing infrastructure in production

🌍 **Location:** Yerevan, Armenia (UTC+4) · Remote worldwide · Open to relocation

📄 [Download CV (PDF)](https://github.com/Brewixel/Brewixel/releases/latest/download/Nikita_Ovechenko_CV.pdf)

## About me

I'm a .NET Software Engineer with over **7 years in software development**, including **5+ years of commercial experience** building enterprise applications and backend services.

I'm backend-focused, with full-stack development expertise. I work with complex business logic, data processing, database performance, asynchronous messaging, and service integrations. I design solutions with concurrency, data consistency, reliability, and maintainability in mind.

I also build full-stack applications with React, Angular, and TypeScript, delivering features end to end — from requirements and data modeling to backend implementation, user interfaces, testing, and production support.

## Engineering expertise

| Area | Expertise |
| --- | --- |
| **Backend engineering** | Complex business logic, REST APIs, gRPC, authorization, background jobs |
| **Data & performance** | SQL optimization, indexing, transactions, concurrency, distributed caching |
| **Distributed systems** | Asynchronous messaging, reliable delivery, idempotency, fault tolerance |
| **Architecture & quality** | Clean Architecture, CQRS, domain modeling, automated testing, legacy modernization |
| **Full-stack development** | React, Angular, TypeScript, client-side state management, real-time communication |
| **Infrastructure & delivery** | Containerization, Docker Compose, CI/CD, Linux |

## Professional experience

### GBC Team — .NET Backend Developer

**Apr 2024 – Present**

- Develop enterprise and service-oriented .NET systems, including an internal B2B CRM for a major technology company.
- Act as the primary developer of a product subsystem with complex business rules, relationships, object-level access control, and automated workflows.
- Designed and implemented reusable background mass-processing infrastructure using PostgreSQL and Quartz.NET, handling 100K+ records in production with concurrency control, progress tracking, recovery, and retries.
- Develop service integrations with REST APIs, gRPC, and RabbitMQ; work with distributed caching and Redis cache invalidation.
- Developed and optimized business reporting, eliminating N+1 queries and applying PostgreSQL partial indexes.

### NORBIT — .NET Developer

**Dec 2021 – Apr 2024**

- Developed enterprise applications, server-side business logic, integrations, and automated tests.
- Took on technical lead responsibilities, including code reviews and CI/CD configuration in Azure DevOps (TFS).
- Integrated external systems via REST APIs, SOAP, and WCF; designed and optimized queries for PostgreSQL and SQL Server.
- Built C# automation tools that reduced the time required for individual operations by approximately 50%.

## Technology stack

| Area | Technologies |
| --- | --- |
| **Backend** | C#, .NET, ASP.NET Core, Entity Framework Core, LINQ, MediatR, FluentValidation, Polly, Quartz.NET |
| **Data & messaging** | PostgreSQL, SQL Server, SQLite, Redis, RabbitMQ, MassTransit |
| **Frontend** | TypeScript, JavaScript, React, Angular, MobX, RxJS, Vite, SignalR, HTML, CSS |
| **Infrastructure** | Docker, Docker Compose, Linux, Git, GitHub Actions, Azure DevOps, Keycloak |
| **Testing** | xUnit, Moq, FluentAssertions, Testcontainers, Postman |

## Selected engineering case studies

### MassUpdating — Reliable Background Processing Infrastructure

**GBC Team · Commercial project · NDA**

**Challenge:** Large-scale business operations required reliable background execution, protection against conflicting concurrent requests, progress tracking, and recovery from partial failures.

**Solution:** I designed and implemented a reusable background processing framework, separating business-specific handlers from execution infrastructure.

- Transactional job registration and conflict prevention using PostgreSQL partial unique indexes.
- Persistent Quartz.NET jobs and recovery of unscheduled operations.
- Atomic item claiming, heartbeat-based execution monitoring, and execution tokens.
- Per-record state management, batch inserts, error isolation, and progress tracking.
- Asynchronous business result handling through events and periodic reconciliation.
- Controlled cancellation, interruption, and retry of failed items.

**Impact:** Deployed in production and used to process **100K+ records**, with reusable infrastructure, transparent execution status, and recovery capabilities.

**Tech:** C#, .NET, PostgreSQL, Quartz.NET, asynchronous processing, concurrency control.

### YouMentor — Distributed Systems & Reliable Messaging

**Independent engineering project**

**Challenge:** Ensure consistent session booking under concurrent requests and reliable notification processing across independent services, even when the message broker is temporarily unavailable.

**Solution:** I designed a distributed backend with explicit service boundaries and independent PostgreSQL databases, communicating through RabbitMQ message contracts.

- Concurrency-safe booking and cancellation with EF Core optimistic concurrency and targeted retries that re-evaluate domain rules.
- Custom Transactional Outbox that persists business changes and notification commands atomically.
- Concurrent outbox workers with bounded parallelism, `FOR UPDATE SKIP LOCKED`, Channel-based signaling, and fallback polling.
- Publisher confirmations, mandatory message routing, and Polly resilience policies (Retry, Circuit Breaker, and Timeout) with automatic delivery recovery after broker outages.
- Transactional Inbox with database-enforced deduplication to make at-least-once notification delivery safe for persisted notification history.
- Integration tests with real PostgreSQL instances covering concurrency, transactional consistency, sender failure recovery, and duplicate notification processing.

**Tech:** .NET 10, ASP.NET Core, EF Core, PostgreSQL, RabbitMQ, MassTransit, Polly, Keycloak, Testcontainers, Docker Compose.

[Architecture and implementation details](https://github.com/Brewixel/YouMentor)

### ReArt — Performance Optimization & Modernization

**Independent full-stack project**

Replaced eager loading of like collections with DTO projection and database-side aggregation, avoiding repeated transfer of large image payloads. Introduced keyset pagination and database-enforced idempotency for like operations.

**Result:** approximately **15× faster** mean elapsed time (11,776 ms → 772 ms), SQL result rows reduced from 806 to 21, and SQL results exported as JSON reduced from 499.2 MiB to 22.4 MiB.

The benchmark used local SQLite with identical seed data and three runs per version.

[Benchmark methodology and individual results](https://github.com/Brewixel/ReArt/blob/dev/docs/feed-performance.md)

## Featured projects

### [YouMentor](https://github.com/Brewixel/YouMentor) — Reliable Distributed Backend

A distributed backend for mentorship booking, designed around concurrency, reliable asynchronous communication, and fault tolerance.

- Concurrency-safe session booking with EF Core optimistic concurrency and targeted retries.
- Transactional Outbox and Inbox patterns for reliable message delivery and idempotent processing.
- Concurrent outbox workers using PostgreSQL `FOR UPDATE SKIP LOCKED`, bounded parallelism, and Channel-based signaling.
- Resilience policies with Polly: retries, circuit breaker, and timeout.
- Keycloak authentication, Docker Compose deployment, and integration testing with real PostgreSQL instances via Testcontainers.

**Stack:** .NET 10, ASP.NET Core, EF Core, PostgreSQL, RabbitMQ, MassTransit, Polly, Keycloak, Docker Compose, xUnit, Testcontainers.

[Source code & documentation](https://github.com/Brewixel/YouMentor) · [Architecture](https://github.com/Brewixel/YouMentor/blob/dev/docs/architecture.md)

### [ReArt](https://github.com/Brewixel/ReArt) — Full-Stack Application & Modernization

A web application for digital artists, developed independently from database design and REST API to client-side state management and user interfaces.

- React and Angular clients built on a shared ASP.NET Core backend.
- Authentication, image-based posts, profiles, likes, and real-time comments with SignalR.
- Modernization of an existing codebase, including EF Core query optimization, cursor-based pagination, and database-enforced idempotency.
- Automated tests covering pagination, data projections, concurrent operations, and migration of legacy data.

**Stack:** .NET 8, ASP.NET Core, EF Core, SQLite, React, Angular, TypeScript, MobX, RxJS, SignalR, xUnit.

[Source code & documentation](https://github.com/Brewixel/ReArt) · [Performance case study](https://github.com/Brewixel/ReArt/blob/dev/docs/feed-performance.md)

## Education

**B.Sc. in Software Engineering** · Southwest State University · 2019–2023

## Let's Connect

💼 **LinkedIn:** [https://www.linkedin.com/in/nikita-ovechenko-dev](https://www.linkedin.com/in/nikita-ovechenko-dev)

💬 **Telegram:** [https://t.me/nikita_ovv](https://t.me/nikita_ovv)

📱 **WhatsApp:** [@nikita_ovechenko](https://wa.me/37455135761)

📧 **Email:** [nikita.dev.job@gmail.com](mailto:nikita.dev.job@gmail.com)

📄 **Resume:** [Download CV (PDF)](https://github.com/Brewixel/Brewixel/releases/latest/download/Nikita_Ovechenko_CV.pdf)

🌍 **Location:** Yerevan, Armenia (UTC+4) · Remote worldwide · Open to relocation
