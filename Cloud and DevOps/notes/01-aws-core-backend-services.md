# 01 — AWS Core Backend Services (Compute, Storage, Messaging, VPC & IAM)

> **Tracker ID:** `CL-01`  
> **Prerequisites:** None *(Foundation for `CL-03`–`CL-06`)*  
> **Pinned Stack:** AWS (ECS Fargate · EKS 1.31 · Lambda · RDS PostgreSQL 16 · Aurora · DynamoDB · S3 · SQS/SNS · ALB/NLB · VPC · IAM/IRSA) · Java 21 · Spring Boot 3.4.x

---

## 1. Concept / Mental Model

As a Senior/Staff backend engineer, AWS is not a checklist of 200 services—it is **five architectural primitives** that determine **blast radius, tail latency, operational toil, and cloud bill**:

1. **Compute (`EC2` / `ECS Fargate` / `EKS` / `Lambda`):** Who patches the OS, schedules containers, and absorbs cold-start or idle-capacity cost?
2. **Storage & Databases (`S3` / `RDS Multi-AZ` / `Aurora` / `DynamoDB`):** Is your bottleneck ACID transactions, connection fan-out, petabyte blob durability, or single-digit millisecond key-value scale?
3. **Messaging (`SQS` / `SNS`):** How do you decouple `order-service` from `payment-service` with backpressure, fan-out, and poison-pill isolation?
4. **Networking (`VPC`, Subnets, `NAT`, `SG` vs `NACL`, `ALB` vs `NLB`):** How do packets cross AZs securely without leaking private DBs to the internet or blowing up cross-AZ data-transfer costs?
5. **Identity (`IAM Roles`, `IRSA` / Pod Identity):** How does `payment-service` talk to S3 and SQS with **zero static credentials**?

> **Core Mental Model:** Design every AWS workload around **Multi-AZ failure isolation** and **least-privilege boundaries**. Assume an entire Availability Zone (power/networking) can go dark at any second, and assume any container compromised at runtime should only reach the exact S3 prefix, SQS queue, and DB security group it owns.

---

## 2. How It Works (Internals & Architecture)

### 2.1 Multi-AZ Production VPC Topology (`order-service` & `payment-service`)

```text
  Internet ──► Route53 ──► AWS WAF ──► ALB (Public Subnets: AZ-a, AZ-b)
                                            │  (Security Group: allow 443 from 0.0.0.0/0)
  ┌─────────────────────────────────────────┼─────────────────────────────────────────┐
  │ VPC (10.0.0.0/16)                       │                                         │
  │   ┌────────────────────── AZ-a ─────────▼──────────┐   ┌────────── AZ-b ────────┐ │
  │   │ Public Subnet (10.0.1.0/24)                    │   │ Public Subnet          │ │
  │   │  [ALB Node]   [NAT Gateway A]                  │   │  [ALB Node]  [NAT GW B]│ │
  │   └──────────────────────┬─────────────────────────┘   └──────────┬─────────────┘ │
  │                          │ (egress to external PSP)               │               │
  │   ┌──────────────────────▼─────────────────────────┐   ┌──────────▼─────────────┐ │
  │   │ Private App Subnet (10.0.11.0/24)              │   │ Private App Subnet     │ │
  │   │  [order-service]  [payment-service] (Fargate)  │   │  [order-svc] [pay-svc] │ │
  │   └────────┬─────────────────────┬─────────────────┘   └────────────────────────┘ │
  │            │ VPC Gateway/Intf    │ (SG: allow 5432 from App-SG only)              │
  │            │ Endpoint (no NAT $) ▼                                                │
  │   ┌────────▼────────┐  ┌───────────────────────────┐   ┌────────────────────────┐ │
  │   │ S3 / DynamoDB / │  │ Private Data Subnet       │   │ Private Data Subnet    │ │
  │   │ SQS Endpoints   │  │  [RDS PG 16 Primary] ─────┼──►│  [RDS PG 16 Standby]   │ │
  │   └─────────────────┘  └───────────────────────────┘   └────────────────────────┘ │
  └───────────────────────────────────────────────────────────────────────────────────┘
```

