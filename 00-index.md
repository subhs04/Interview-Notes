# Interview Preparation Index & Revision Tracker

> **Profile:** Backend Engineer (14 YoE) | Java, Spring, ORM/DB, Messaging, Microservices, Cloud (AWS/CF), Architecture & Basic Angular  
> **Scope:** Technical & Architectural Concepts Only *(DSA / Problem Solving Excluded)*

---

## Repository Layout

```text
00-index.md                  # This file — master index & revision tracker
<Topic Name>/
├── roadmap.md               # Locked scope, pinned versions, shared domain model, planned note list
└── notes/
    ├── 01-<concept>.md      # Small, concept-focused files ordered by learning dependency
    ├── 02-<concept>.md
    └── ...
```

---

## Legend & How to Use This Tracker

- **Priority:**
  - 🔴 `Must-Know` — Core expectation for a 14 YoE backend interview. Cover these first.
  - 🟡 `Good-to-Have` — Strong differentiator or secondary depth. Cover after Must-Knows or as needed.
- **Note Status (Agent updates this):** `Not Started` | `Roadmap Ready` | `In Progress` | `Drafted` | `Needs Revision` | `Done`
- **Revised (You update this):** `☐` (Not revised) → `☑` (Revised)
- **Confidence (You update this):** `—` | `🔴 Low` | `🟡 Med` | `🟢 High`
- **My Comments (You update this):** Your personal notes, weak areas, follow-up questions, or real-project anecdotes to tie in.

---

## Suggested Study Order (High-Level Phases)

1. **Phase 1 — Architecture Diagrams & Core Concepts** *(Rebuilds technical architecture fluency & diagramming muscle)*
2. **Phase 2 — Core Java & Modern JVM** *(Shakes off 2-year coding rust; Concurrency already drafted)*
3. **Phase 3 — Spring Ecosystem** *(Core, Boot 3, JPA/Transactions, MVC, Security)*
4. **Phase 4 — ORM, Databases & Caching** *(SQL internals, indexing, isolation, Hibernate, Redis)*
5. **Phase 5 — Microservices, Messaging & Distributed Systems** *(Kafka, Saga, Outbox, Resilience, CAP)*
6. **Phase 6 — Cloud (AWS & Cloud Foundry), DevOps, Security & Testing** *(Deployment, Observability, OAuth2/JWT, Testing)*
7. **Phase 7 — Angular Basics & Senior Experience Positioning** *(Bug-fixing refresher + 2-year EA gap framing + System Design walkthroughs)*

*(We can reorder these phases based on your target roles and timeline.)*

---

## 1. Core Java & JVM Internals

| ID | Topic | Priority | Note Status | Folder / Roadmap | Revised | Confidence | My Comments |
|----|-------|----------|-------------|------------------|---------|------------|-------------|
| J-01 | Concurrency & Multithreading (10-part series) | 🔴 Must-Know | Needs Revision | [Core Java/Concurrency/README.md](Core%20Java/Concurrency/README.md) | ☐ | — | Existing draft (10 files) — align to new structure & revise |
| J-02 | JVM Architecture, Memory Areas & Garbage Collection (G1, ZGC, OOM, Dumps) | 🔴 Must-Know | Drafted | [Core Java/roadmap.md](Core%20Java/roadmap.md) | ☐ | — | |
| J-03 | Modern Java (Java 8 → 17 → 21: Streams, Records, Sealed, Pattern Matching) | 🔴 Must-Know | Drafted | [Core Java/roadmap.md](Core%20Java/roadmap.md) | ☐ | — | |
| J-04 | Collections Internals (HashMap, TreeMap, equals/hashCode, Fail-Fast/Safe) | 🔴 Must-Know | Drafted | [Core Java/roadmap.md](Core%20Java/roadmap.md) | ☐ | — | |
| J-05 | Exceptions, Immutability, Generics, String Pool & Serialization Gotchas | 🔴 Must-Know | Drafted | [Core Java/roadmap.md](Core%20Java/roadmap.md) | ☐ | — | |
| J-06 | Reflection, Annotations & Dynamic Proxies (JDK vs CGLIB — how Spring works) | 🟡 Good-to-Have | Drafted | [Core Java/roadmap.md](Core%20Java/roadmap.md) | ☐ | — | |
| J-07 | Profiling & JVM Diagnostics (JFR, JMC, Thread/Heap Dump Analysis) | 🟡 Good-to-Have | Drafted | [Core Java/roadmap.md](Core%20Java/roadmap.md) | ☐ | — | |

