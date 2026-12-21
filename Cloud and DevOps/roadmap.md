# Cloud & DevOps — Topic Roadmap

> **Folder:** `Cloud and DevOps/`  
> **Tracker IDs:** `CL-01` through `CL-06`  
> **Target Depth:** Senior / Staff / Principal Backend Engineer (14 YoE) — designing, deploying, observing, and operating resilient Java/Spring microservices across AWS, Cloud Foundry PaaS, and Kubernetes with production-grade networking, IAM, CI/CD, and IaC discipline.

---

## 1. Pinned Versions & Reference Stack

All YAML manifests, Terraform snippets, Java/Spring configurations, and container/cloud mechanics in this topic target:

| Component | Pinned Version | Notes |
|-----------|---------------|-------|
| **Java / Spring Boot** | Java 21 (LTS) · Spring Boot 3.4.x | Virtual threads, Graceful shutdown, Actuator `/actuator/health/{liveness,readiness}`, `spring-cloud-bindings` |
| **AWS Core Services** | ECS Fargate · EKS 1.31 · RDS PostgreSQL 16 · DynamoDB · SQS/SNS · S3 · ALB · IAM (IRSA / Pod Identity) | Multi-AZ VPC architecture, private subnets, least-privilege IAM roles |
| **Cloud Foundry** | CF / TAS (Diego) · Java Buildpack 4.x · Paketo Buildpacks | `cf` CLI v8, `manifest.yml`, `VCAP_SERVICES`, Java Buildpack Memory Calculator, rolling & blue-green route switching |
| **Containers & Orchestration** | Docker 27 · Kubernetes 1.31 | Multi-stage OCI builds, `cgroup v2`, Deployments, Services, Ingress, Probes, HPA, PDB |
| **Observability** | OpenTelemetry 1.x · Micrometer 1.14 · Prometheus / Grafana | Structured JSON logging, RED/USE metrics, W3C Trace Context (`traceparent`), SLIs/SLOs/Error Budgets |
| **Infrastructure as Code** | Terraform 1.9 | Remote state + locking, modules, `plan`/`apply`, drift detection, AWS CloudFormation conceptual comparison |

---

## 2. Locked Scope

### 🔴 Must-Know (In Scope — Core)
- **CL-01 — AWS Core Backend Services:** Compute (`EC2` vs `ECS Fargate` vs `EKS` vs `Lambda`), Storage & Databases (`S3` consistency/lifecycle/presigned URLs, `RDS PostgreSQL 16` Multi-AZ vs `Aurora` vs `DynamoDB` single-table/partition keys), Messaging (`SQS Standard` vs `FIFO` visibility timeout/DLQ, `SNS` fan-out), Networking (`VPC` public/private subnets, `NAT Gateway` cost/egress, `Security Groups` vs `NACLs`, `ALB` L7 vs `NLB` L4), and `IAM` (Instance Profiles, ECS Task Roles, EKS `IRSA` / Pod Identity, least privilege).
- **CL-02 — Cloud Foundry Essentials:** PaaS control/data plane (`GoRouter`, `Cloud Controller`, `Diego` Cell/Auctioneer/Rep, `Loggregator`), `Java Buildpack 4.x` / `Paketo` memory calculator (`-Xmx`, Metaspace, Thread Stacks, Direct Memory inside container limits), `manifest.yml`, `VCAP_SERVICES` + `Spring Cloud Bindings`, zero-downtime `cf push --strategy rolling` & blue-green route switching (`cf map-route`/`cf unmap-route`), and Cloud Foundry vs Kubernetes architectural & migration trade-offs.
- **CL-03 — Docker & Kubernetes Essentials:** Docker layer caching, multi-stage builds, `distroless`/non-root security, `cgroup v2` JVM ergonomics (`MaxRAMPercentage`); Kubernetes architecture (Control Plane vs Worker Node, `kubelet`, `kube-proxy`, `etcd`), `Pod`, `Deployment`, `ReplicaSet`, `Service` (`ClusterIP`, `NodePort`, `LoadBalancer`), `Ingress` / Gateway API, `ConfigMap`/`Secret`, `startup`/`readiness`/`liveness` probes, `requests` vs `limits` (CPU throttling & `OOMKilled`), `HPA`, `PDB`, and graceful shutdown (`SIGTERM` + `preStop`).
- **CL-04 — Observability:** Three pillars — Structured JSON logging (MDC `traceId`/`orderId`, avoiding PII leaks & sync I/O bottlenecks), Metrics with `Micrometer 1.14` + `Prometheus` (Counter, Gauge, Timer/Histogram percentiles, cardinality traps, RED vs USE), Distributed Tracing with `OpenTelemetry 1.x` (W3C `traceparent`, tail vs head sampling), and `SLIs`/`SLOs`/`SLAs` + error budget burn-rate alerting.
- **CL-05 — CI/CD, Deployment Strategies & 12-Factor App:** Build-once-deploy-many pipeline stages, Rolling vs Blue-Green vs Canary (progressive traffic shifting + automated rollback), Feature Flags (decoupling deploy from release), backward-compatible DB migrations (`expand-and-contract`), and the 12-Factor App methodology mapped to Spring Boot 3.4.

