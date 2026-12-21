# 07 — Cloud & DevOps Patterns Cheatsheet, Failure Playbooks & Interview Q&A

> **Tracker ID:** `CL-01`–`CL-06` *(Closing Synthesis)*  
> **Prerequisites:** `01` through `06`  
> **Pinned Stack:** Java 21 · Spring Boot 3.4.x · AWS (ECS Fargate, EKS 1.31, RDS PostgreSQL 16, DynamoDB, SQS/SNS, S3, ALB, IAM/IRSA) · Cloud Foundry (Diego, Java Buildpack 4.x) · Docker 27 · OpenTelemetry 1.x · Micrometer 1.14 · Terraform 1.9

---

## 1. Concept / Mental Model

At a Senior / Staff / Principal backend interview (14 YoE), Cloud & DevOps questions test **end-to-end operational ownership**: can you take `order-service` and `payment-service` from a Spring Boot JAR to a multi-AZ, observable, zero-downtime production topology—and debug what breaks at 3 AM across JVM memory, Linux cgroups, VPC routing, probes, and IaC state?

```text
                    [ Terraform 1.9 (01-network / 02-data) ]
                                       │ provisions
                                       ▼
  Client ──(TLS 1.3)──► AWS ALB (Public Subnets, Multi-AZ)
                            │ (L7 Path/Canary Routing)
                            ▼
  ┌─────────────────────────────────────────────────────────────────────┐
  │  EKS 1.31 / ECS Fargate (Private App Subnets) ◄── ArgoCD (GitOps)   │
  │                                                                     │
  │  [ order-service ] (Java 21/Boot 3.4, IRSA, MaxRAMPercentage=75%)   │
  │     │  • Probes: startup / readiness (DB) / liveness (ping only!)   │
  │     │  • Graceful shutdown: preStop sleep 10s + server.shutdown     │
  │     │  • Telemetry: JSON STDOUT + Micrometer RED + OTel traceparent │
  │     ├──► RDS PG 16 Multi-AZ (Private Data Subnet, Flyway Job)       │
  │     ├──► ElastiCache Redis                                          │
  │     └──► SNS Topic ──► SQS Queue (+ DLQ) ──► [ payment-service ]    │
  │                                                 ├──► DynamoDB       │
  │                                                 ├──► S3 (VPC Endpoint)
  │                                                 └──► External PSP   │
  └─────────────────────────────────────────────────(via NAT Gateway)───┘
```

---

## 2. Master Cloud & DevOps Decision Cheatsheet

| Decision Area | Option A | Choose A When... | Option B | Choose B When... |
|---------------|----------|------------------|----------|------------------|
| **AWS Compute** (`CL-01`, `CL-03`) | **ECS Fargate** | Small/medium Spring teams, AWS-native simplicity, zero node patching | **EKS (Kubernetes)** | Multi-service platform teams, service mesh, custom scheduling, multi-cloud portability |
| **Serverless vs. Container** (`CL-01`) | **AWS Lambda** | Spiky async glue (S3 receipt triggers, cron), bursty/low baseline traffic | **ECS / EKS** | Steady 24/7 checkout traffic, low-latency warm JVM, long-lived DB pools |
| **AWS Load Balancer** (`CL-01`) | **ALB (Layer 7)** | HTTP/gRPC path/host routing, OIDC/TLS termination, canary weights | **NLB (Layer 4)** | Ultra-low latency, static IPs, non-HTTP TCP (Kafka/MQTT), millions RPS |
| **AWS Messaging** (`CL-01`) | **SQS Standard** | Highest throughput, at-least-once + app idempotency | **SQS FIFO / SNS+SQS** | Strict per-`orderId` ordering (FIFO, 300/3k TPS) or multi-consumer fan-out (SNS→SQS) |
| **Cloud Foundry vs. K8s** (`CL-02`) | **Cloud Foundry (TAS)** | Developer velocity ("here is my JAR, run it"), zero YAML/infra toil | **Kubernetes (EKS)** | Fine-grained network/pod/sidecar control, ecosystem tooling, avoiding PaaS license lock-in |
| **K8s Health Probes** (`CL-03`) | **`readinessProbe`** | Checks DB/critical dependencies to pull Pod from Service Endpoints | **`livenessProbe`** | Checks **process health only** (`/actuator/health/liveness`)—never downstream DB/Redis! |
| **Observability Signals** (`CL-04`) | **Micrometer RED Metrics** | Fast, cheap SLO alerting (Rate, Errors, Duration percentiles) | **OTel Traces + JSON Logs** | Per-request root-cause debugging across async boundaries (`traceId` correlation) |
| **Deployment Strategy** (`CL-05`) | **Rolling + Expand/Contract** | Routine stateless releases with backward-compatible Flyway schemas | **Canary / Blue-Green** | High-risk payment changes needing progressive SLO gates or instant fallback |
| **IaC Tooling** (`CL-06`) | **Terraform (Multi-Layer)** | Multi-cloud/SaaS (AWS + K8s + Datadog), explicit `plan` diff | **CloudFormation / CDK** | Pure AWS stacks wanting managed state and automatic failure rollback |