#### VPC Building Blocks & Failure Mechanics
- **Public vs. Private Subnets:** The only difference is the **Route Table**. A Public Subnet has a route `0.0.0.0/0 -> Internet Gateway (IGW)` and hosts ALBs and NAT Gateways. Private App & Data Subnets route `0.0.0.0/0 -> NAT Gateway` (for outbound calls like `payment-service` reaching an external PSP) or have **no internet route at all** (Private Data Subnets for RDS).
- **NAT Gateway Trap:** Put one NAT Gateway **per AZ**. If AZ-a goes down and AZ-b routes through AZ-a's NAT Gateway, AZ-b loses outbound internet too—and cross-AZ NAT traffic incurs extra \$0.01/GB data-transfer charges.
- **VPC Endpoints (Gateway vs. Interface):** Traffic from `payment-service` to **S3** or **DynamoDB** via a **Gateway Endpoint** (free) or to **SQS/SNS/Secrets Manager** via **Interface Endpoints (PrivateLink)** stays inside the AWS backbone and avoids NAT Gateway per-GB processing charges (\$0.045/GB).
- **Security Groups (SG) vs. Network ACLs (NACL):**
  - **Security Group:** Instance/ENI-level virtual firewall, **stateful** (allow inbound 8080 automatically permits the return packet), **allow-only** rules, supports **SG-to-SG references** (`allow TCP 5432 from sg-order-service`). This is your primary micro-segmentation tool.
  - **NACL:** Subnet-level firewall, **stateless** (must explicitly allow inbound AND ephemeral outbound ports `1024-65535`), numbered **allow + explicit deny** rules evaluated in order. Used mainly for coarse subnet guardrails or emergency IP-block denies.

---

### 2.2 Load Balancing: ALB (L7) vs. NLB (L4)

- **ALB (Application Load Balancer — Layer 7):** Terminates TLS (`ACM` certs), parses HTTP/1.1, HTTP/2, gRPC, WebSockets, routes by path/host/header (`/api/v1/orders` → `order-service` Target Group, `/api/v1/payments` → `payment-service` Target Group), supports AWS WAF integration and OIDC auth. Adds ~1–3 ms latency.
- **NLB (Network Load Balancer — Layer 4):** Forwards TCP/UDP/TLS at kernel/Hyperplane speed with ultra-low sub-millisecond latency, **static Elastic IPs** (vital when B2B partners or PSPs require IP allowlisting), and preserves client source IP natively. Used for non-HTTP protocols, Kafka/mTLS passthrough, or extreme millions-RPS workloads.

---

### 2.3 Compute Options: EC2 vs. ECS Fargate vs. EKS vs. Lambda

- **EC2 (Self-Managed VMs + ASG):** Full control over OS, kernel tuning, NVMe instance stores, and Spot/Reserved pricing. Highest operational toil (AMI patching, OS security, custom bin-packing).
- **ECS Fargate (Serverless Containers):** AWS manages the underlying EC2 hosts and container scheduler (`ECS`). You define a **Task Definition** (CPU/memory/IAM Task Role) and **Service** (desired count, ALB target group). Zero host patching; billed per vCPU-second + GB-second of the task. Best default for pure AWS teams running Spring Boot microservices.
- **EKS (Managed Kubernetes 1.31):** AWS runs the K8s Control Plane (API server, `etcd`), while you run Worker Nodes (EC2 Managed Node Groups, Karpenter, or Fargate). Highest portability and ecosystem richness (Helm, Istio, ArgoCD), but steep operational complexity (K8s upgrades, CNI IP exhaustion, add-on lifecycle).
- **AWS Lambda (Serverless Functions):** Event-driven microVM (Firecracker), scales to zero, 15-minute max execution, max 10 GB RAM. For **Java 21 / Spring Boot**, JVM cold starts (1.5–4s) hurt synchronous APIs unless mitigated with **SnapStart** (CRaC checkpoint/restore) or **GraalVM Native Image**. Great for async S3 receipt processing or scheduled cleanup jobs, not low-latency Spring monoliths.

---

### 2.4 Storage & Databases: S3, RDS PostgreSQL 16, Aurora & DynamoDB

1. **Amazon S3 (Object Storage):**
   - **11 nines (99.999999999%) durability** across >= 3 AZs in a region. **Strong read-after-write consistency** for all PUTs, overwrites, and DELETEs (since Dec 2020).
   - Store `payment-service` PDF receipts, audit payloads, and static assets. Never route large files *through* `order-service` JVM heap—generate **Pre-signed S3 URLs** (valid for 5 minutes) so clients upload/download directly with S3.
   - Use **Lifecycle Policies** (`Standard` → `Standard-IA` after 30d → `Glacier Instant Retrieval` after 90d) and **SSE-KMS** + **Block Public Access**.