### 🟡 Good-to-Have (Focused, High-Signal Coverage)
- **CL-06 — Infrastructure as Code (Terraform & CloudFormation):** Declarative vs imperative IaC, Terraform 1.9 state management (S3 + locking, state blast radius, workspace/directory isolation), `plan` vs `apply`, module design, drift detection & import, Terraform vs AWS CloudFormation/CDK trade-offs, and GitOps basics.

### ⛔ Explicitly Out of Scope
- Deep AWS certifications trivia (exact IAM JSON policy action spellings for 50 services, Route 53 DNS record TTL minutiae, VPC peering vs Transit Gateway BGP ASN setup)
- Kubernetes CNI plugin packet-level internals, custom CRD/Operator Go controller coding, or Helm template syntax deep dives
- Vendor-specific CI YAML syntax memorization (Jenkins Groovy DSL, GitHub Actions runner internals) — focus on pipeline architecture, gates, and deployment mechanics
- Application-level Resilience4j / Saga / Outbox code *(covered in `Microservices/` — `MS-03`, `MS-04`)* and OAuth2/JWT internals *(covered in `Security & Testing/` — `ST-01`)*

---

## 3. Shared Domain Model

Every architecture diagram, AWS/CF manifest, Kubernetes spec, Micrometer/OTel configuration, and Terraform snippet in `Cloud and DevOps/notes/` uses the **E-Commerce Order & Payment Platform** (`order-service` and `payment-service`) operating across a **Multi-AZ AWS production architecture** and undergoing a **legacy-to-cloud Cloud Foundry PaaS migration**:

```text
                       Internet / Edge (TLS 1.3)
                                  │
                                  ▼
               ┌──────────────────────────────────────┐
               │   AWS ALB (Public Subnets, Multi-AZ) │
               └──────────┬───────────────┬───────────┘
                          │               │
       ┌──────────────────▼───┐       ┌───▼──────────────────┐
       │  order-service       │       │  payment-service     │
       │  (Java 21/Boot 3.4)  │       │  (Java 21/Boot 3.4)  │
       │  ECS Fargate / EKS   │       │  ECS Fargate / EKS   │
       │  Private App Subnets │       │  Private App Subnets │
       └──┬─────────┬───────┬─┘       └─▲────────┬─────────┬─┘
          │         │       │           │        │         │
    ┌─────▼───┐ ┌───▼─────┐ └────► SNS ─┴► SQS ◄─┘   ┌─────▼──────┐
    │RDS PG 16│ │Elasti-  │     (OrderEvents /       │ DynamoDB / │
    │Multi-AZ │ │Cache    │      PaymentEvents)      │ S3 Receipts│
    └─────────┘ └─────────┘                          └────────────┘
     (Private Data Subnets)
```