---

## 3. Production Incident Playbooks (War-Room Scenarios)

| Production Symptom | Root Cause (Internals) | Immediate Mitigation & Permanent Fix |
|--------------------|------------------------|--------------------------------------|
| **1. `order-service` Pods enter `CrashLoopBackOff` with `Exit Code 137 (OOMKilled)` despite `-Xmx1500m` inside a `2Gi` Pod** | **Non-Heap JVM Overhead Exceeded `cgroup v2` Limit:** `-Xmx` only caps Heap. Metaspace (~250 MB), Thread Stacks (200 threads × 1 MB = 200 MB), Code Cache (240 MB), and Direct/Netty Buffers pushed total RSS past `2Gi`, triggering Linux OOM Killer. | Raise `limits.memory` or lower `-XX:MaxRAMPercentage=70.0`–`75.0` (leaving ≥25–30% headroom for non-heap), bound `-XX:MaxDirectMemorySize`, and set `requests.memory == limits.memory` (`Guaranteed` QoS). |
| **2. Monthly AWS bill shows a \$15,000 **NAT Gateway** data-processing spike** | **S3 / DynamoDB / ECR Traffic Routing Over Public Internet:** `payment-service` in private subnets pulled multi-GB Docker images from ECR and streamed receipts to S3 through the NAT Gateway (\$0.045/GB + NAT hours). | Create **VPC Gateway Endpoints** (free!) for **S3 and DynamoDB**, and **Interface Endpoints (PrivateLink)** for ECR/Secrets Manager/SQS where volume justifies it. |
| **3. Every Rolling Deployment causes a 30-second wave of `502 Bad Gateway` errors at the ALB** | **`SIGTERM` vs. Endpoint Propagation Race:** K8s sent `SIGTERM` to Tomcat *concurrently* while asynchronously updating kube-proxy / ALB target groups; Tomcat stopped accepting requests while traffic was still in flight. | Add `lifecycle.preStop.exec.command: ["sh", "-c", "sleep 10"]`, set `server.shutdown=graceful`, `spring.lifecycle.timeout-per-shutdown-phase=25s`, and `terminationGracePeriodSeconds: 45`. |
| **4. Temporary 10-second ElastiCache Redis blip triggers a total outage across all 20 `order-service` Pods** | **`livenessProbe` Pointed at `/actuator/health` (All Components):** Redis failure turned `HEALTH=DOWN`, so kubelet **killed and restarted every Pod simultaneously**, turning a 10s cache hiccup into a 3-minute JVM cold-start storm. | Enable `management.endpoint.health.probes.enabled=true` and bind **`livenessProbe` strictly to `/actuator/health/liveness`** (no external dependencies!), reserving `/readiness` for hard DB checks. |
| **5. `order-service` p99 latency jumps from 40ms to 900ms at 30% node CPU utilization** | **CFS CPU Quota Throttling:** Pod had `requests.cpu: 500m` and `limits.cpu: 500m`. During GC pauses or Tomcat bursts, the JVM used its 50ms quota in 10ms and was frozen by the Linux kernel for the remaining 90ms of each 100ms CFS period. | Remove `limits.cpu` (or set it generously above burst needs) while sizing `requests.cpu` accurately for scheduling + HPA; enable **G1GC / ZGC** monitoring for CPU spikes. |
| **6. Prometheus OOMs / scrapes time out after deploying a new custom Micrometer metric** | **Unbounded High-Cardinality Tag:** Developer added `Tag.of("orderId", order.id())` or `userId` on `@Timed` / `Counter`, creating millions of unique time series in Prometheus TSDB. | Strip `orderId`/`userId`/`requestUri` with raw IDs from metric tags (use **bounded enums** like `region`, `paymentProvider`, `status`); keep high-cardinality IDs in **OTel Traces & Structured JSON Logs**. |
| **7. Terraform PR attempts to destroy and recreate production RDS PostgreSQL (`-/+`)** | **Immutable Attribute Modified or Refactored Without `moved`:** Someone renamed the HCL resource block or altered `availability_zone` / subnet group, planning a `-/+` replacement. | Never merge `-/+` on stateful resources; add `lifecycle { prevent_destroy = true }` on RDS/S3, use `moved {}` blocks for refactors, and isolate `02-data` state from `03-apps`. |