---

## 2. Spring Ecosystem

| ID | Topic | Priority | Note Status | Folder / Roadmap | Revised | Confidence | My Comments |
|----|-------|----------|-------------|------------------|---------|------------|-------------|
| S-01 | Spring Core & IoC (DI, Bean Lifecycle, Scopes, Circular Deps, AOP/Proxy Traps) | 🔴 Must-Know | Drafted | [Spring/Spring Core/roadmap.md](Spring/Spring%20Core/roadmap.md) | ☐ | — | |
| S-02 | Spring Boot 3.x Internals (Auto-Config, Starters, Profiles, Actuator, Config) | 🔴 Must-Know | Drafted | [Spring/Spring Boot/roadmap.md](Spring/Spring%20Boot/roadmap.md) | ☐ | — | |
| S-03 | Spring MVC & Web (DispatcherServlet, Filters vs Interceptors, `@ControllerAdvice`, RestClient) | 🔴 Must-Know | Drafted | [Spring/Spring MVC/roadmap.md](Spring/Spring%20MVC/roadmap.md) | ☐ | — | |
| S-04 | Spring Data JPA & `@Transactional` (Propagation, Isolation, Rollback, Proxy Pitfalls) | 🔴 Must-Know | Drafted | [Spring/Spring JPA/roadmap.md](Spring/Spring%20JPA/roadmap.md) | ☐ | — | |
| S-05 | Spring Security 6 (Filter Chain, AuthN/AuthZ, JWT, OAuth2/OIDC, CORS/CSRF) | 🔴 Must-Know | Drafted | [Spring/Spring Security/roadmap.md](Spring/Spring%20Security/roadmap.md) | ☐ | — | |
| S-06 | Spring Cloud (Config, Discovery, Gateway, Resilience4j) | 🟡 Good-to-Have | Drafted | [Spring/Spring Advanced/roadmap.md](Spring/Spring%20Advanced/roadmap.md) | ☐ | — | |
| S-07 | Spring Batch (Chunk vs Tasklet, Restartability, Partitioning) | 🟡 Good-to-Have | Drafted | [Spring/Spring Advanced/roadmap.md](Spring/Spring%20Advanced/roadmap.md) | ☐ | — | |
| S-08 | Spring WebFlux & Reactive (Conceptual: WebFlux vs Java 21 Virtual Threads) | 🟡 Good-to-Have | Roadmap Ready | [Spring/Spring Advanced/roadmap.md](Spring/Spring%20Advanced/roadmap.md) | ☐ | — | |

---

## 3. ORM & Databases (SQL & NoSQL)