**Core Workloads & Migration Context:**
1. `order-service` (Spring Boot 3.4 / Java 21): Receives synchronous checkout REST traffic via ALB (`POST /api/v1/orders`), persists orders in **RDS PostgreSQL 16 (Multi-AZ)**, caches read-heavy order summaries in **ElastiCache Redis**, and publishes `OrderCreated` events to **SNS → SQS** (or Kafka). Being migrated from **Cloud Foundry (`cf push`)** to **AWS ECS Fargate / EKS**.
2. `payment-service` (Spring Boot 3.4 / Java 21): Consumes `OrderCreated` from **SQS**, executes idempotent payment authorization with an external PSP (egress via **NAT Gateway**), stores payment audit logs in **DynamoDB** and PDF/JSON receipts in **S3**, and exposes health/metrics endpoints (`/actuator/health`, `/actuator/prometheus`).
3. **Cloud Foundry Legacy Footprint:** Both services originally ran on Cloud Foundry (TAS/Diego) bound to managed PostgreSQL & RabbitMQ via `VCAP_SERVICES` and Java Buildpack 4.x, using `manifest.yml` and GoRouter blue-green route switching before the AWS containerization journey.

---

## 4. Planned Note List (Ordered by Learning Dependency)

| # | Tracker ID | File | Concept Cluster | Prerequisites | Priority | Status |
|---|------------|------|----------------|---------------|----------|--------|
| 01 | `CL-01` | `notes/01-aws-core-backend-services.md` | AWS Compute (EC2/ECS Fargate/EKS/Lambda), Storage & DB (S3/RDS Multi-AZ/Aurora/DynamoDB), Messaging (SQS/SNS), VPC Networking (Subnets/NAT/SG/NACL/ALB vs NLB) & IAM/IRSA | None | 🔴 Must-Know | Drafted |
| 02 | `CL-02` | `notes/02-cloud-foundry-essentials.md` | CF PaaS Architecture (GoRouter, Cloud Controller, Diego, Loggregator), Java Buildpacks & Memory Calculator, `manifest.yml`, `VCAP_SERVICES`, Rolling/Blue-Green & CF vs K8s | None | 🔴 Must-Know | Drafted |
| 03 | `CL-03` | `notes/03-docker-and-kubernetes-essentials.md` | Docker 27 Multi-stage & JVM `cgroup v2`, Kubernetes 1.31 Control/Data Plane, Pods/Deployments/Services/Ingress, Probes, Limits/Throttling, HPA, PDB & Graceful Shutdown | `01`, `02` | 🔴 Must-Know | Not Started |
| 04 | `CL-04` | `notes/04-observability-logging-metrics-tracing.md` | Structured JSON Logging & MDC, Micrometer 1.14 + Prometheus (RED/USE, Histograms, Cardinality), OpenTelemetry 1.x Distributed Tracing & SLIs/SLOs/Error Budgets | `01`, `03` | 🔴 Must-Know | Not Started |
| 05 | `CL-05` | `notes/05-cicd-deployment-strategies-and-12-factor.md` | CI/CD Pipeline Architecture, Rolling vs Blue-Green vs Canary, Feature Flags, Expand-and-Contract DB Rollouts & 12-Factor App in Spring Boot 3.4 | `01`, `02`, `03` | 🔴 Must-Know | Not Started |
| 06 | `CL-06` | `notes/06-infrastructure-as-code-terraform-cloudformation.md` | Terraform 1.9 State, Locking, Modules, Drift & Blast Radius; CloudFormation/CDK Comparison & GitOps Conceptual Workflow | `01`, `03`, `05` | 🟡 Good-to-Have | Not Started |
| 07 | `CL-01`–`CL-06` | `notes/07-patterns-and-interview-qa.md` | End-to-End Multi-AZ AWS & CF-to-K8s Migration Architecture, Production Failure Playbooks & 14 YoE Interview Q&A | `01`–`06` | 🔴 Must-Know | Not Started |