---

## 4. Senior / Staff Interview Q&A (`CL-01` – `CL-06`)

### Q1 (`CL-01`): "How should `order-service` in EKS/ECS authenticate to S3, SQS, and RDS without static AWS access keys?"
- **Strong Answer:** Never embed static `AWS_ACCESS_KEY_ID` / `SECRET` in `ConfigMap` or `application.yml`. On **ECS Fargate**, attach an **IAM Task Role** (separate from the Task Execution Role used to pull ECR images). On **EKS**, use **IRSA (IAM Roles for Service Accounts)** or **EKS Pod Identity**, binding a K8s `ServiceAccount` via OIDC to a least-privilege IAM Role scoped strictly to specific SQS queue ARNs and S3 prefixes. For **RDS PostgreSQL**, fetch rotating credentials from **AWS Secrets Manager** (or use IAM Database Auth for short-lived 15-minute tokens).

### Q2 (`CL-02`, `CL-03`): "We are migrating `order-service` from Cloud Foundry (TAS) to AWS EKS. What changes architecturally and operationally?"
- **Strong Answer:** Four major shifts happen simultaneously:
  1. **Build & Memory:** Cloud Foundry's Java Buildpack automatically runs the Memory Calculator against container RAM; on EKS we must own the multi-stage **Dockerfile** (`distroless`/non-root), set `-XX:MaxRAMPercentage=75.0`, and explicitly size K8s `requests`/`limits`.
  2. **Service Bindings:** Replace `VCAP_SERVICES` + `Spring Cloud Bindings` with K8s `ConfigMap` + External Secrets Operator (from AWS Secrets Manager) + `IRSA` for IAM.
  3. **Routing & Rollout:** Replace `GoRouter` + `cf map-route` blue-green with **AWS ALB Ingress / Gateway API** + `readinessProbe` + `preStop` graceful shutdown hooks.
  4. **Ops Ownership:** You trade Diego's zero-config opinionated PaaS for full responsibility over **node upgrades, HPA/PDB tuning, Ingress, and FluentBit/OTel DaemonSets**.

### Q3 (`CL-03`): "Explain the exact difference between Kubernetes `startupProbe`, `readinessProbe`, and `livenessProbe` for a Spring Boot JVM service."
- **Strong Answer:**
  - **`startupProbe`** protects slow-booting Spring Boot / Hibernate contexts: while it runs, `liveness` and `readiness` are paused so a 25-second cold start doesn't trigger a premature kill loop.
  - **`readinessProbe`** (`/actuator/health/readiness`) controls **Service Endpoint membership**: if the Pod can't reach RDS or hasn't warmed caches, K8s removes it from load balancing without restarting it.
  - **`livenessProbe`** (`/actuator/health/liveness`) controls **container restarts**: it must **only** check whether the JVM process is deadlocked or corrupted internally—*never* external DBs/Redis, otherwise an upstream outage triggers cascading Pod restarts across the cluster.

