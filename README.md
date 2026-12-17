# Nikita Ovechenko

**.NET Software Engineer | Backend & Full-Stack Development**

📍 Yerevan, Armenia · 🟢 Open to remote work & relocation

[LinkedIn](https://www.linkedin.com/in/nikita-ovechenko-dev/) · [Telegram](https://t.me/nikita_ovv)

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
- Designed and implemented reusable background mass-processing infrastructure using PostgreSQL and Quartz.NET, handling hundreds of thousands of records in production with concurrency control, progress tracking, recovery, and retries.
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

## Featured projects

### [YouMentor](https://github.com/Brewixel/YouMentor) — Reliable Distributed Backend

A distributed backend for mentorship booking, designed around concurrency, reliable asynchronous communication, and fault tolerance.

- Concurrency-safe session booking with EF Core optimistic concurrency and targeted retries.
- Transactional Outbox and Inbox patterns for reliable message delivery and idempotent processing.
- Concurrent outbox workers using PostgreSQL `FOR UPDATE SKIP LOCKED`, bounded parallelism, and Channel-based signaling.
- Resilience policies with Polly: retries, circuit breaker, and timeout.
- Keycloak authentication, Docker Compose deployment, and integration testing with real PostgreSQL instances via Testcontainers.

**Stack:** .NET 10, ASP.NET Core, EF Core, PostgreSQL, RabbitMQ, MassTransit, Polly, Keycloak, Docker Compose, xUnit, Testcontainers.

[Source code & documentation](https://github.com/Brewixel/YouMentor) · [Architecture](https://github.com/Brewixel/YouMentor/blob/main/docs/architecture.md)

### [ReArt](https://github.com/Brewixel/ReArt) — Full-Stack Application & Modernization

A web application for digital artists, developed independently from database design and REST API to client-side state management and user interfaces.

- React and Angular clients built on a shared ASP.NET Core backend.
- Authentication, image-based posts, profiles, likes, and real-time comments with SignalR.
- Modernization of an existing codebase, including EF Core query optimization, cursor-based pagination, and database-enforced idempotency.
- Automated tests covering pagination, data projections, concurrent operations, and migration of legacy data.

**Stack:** .NET 8, ASP.NET Core, EF Core, SQLite, React, Angular, TypeScript, MobX, RxJS, SignalR, xUnit.

[Source code & documentation](https://github.com/Brewixel/ReArt) · [Performance case study](https://github.com/Brewixel/ReArt/blob/main/docs/feed-performance.md)

## Selected engineering results

### ReArt — EF Core feed query optimization

Replaced eager loading of like collections with DTO projection and database-side aggregation, avoiding repeated transfer of large image payloads.

| Metric | Before | After |
| --- | ---: | ---: |
| Mean elapsed time | 11,776 ms | 772 ms |
| SQL result rows | 806 | 21 |
| SQL result exported as JSON | 499.2 MiB | 22.4 MiB |

**Result:** approximately 15× faster mean query execution in a local SQLite comparison using identical seed data and three runs per version.

[Benchmark methodology and individual results](https://github.com/Brewixel/ReArt/blob/main/docs/feed-performance.md)

### YouMentor — Reliable message processing

Separated business transactions from broker delivery using a custom Transactional Outbox with concurrent workers and resilience policies. Implemented consumer-side deduplication to handle at-least-once delivery without duplicating persisted notifications.

[Architecture and implementation details](https://github.com/Brewixel/YouMentor)

## Education

**B.Sc. in Software Engineering** · Southwest State University · 2019–2023

## Contact

Open to backend and full-stack opportunities, remote work, and relocation.

- **LinkedIn:** [nikita-ovechenko-dev](https://www.linkedin.com/in/nikita-ovechenko-dev/)
- **Telegram:** [@nikita_ovv](https://t.me/nikita_ovv)
- **Location:** Yerevan, Armenia