| ID | Topic | Priority | Note Status | Folder / Roadmap | Revised | Confidence | My Comments |
|----|-------|----------|-------------|------------------|---------|------------|-------------|
| D-01 | Relational DB Fundamentals (ACID, Normalization vs Denormalization, Keys/Joins) | 🔴 Must-Know | Drafted | [Databases/roadmap.md](Databases/roadmap.md) | ☐ | — | |
| D-02 | Transactions, Isolation Levels, MVCC & Locking (Optimistic vs Pessimistic, Deadlocks) | 🔴 Must-Know | Drafted | [Databases/roadmap.md](Databases/roadmap.md) | ☐ | — | |
| D-03 | Indexing & Query Optimization (B-Tree, Composite/Covering Indexes, `EXPLAIN`, Pagination) | 🔴 Must-Know | Drafted | [Databases/roadmap.md](Databases/roadmap.md) | ☐ | — | |
| D-04 | Hibernate / JPA Internals (Persistence Context, N+1, Caching, Lazy/Eager, HikariCP) | 🔴 Must-Know | Drafted | [Spring/Spring JPA/roadmap.md](Spring/Spring%20JPA/roadmap.md) | ☐ | — | |
| D-05 | DB Scaling & Migrations (Read Replicas, Partitioning, Sharding, Flyway/Liquibase, Zero-Downtime) | 🔴 Must-Know | Drafted | [Databases/roadmap.md](Databases/roadmap.md) | ☐ | — | |
| D-06 | NoSQL Fundamentals (Document, Key-Value, Wide-Column — SQL vs NoSQL Trade-offs) | 🔴 Must-Know | Drafted | [Databases/roadmap.md](Databases/roadmap.md) | ☐ | — | |
| D-07 | Search Engines (Elasticsearch / OpenSearch Conceptual Basics) | 🟡 Good-to-Have | Drafted | [Databases/roadmap.md](Databases/roadmap.md) | ☐ | — | |

---

## 4. Messaging & Event-Driven Systems

| ID | Topic | Priority | Note Status | Folder / Roadmap | Revised | Confidence | My Comments |
|----|-------|----------|-------------|------------------|---------|------------|-------------|
| M-01 | Messaging Fundamentals (Queue vs Pub/Sub, Delivery Guarantees, Idempotency, DLQ) | 🔴 Must-Know | Drafted | [Messaging/notes/01-messaging-fundamentals.md](Messaging/notes/01-messaging-fundamentals.md) | ☐ | — | |
| M-02 | Apache Kafka (Partitions, Consumer Groups, Offsets, ISR, Ordering, Spring Kafka) | 🔴 Must-Know | Drafted | [Messaging/notes/02-apache-kafka-internals-and-spring-kafka.md](Messaging/notes/02-apache-kafka-internals-and-spring-kafka.md) | ☐ | — | |
| M-03 | RabbitMQ & Broker Comparison (Exchanges/Bindings; Kafka vs RabbitMQ vs SQS/SNS) | 🔴 Must-Know | Drafted | [Messaging/notes/03-rabbitmq-and-broker-comparison.md](Messaging/notes/03-rabbitmq-and-broker-comparison.md) | ☐ | — | |
| M-04 | Event-Driven Patterns (Transactional Outbox, CDC/Debezium, Schema Registry, Event Sourcing) | 🔴 Must-Know | Drafted | [Messaging/notes/04-event-driven-patterns-outbox-cdc-and-schemas.md](Messaging/notes/04-event-driven-patterns-outbox-cdc-and-schemas.md) | ☐ | — | |
| M-05 | Stream Processing Concepts (Kafka Streams / Windowing Overview) | 🟡 Good-to-Have | Drafted | [Messaging/notes/05-stream-processing-kafka-streams.md](Messaging/notes/05-stream-processing-kafka-streams.md) | ☐ | — | |

---

## 5. Microservices & Distributed Systems