### Q4 (`CL-04`): "How do you correlate a failed checkout across ALB, `order-service`, SQS, and `payment-service`, and alert effectively without alert fatigue?"
- **Strong Answer:** Use **OpenTelemetry 1.x** with **W3C `traceparent`** propagation: `order-service` emits `traceId` in HTTP headers to downstream services and inside **SQS MessageAttributes** (`order-service` → `payment-service`), while Micrometer Tracing injects `traceId`/`spanId` into **SLF4J MDC** for structured JSON logs. For alerting, **page only on SLO Error Budget Burn Rate** (e.g., checkout 5xx > 1% or p99 > 500ms burning 2% of the monthly budget in 1 hour), never on noisy infrastructure metrics like "CPU > 70%".

### Q5 (`CL-05`): "Walk me through deploying a breaking schema change in `order-service` with zero downtime and a 30-second rollback guarantee."
- **Strong Answer:** Decouple schema migrations from Pod startup by running **Flyway as a pre-deploy Kubernetes `Job`** (12-Factor XII), and apply **Expand-and-Contract**:
  1. **Expand:** Add the new column as nullable (`v1` ignores it).
  2. **Dual-Write & Backfill:** Deploy `v1.1` writing both old and new columns, backfill historical rows in throttled batches, then deploy `v2` reading the new column.
  3. **Contract:** Only after the rollback window closes, drop the old column. Meanwhile, use **immutable SHA image tags** (never `:latest`) and **Canary traffic shifting** gated on Prometheus SLOs so code rolls back in seconds without touching the database.

### Q6 (`CL-06`): "How do you structure Terraform in a multi-team production environment so one mistake doesn't wipe out the database?"
- **Strong Answer:** Separate state by **environment and change cadence** (`01-network`, `02-data`, `03-apps`), backed by **encrypted S3 + locking** and separate AWS accounts/IAM roles per environment. Protect stateful resources (`RDS`, `S3`, `KMS`) with `lifecycle { prevent_destroy = true }`, require PR-reviewed `terraform plan` outputs (flagging any `-/+` replacement), run nightly read-only drift checks, and delegate day-to-day K8s workload rollouts to **ArgoCD (GitOps)** rather than running `kubectl` inside Terraform.

---

## 5. ⚠️ Cross-Cutting Anti-Patterns & Gotchas

1. **Using `:latest` Image Tags in Production:** Violates artifact immutability—a scale-out event days later can pull a newer image into an existing `ReplicaSet`, mixing code versions silently.
2. **Checking Downstream Dependencies in `livenessProbe`:** Turns transient DB/Redis blips into cluster-wide `CrashLoopBackOff` storms.
3. **Leaving Out VPC Endpoints for S3/ECR/DynamoDB:** Routes massive internal AWS traffic through paid NAT Gateways, inflating cloud bills unnecessarily.
4. **High-Cardinality Metric Labels (`orderId`, `userId`):** Crashes Prometheus TSDB; reserve unbounded IDs for structured logs and OpenTelemetry spans.
5. **Monolithic Terraform State + Missing `prevent_destroy`:** Turns routine app updates into high-blast-radius locks and accidental `-/+` RDS replacements.
6. **Running Flyway Inside Pod Startup + Destructive `ALTER`s:** Causes concurrent lock contention across replicas and breaks N-1 rollback compatibility.

---

## 6. 🎯 Closing Interview Framing Tips (14 YoE Senior / Staff Positioning)

- **Connect Code to Linux & Cloud Economics:** Don't stop at "put it in Kubernetes." Explain *how* the JVM respects `cgroup v2` (`MaxRAMPercentage`), *why* `limits.cpu` causes CFS throttling, *how* `preStop` prevents 502s during ALB deregistration, and *why* a VPC Gateway Endpoint saves thousands in NAT egress.
- **Lead with Blast-Radius & Reversibility:** Frame every CI/CD and IaC choice around **mean time to recovery (MTTR)** and **blast radius**—immutable SHA images, Canary SLO gates, Expand-and-Contract DB rollouts, layered Terraform state with `prevent_destroy`, and Error Budget alerting.