2. **RDS PostgreSQL 16 (Multi-AZ) vs. Amazon Aurora:**
   - **RDS Multi-AZ (Instance):** Synchronous physical block replication (`DRBD`/EBS-level) to a **hot standby** in another AZ. Standby cannot serve reads! On primary failure, RDS flips the DNS CNAME to standby in **~60–120 seconds**. Add separate async **Read Replicas** for read scaling.
   - **Aurora PostgreSQL:** Cloud-native **decoupled storage** layer striped across **6 copies in 3 AZs** (4/6 write quorum, 3/6 read quorum). Up to **15 low-lag (<10–20 ms) read replicas** sharing the *same* storage volume; automatic storage scaling up to 128 TB; failover typically **< 30 seconds**. Higher baseline cost, superior read scaling and recovery.
3. **DynamoDB (Managed NoSQL Key-Value / Wide-Column):**
   - Single-digit millisecond latency at virtually unlimited scale; storage partitioned by **Partition Key (PK)** + optional **Sort Key (SK)**.
   - Ideal for `payment-service` idempotency keys, webhook deduplication, or high-write audit events—**not** ad-hoc relational joins.
   - **Capacity Modes:** **On-Demand** (pay-per-request, absorbs spiky flash sales, ~5–7x pricier per unit than steady provisioned) vs. **Provisioned + Auto-Scaling**.
   - **Consistency:** Default reads are **Eventually Consistent** (half RCU cost); set `ConsistentRead=true` for strong reads from the partition leader. Use **DynamoDB Streams** + Lambda/EventBridge Pipes for CDC.

---

### 2.5 Messaging: SQS (Standard vs. FIFO) & SNS Fan-Out

```text
  order-service ──(Publish OrderCreated)──► SNS Topic (order-events)
                                                │
                       ┌────────────────────────┴────────────────────────┐
                       ▼ Filter: eventType=ORDER_CREATED                 ▼ Filter: all
             SQS Queue: payment-queue                         SQS Queue: analytics-queue
               │  (VisibilityTimeout = 60s)                     │
               ▼  (maxReceiveCount = 3 -> DLQ)                  ▼
         payment-service                                 reporting-worker
               │ (after 3 failures)
               ▼
         payment-dlq (CloudWatch Alarm!)
```

- **SQS Standard:** Nearly unlimited TPS, **at-least-once delivery**, **best-effort ordering** (duplicates and out-of-order messages happen—consumers *must* be idempotent!).
- **SQS FIFO:** Strict per-`MessageGroupId` ordering and **exactly-once processing** (5-minute deduplication window via `MessageDeduplicationId`), capped at 300 TPS (or 3,000 TPS with batching; up to 70k TPS with high-throughput FIFO mode).
- **Visibility Timeout:** When `payment-service` polls a message, SQS hides it (does *not* delete it) for `VisibilityTimeout` (e.g., 60s). Only when `payment-service` finishes processing does it call `DeleteMessage`. If processing exceeds `VisibilityTimeout`, another consumer receives the same message concurrently!
- **SNS + SQS Fan-Out:** SNS is push-based pub/sub (ephemeral—if a subscriber is down beyond retry policy, messages drop). Pairing **SNS → multiple SQS queues** gives durable, buffered fan-out with independent consumer scaling, filtering (`FilterPolicy`), and per-queue DLQs.

---

### 2.6 IAM Roles, Task Roles & EKS IRSA

Never bake `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` into `application.yml`, Docker images, or `.env` files.
- **STS Temporary Credentials:** Compute assumes an **IAM Role** and receives short-lived rotating credentials via local metadata/token endpoints:
  - **EC2:** IMDSv2 (`169.254.169.254` with session token—always disable IMDSv1 to block SSRF credential theft!).
  - **ECS Fargate:** **Task Role** (app permissions like S3/SQS) vs. **Task Execution Role** (infra permissions for the ECS agent to pull ECR images & fetch Secrets Manager values at boot).
  - **EKS 1.31:** **IRSA (IAM Roles for Service Accounts)** via OIDC token projection into the pod, or **EKS Pod Identity** (simpler newer alternative without per-cluster OIDC provider wiring). **Never** attach app permissions to the EC2 Worker Node role—otherwise *every* pod on that node inherits them!

---

## 3. Practical Config / Code Examples

### 3.1 Spring Boot 3.4 AWS SDK v2 + SQS Idempotent Consumer (`payment-service`)

```yaml
# payment-service/src/main/resources/application-aws.yml
spring:
  cloud:
    aws:
      region:
        static: us-east-1
      sqs:
        listener:
          max-concurrent-messages: 10
          max-messages-per-poll: 10
          poll-timeout: 20s # Long polling reduces empty ReceiveMessage API cost by ~90%
```