| ID | Topic | Priority | Note Status | Folder / Roadmap | Revised | Confidence | My Comments |
|----|-------|----------|-------------|------------------|---------|------------|-------------|
| MS-01 | Monolith vs Modular Monolith vs Microservices (Decomposition, Bounded Contexts, Strangler Fig) | 🔴 Must-Know | Drafted | [Microservices/roadmap.md](Microservices/roadmap.md) | ☐ | — | |
| MS-02 | Inter-Service Communication (REST Best Practices, Idempotency, Versioning, gRPC vs REST vs GraphQL) | 🔴 Must-Know | Drafted | [Microservices/roadmap.md](Microservices/roadmap.md) | ☐ | — | |
| MS-03 | Distributed Data & Transactions (DB-per-Service, Saga Choreography vs Orchestration, CQRS, 2PC) | 🔴 Must-Know | Drafted | [Microservices/roadmap.md](Microservices/roadmap.md) | ☐ | — | |
| MS-04 | Resilience Patterns (Circuit Breaker, Retry + Jitter, Bulkhead, Timeout, Rate Limiting) | 🔴 Must-Know | Drafted | [Microservices/roadmap.md](Microservices/roadmap.md) | ☐ | — | |
| MS-05 | Distributed Systems Theory (CAP, PACELC, Eventual Consistency, Consistent Hashing, Dist. Locks) | 🔴 Must-Know | Drafted | [Microservices/roadmap.md](Microservices/roadmap.md) | ☐ | — | |
| MS-06 | API Gateway, Service Discovery, Load Balancing (L4/L7) & BFF Pattern | 🔴 Must-Know | Drafted | [Microservices/roadmap.md](Microservices/roadmap.md) | ☐ | — | |
| MS-07 | Service Mesh (Istio/Envoy Sidecar) & Multi-Tenancy Concepts | 🟡 Good-to-Have | Drafted | [Microservices/roadmap.md](Microservices/roadmap.md) | ☐ | — | |

---

## 6. Caching & Performance

| ID | Topic | Priority | Note Status | Folder / Roadmap | Revised | Confidence | My Comments |
|----|-------|----------|-------------|------------------|---------|------------|-------------|
| C-01 | Caching Strategies (Cache-Aside, Read/Write-Through, Write-Behind, Refresh-Ahead) | 🔴 Must-Know | Drafted | [Caching/roadmap.md](Caching/roadmap.md) | ☐ | — | |
| C-02 | Cache Invalidation & Pitfalls (TTL, LRU/LFU, Stampede, Penetration, Avalanche, Hot Keys) | 🔴 Must-Know | Drafted | [Caching/roadmap.md](Caching/roadmap.md) | ☐ | — | |
| C-03 | Caching Tiers & Tools (Caffeine Local vs Redis Distributed, HTTP Caching/ETags, CDN) | 🔴 Must-Know | Drafted | [Caching/roadmap.md](Caching/roadmap.md) | ☐ | — | |
| C-04 | Redis Internals & Data Structures (Sorted Sets, Streams, RDB/AOF, Cluster/Sentinel) | 🟡 Good-to-Have | Drafted | [Caching/roadmap.md](Caching/roadmap.md) | ☐ | — | |

---

## 7. Architecture Diagrams & Core Architectural Concepts

### 7A. Architecture Diagrams *(Ordered by Interview Priority)*

| ID | Topic | Priority | Note Status | Folder / Roadmap | Revised | Confidence | My Comments |
|----|-------|----------|-------------|------------------|---------|------------|-------------|
| AD-01 | **Priority 1:** C4 Model (C0 Landscape, C1 Context, C2 Container, C3 Component, C4 Code) | 🔴 Must-Know | Drafted | [Architecture/roadmap.md](Architecture/roadmap.md) | ☐ | — | |
| AD-02 | **Priority 2:** Sequence Diagrams (Sync/Async API flows, Auth flows, Saga orchestration) | 🔴 Must-Know | Drafted | [Architecture/roadmap.md](Architecture/roadmap.md) | ☐ | — | |
| AD-03 | **Priority 3:** High-Level Architecture & Flow/Activity Diagrams (System topology & business flows) | 🔴 Must-Know | Drafted | [Architecture/roadmap.md](Architecture/roadmap.md) | ☐ | — | |
| AD-04 | **Priority 4:** ER Diagrams (Logical vs Physical Data Modeling for System Design) | 🔴 Must-Know | Drafted | [Architecture/roadmap.md](Architecture/roadmap.md) | ☐ | — | |
| AD-05 | **Priority 5:** UML Class, Component & Deployment Diagrams (OOP & Infra views) | 🔴 Must-Know | Drafted | [Architecture/roadmap.md](Architecture/roadmap.md) | ☐ | — | |
| AD-06 | **Priority 6:** State Machine Diagrams (Order, Payment, Workflow Lifecycles) | 🟡 Good-to-Have | Drafted | [Architecture/roadmap.md](Architecture/roadmap.md) | ☐ | — | |

### 7B. Core Architectural Concepts

| ID | Topic | Priority | Note Status | Folder / Roadmap | Revised | Confidence | My Comments |
|----|-------|----------|-------------|------------------|---------|------------|-------------|
| AC-01 | SOLID Principles & Real-World Backend Design Patterns (Strategy, Factory, Proxy, Builder, etc.) | 🔴 Must-Know | Drafted | [Architecture/roadmap.md](Architecture/roadmap.md) | ☐ | — | |
| AC-02 | Architectural Styles (Layered, Hexagonal/Ports & Adapters, Clean, Event-Driven) | 🔴 Must-Know | Drafted | [Architecture/roadmap.md](Architecture/roadmap.md) | ☐ | — | |
| AC-03 | Domain-Driven Design (DDD) Essentials (Bounded Context, Aggregates, Entities vs VOs, Events) | 🔴 Must-Know | Drafted | [Architecture/roadmap.md](Architecture/roadmap.md) | ☐ | — | |
| AC-04 | NFRs, Quality Attributes & Trade-off Analysis (Scalability, Availability, Latency, Cost, ADRs) | 🔴 Must-Know | Drafted | [Architecture/roadmap.md](Architecture/roadmap.md) | ☐ | — | |
| AC-05 | Enterprise Architecture Reference: ERP Systems | 🟡 Good-to-Have | Drafted | [Architecture/ERP/01_ERP_Systems_Overview.md](Architecture/ERP/01_ERP_Systems_Overview.md) | ☐ | — | Existing domain note |
| AC-06 | Enterprise Architecture Reference: Telecom BSS / Billing | 🟡 Good-to-Have | Drafted | [Architecture/Telecom/BSS/01_Billing_Systems.md](Architecture/Telecom/BSS/01_Billing_Systems.md) | ☐ | — | Existing domain note |

---

## 8. Cloud Services (AWS & Cloud Foundry) & DevOps / Observability

| ID | Topic | Priority | Note Status | Folder / Roadmap | Revised | Confidence | My Comments |
|----|-------|----------|-------------|------------------|---------|------------|-------------|
| CL-01 | AWS Core Backend Services (EC2, ECS/EKS, Lambda, S3, RDS, DynamoDB, SQS/SNS, IAM, VPC/ALB) | 🔴 Must-Know | Drafted | [Cloud and DevOps/roadmap.md](Cloud%20and%20DevOps/roadmap.md) | ☐ | — | |
| CL-02 | Cloud Foundry Essentials (Buildpacks, `manifest.yml`, Diego, VCAP_SERVICES, Blue/Green) | 🔴 Must-Know | Drafted | [Cloud and DevOps/roadmap.md](Cloud%20and%20DevOps/roadmap.md) | ☐ | — | |
| CL-03 | Docker & Kubernetes Essentials (Multi-stage builds, Pods, Deployments, Services, Probes, HPA) | 🔴 Must-Know | Drafted | [Cloud and DevOps/roadmap.md](Cloud%20and%20DevOps/roadmap.md) | ☐ | — | |
| CL-04 | Observability (Structured Logging, Metrics/Micrometer, Distributed Tracing/OTel, SLIs/SLOs) | 🔴 Must-Know | Drafted | [Cloud and DevOps/roadmap.md](Cloud%20and%20DevOps/roadmap.md) | ☐ | — | |
| CL-05 | CI/CD, Deployment Strategies & 12-Factor App (Blue-Green, Canary, Rolling, Feature Flags) | 🔴 Must-Know | Drafted | [Cloud and DevOps/roadmap.md](Cloud%20and%20DevOps/roadmap.md) | ☐ | — | |
| CL-06 | Infrastructure as Code (Terraform / CloudFormation Conceptual Basics) | 🟡 Good-to-Have | Drafted | [Cloud and DevOps/roadmap.md](Cloud%20and%20DevOps/roadmap.md) | ☐ | — | |