```java
@Service
public class OrderCreatedSqsListener {

    private final PaymentProcessor paymentProcessor;
    private final DynamoDbClient dynamoDb;

    public OrderCreatedSqsListener(PaymentProcessor paymentProcessor, DynamoDbClient dynamoDb) {
        this.paymentProcessor = paymentProcessor;
        this.dynamoDb = dynamoDb;
    }

    // Spring Cloud AWS 3.x automatically deletes the SQS message on normal return
    // and leaves it for retry (until maxReceiveCount -> DLQ) if an exception is thrown.
    @SqsListener("${app.queues.payment-orders}")
    public void onOrderCreated(OrderCreatedEvent event) {
        // Guard against SQS Standard at-least-once duplicates using DynamoDB conditional write
        boolean acquired = tryAcquireIdempotencyLock(event.orderId());
        if (!acquired) {
            return; // Already processed or in-flight; safe ack
        }
        paymentProcessor.authorize(event);
    }

    private boolean tryAcquireIdempotencyLock(String orderId) {
        try {
            dynamoDb.putItem(PutItemRequest.builder()
                .tableName("payment_idempotency")
                .item(Map.of(
                    "pk", AttributeValue.fromS("ORDER#" + orderId),
                    "ttlEpochSec", AttributeValue.fromN(
                        String.valueOf(Instant.now().plus(Duration.ofDays(7)).getEpochSecond()))
                ))
                .conditionExpression("attribute_not_exists(pk)")
                .build());
            return true;
        } catch (ConditionalCheckFailedException e) {
            return false;
        }
    }
}
```