---

## 9. Security & Testing (Cross-Cutting Essentials)

| ID | Topic | Priority | Note Status | Folder / Roadmap | Revised | Confidence | My Comments |
|----|-------|----------|-------------|------------------|---------|------------|-------------|
| ST-01 | API & App Security (OAuth2 Flows, OIDC, JWT Internals, TLS/mTLS, OWASP API Top 10, Secrets) | 🔴 Must-Know | Drafted | [Security and Testing/roadmap.md](Security%20and%20Testing/roadmap.md) | ☐ | — | |
| ST-02 | Backend Testing Strategy (Test Pyramid, JUnit 5, Mockito, Spring Test Slices, Testcontainers) | 🔴 Must-Know | Drafted | [Security and Testing/roadmap.md](Security%20and%20Testing/roadmap.md) | ☐ | — | |
| ST-03 | Contract Testing & Performance/Load Testing Concepts (Pact, k6/JMeter) | 🟡 Good-to-Have | Drafted | [Security and Testing/roadmap.md](Security%20and%20Testing/roadmap.md) | ☐ | — | |

---

## 10. Angular Basics (Bug-Fixing Level)

| ID | Topic | Priority | Note Status | Folder / Roadmap | Revised | Confidence | My Comments |
|----|-------|----------|-------------|------------------|---------|------------|-------------|
| NG-01 | Angular Core Mental Model (Components, Templates, Binding, Lifecycle Hooks, Standalone vs Modules) | 🔴 Must-Know | Drafted | [Angular/roadmap.md](Angular/roadmap.md) | ☐ | — | Bug-fixing depth only |
| NG-02 | Services, DI, `HttpClient`, Interceptors & RxJS Basics (`Observable`, `pipe`, `switchMap`, leaks) | 🔴 Must-Know | Drafted | [Angular/roadmap.md](Angular/roadmap.md) | ☐ | — | Bug-fixing depth only |
| NG-03 | Routing, Forms, Change Detection & Debugging Angular Bugs (DevTools) | 🔴 Must-Know | Drafted | [Angular/roadmap.md](Angular/roadmap.md) | ☐ | — | Bug-fixing depth only |
| NG-04 | Modern Angular State Concepts (Signals / NgRx High-Level Overview) | 🟡 Good-to-Have | Drafted | [Angular/roadmap.md](Angular/roadmap.md) | ☐ | — | |

---

## 11. System Design Walkthroughs & Senior Positioning

| ID | Topic | Priority | Note Status | Folder / Roadmap | Revised | Confidence | My Comments |
|----|-------|----------|-------------|------------------|---------|------------|-------------|
| SD-01 | Bridging the 2-Year EA Gap & 14 YoE Behavioral / Leadership Framing (STAR, Trade-offs) | 🔴 Must-Know | Drafted | [System Design/roadmap.md](System%20Design/roadmap.md) | ☐ | — | |
| SD-02 | System Design Framework (Requirements → Capacity → API → Data Model → Diagrams → Deep Dive) | 🔴 Must-Know | Drafted | [System Design/roadmap.md](System%20Design/roadmap.md) | ☐ | — | |
| SD-03 | Walkthrough Case Studies (e.g., Order/Payment System, Notification Service, Rate Limiter) | 🔴 Must-Know | Drafted | [System Design/roadmap.md](System%20Design/roadmap.md) | ☐ | — | Pick 3–4 relevant ones |