### 3.2 Least-Privilege IAM Policy for `payment-service` Task Role / IRSA

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ConsumePaymentQueueOnly",
      "Effect": "Allow",
      "Action": ["sqs:ReceiveMessage", "sqs:DeleteMessage", "sqs:ChangeMessageVisibility", "sqs:GetQueueAttributes"],
      "Resource": "arn:aws:sqs:us-east-1:123456789012:payment-orders-queue"
    },
    {
      "Sid": "DynamoDbIdempotencyAndAudit",
      "Effect": "Allow",
      "Action": ["dynamodb:PutItem", "dynamodb:GetItem", "dynamodb:UpdateItem"],
      "Resource": "arn:aws:dynamodb:us-east-1:123456789012:table/payment_idempotency"
    },
    {
      "Sid": "PutReceiptsPrefixOnly",
      "Effect": "Allow",
      "Action": ["s3:PutObject", "s3:GetObject"],
      "Resource": "arn:aws:s3:::prod-ecommerce-receipts/payments/*"
    }
  ]
}
```

---

## 4. Trade-offs & Comparisons

### 4.1 AWS Compute Comparison

| Dimension | EC2 + ASG | ECS Fargate | EKS (Kubernetes 1.31) | AWS Lambda |
|-----------|-----------|-------------|------------------------|------------|
| **Unit of Scaling** | VM (minutes) | Container Task (20–45s) | Pod (1–10s if node warm) | Function Invocation (ms–s) |
| **OS / Host Patching** | You manage | AWS manages | You (Node Group) / Karpenter | AWS manages |
| **Steady-State Cost** | Lowest (Reserved/Spot) | ~20–30% premium over EC2 | EC2 cost + \$72/mo control plane | Expensive at high constant QPS |
| **Portability** | Low (AWS AMIs/UserData) | Low (ECS Task Defs) | **High** (Standard K8s API) | Low (Lambda event model) |
| **Java / Spring Fit** | Good | **Sweet spot** for AWS-only | **Sweet spot** for platform teams | Poor without SnapStart/Native |

### 4.2 AWS Storage & Database Comparison

| Service | Data Model | Consistency & Failover | Max Scale / Sweet Spot | When NOT to Use |
|---------|------------|------------------------|------------------------|-----------------|
| **RDS PostgreSQL 16 Multi-AZ** | Relational (ACID) | Strong on Primary; DNS failover ~60–120s | Vertical + Read Replicas; OLTP up to ~64 TB | Massive write sharding or 10+ read replicas |
| **Aurora PostgreSQL** | Relational (Shared 6-way storage) | < 30s failover; 15 low-lag replicas | High read fan-out, fast crash recovery | Small steady workloads sensitive to I/O costs |
| **DynamoDB** | Key-Value / Document | Eventual (default) or Strong per partition | Single-digit ms at arbitrary TPS | Complex SQL joins, aggregations, ad-hoc queries |
| **S3** | Object / Blob | Strong read-after-write; 11 nines | Unlimited objects (up to 5 TB each) | Low-latency transactional record updates |

### 4.3 Security Groups vs. Network ACLs

| Feature | Security Group (SG) | Network ACL (NACL) |
|---------|---------------------|--------------------|
| **Scope** | ENI / Instance / Task / Pod | Entire Subnet |
| **Statefulness** | **Stateful** (return traffic auto-allowed) | **Stateless** (explicit inbound & outbound rules) |
| **Rules** | Allow only (implicit deny) | Allow & explicit Deny (evaluated by rule number) |
| **Dynamic References** | Can reference other SGs (`sg-order-svc`) | CIDR blocks only |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha — RDS DNS Caching in the JVM:** When RDS Multi-AZ fails over, AWS updates the RDS endpoint's DNS CNAME TTL (typically 5–60s). Older JVM configs or OS caches with `networkaddress.cache.ttl=-1` cache the old primary IP forever until you restart the pods! Always verify JVM DNS TTL (Java 21 defaults to 30s when no security manager is set, or explicitly set `-Dnetworkaddress.cache.ttl=5`) and ensure HikariCP `maxLifetime` (e.g., `1800000` ms) / `connectionTimeout` evicts dead sockets quickly.

> **⚠️ Gotcha — SQS Short Polling & Visibility Timeout Starvation:** Leaving `WaitTimeSeconds=0` (short polling) causes `payment-service` to burn millions of billable empty `ReceiveMessage` calls per day; always use `WaitTimeSeconds=20`. Worse, if `payment-service` calls a slow external PSP (taking 45s) while `VisibilityTimeout=30s`, SQS re-delivers the *same* order to a second worker—causing **double charges** unless you implement idempotency keys *and* set `VisibilityTimeout >= 6x` p99 processing time (or extend visibility via heartbeat).

> **⚠️ Gotcha — RDS Connection Exhaustion on Auto-Scaling:** Unlike DynamoDB (stateless HTTP), PostgreSQL spawns a backend OS process per connection. If `order-service` auto-scales from 5 to 60 Fargate tasks and each task has a HikariCP pool of `maximumPoolSize=20`, you suddenly open `1,200` DB connections and crash RDS `t4g.medium` (`max_connections ~ 400`). Put **RDS Proxy** in front of RDS/Aurora or size HikariCP pools conservatively (`max_pool_size` per instance bounded by max replica count).

> **⚠️ Gotcha — NAT Gateway Bill Shock:** Pulling large Docker images from Docker Hub or writing high-volume payloads to S3/DynamoDB from private subnets *without* VPC Endpoints routes every gigabyte through the NAT Gateway (\$0.045/GB + cross-AZ fees). Always attach free S3/DynamoDB **Gateway Endpoints** and ECR/SQS **Interface Endpoints** in high-throughput VPCs.

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip — Justifying ECS Fargate vs. EKS:** Don't say "EKS is always better because Kubernetes is industry standard." A 14 YoE answer weighs **organizational leverage**: *"For a pure-AWS team with 10–30 microservices, ECS Fargate gives us container isolation, zero EC2 patching, native ALB/IAM Task Role integration, and fast delivery without paying the Kubernetes operational tax. I choose EKS when we need multi-cloud portability, custom operators, Istio mTLS service mesh, or dense Karpenter Spot bin-packing at large fleet scale."*

> **🎯 Interview Tip — Explaining VPC Isolation & Least Privilege:** Walk the interviewer left-to-right on a whiteboard: *"Public subnets hold only ALBs and per-AZ NAT Gateways. Application containers sit in private app subnets with no public IPs; RDS sits in isolated data subnets with zero internet route. Security Groups chain by identity—`RDS-SG` only accepts 5432 from `OrderService-SG`, and `payment-service` uses an IAM Task Role / EKS IRSA with prefix-scoped S3 and queue-scoped SQS permissions rather than static keys."*

> **🎯 Interview Tip — AWS Messaging vs. Kafka Decision:** Frame it cleanly: *"Use **SNS + SQS** when you want managed serverless decoupling, per-consumer independent retry/DLQ, and zero broker ops for standard command/event queues. Choose **MSK (Kafka)** when you need ordered event replay over days/weeks, high-throughput partitioned streaming, consumer-group offset management, or stream processing (Kafka Streams)."*
