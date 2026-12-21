# 02 — Cloud Foundry Essentials (Diego, Buildpacks, VCAP & Zero-Downtime Deploys)

> **Tracker ID:** `CL-02`  
> **Prerequisites:** None *(Foundation for `CL-03`, `CL-05`, and CF-to-AWS/K8s migration discussions)*  
> **Pinned Stack:** Cloud Foundry / TAS (Diego) · GoRouter · Java Buildpack 4.x · Paketo Buildpacks · Java 21 · Spring Boot 3.4.x · `spring-cloud-bindings`

---

## 1. Concept / Mental Model

Cloud Foundry (CF) is an **opinionated PaaS** (Platform-as-a-Service) built around the developer contract: *"Here is my compiled JAR (`order-service.jar`) and a `manifest.yml` — you build the runtime image, wire the database credentials, route HTTPS traffic, aggregate logs, and keep N healthy instances running."*

Whereas Kubernetes gives you **building blocks** (`Pod`, `Deployment`, `Service`, `Ingress`, `Dockerfile`), Cloud Foundry hides infrastructure behind a single lifecycle command: **`cf push`**. Understanding CF's internals matters in two real-world senior scenarios:
1. Maintaining or tuning production JVM microservices still running on Tanzu Application Service (TAS) / Cloud Foundry.
2. Designing and executing **legacy CF-to-AWS (ECS/EKS) migrations**, where you must consciously replace everything CF did "for free" (buildpacks, memory calculation, `VCAP_SERVICES` service binding, GoRouter blue-green, and Loggregator).

> **Core Mental Model:** Cloud Foundry couples **source/artifact-to-container staging** (Buildpacks), **desired-state scheduling** (Diego), **L7 dynamic routing** (`GoRouter`), and **service credential injection** (`VCAP_SERVICES`) into one integrated PaaS. When migrating off CF to ECS/EKS, every one of those "invisible" conveniences becomes an explicit engineering responsibility.

---

## 2. How It Works (Internals & Architecture)

### 2.1 Cloud Foundry Control & Data Plane Architecture

```text
  Developer / CI (cf push)                  External Clients (HTTPS)
         │                                           │
         ▼                                           ▼
  ┌──────────────┐                          ┌─────────────────┐
  │ Cloud        │  1. Stores droplet       │    GoRouter     │ (Stateless L7 HTTP/WS
  │ Controller   │◄─── (Blobstore/S3)       │ (Dynamic Route  │  Routing Table updated
  │ (CC API)     │                          │  Table via NATS)│  every ~few seconds)
  └──────┬───────┘                          └────────┬────────┘
         │ 2. Desired LRP                            │
         ▼                                           │
  ┌──────────────┐     3. Auctions task     ┌────────▼──────────────────────────┐
  │ Diego BBS &  ├─────────────────────────►│ Diego Cell (Linux VM)             │
  │ Auctioneer   │                          │  ┌─────────────────────────────┐  │
  └──────────────┘                          │  │ Garden Container (cgroups)  │  │
         ▲                                  │  │  • order-service (Java 21)  │  │
         │ 4. Health & route registration   │  │  • JVM Memory Calculator    │  │
         └────────── Route Emitter ◄────────┤  └─────────────────────────────┘  │
                                            │  Loggregator Metron Agent ────────┼──► Firehose / Splunk
                                            └───────────────────────────────────┘
```

#### Core Components & Responsibilities
- **Cloud Controller (CC):** REST API brain for `cf push`, org/space/RBAC boundaries, service broker orchestration (`cf create-service` / `cf bind-service`), and storing staged **Droplets** (the buildpack + app JAR bundle) in the Blobstore.
- **Diego (BBS, Auctioneer, Cell, Rep):** CF's container orchestrator (the PaaS analog of Kubernetes scheduler + `kubelet`):
  - **BBS (Bulletin Board System):** Stores desired state (`DesiredLRP` — Long-Running Process, e.g., 4 instances of `order-service`) and actual state (`ActualLRP`) backed by a distributed consensus DB.
  - **Auctioneer:** Places app instances across **Diego Cells** balancing memory, disk, and **Availability Zone (AZ)** spread.
  - **Diego Cell & Garden:** Host VM running **Garden** Linux containers (`namespaces` + `cgroups`), health checks (`port`, `http`, or `process`), and **Route Emitter** (advertises healthy container `IP:port` pairs to GoRouter).
- **GoRouter:** L7 reverse proxy handling TLS termination and routing `https://orders.apps.corp.com` across healthy app container endpoints. When an instance fails its health check, Diego stops it and Route Emitter immediately unregisters its route from GoRouter.
- **Loggregator:** Captures `STDOUT` / `STDERR` streams from every Garden container and forwards them via the **Firehose** to external log sinks (Splunk, ELK, Datadog) — fulfilling 12-Factor log streaming.

---

### 2.2 Java Buildpacks & the JVM Memory Calculator (Critical!)

During **`cf push` staging**, the **Java Buildpack (JBP 4.x)** (or cloud-native **Paketo Buildpack**) inspects `order-service.jar` and builds a self-contained runnable **Droplet** containing:
1. OpenJDK JRE (Java 21)
2. Spring Boot auto-reconfiguration / `spring-cloud-bindings`
3. **Java Buildpack Memory Calculator** — computes exact JVM flags at container boot from the container's `memory` limit (e.g., `1G` in `manifest.yml`).

#### Why the Memory Calculator Exists
A JVM container does **not** use 100% of container RAM for Heap (`-Xmx`). If you set `-Xmx1024m` inside a `1G` Garden container, the JVM crashes with **Linux `OOMKilled` (exit code 137)** as soon as Metaspace, Thread Stacks, Code Cache, or Direct Memory allocate above 0 MB!

```text
  Total Container Memory Limit (e.g., 1024 MB in manifest.yml)
  ├── Headroom (~5–10% reserved for OS/native libs)
  ├── Metaspace (-XX:MaxMetaspaceSize, calculated from # of loaded classes in JAR!)
  ├── Thread Stacks (-Xss1M × thread count, e.g., 250 threads = 250 MB!)
  ├── Direct Memory (-XX:MaxDirectMemorySize, Netty/NIO buffers)
  ├── Reserved Code Cache (-XX:ReservedCodeCacheSize=240M)
  └── Heap (-Xmx = Remainder! e.g., ~400–500 MB)
```

> **Key Mechanism:** Notice that **thread count directly eats your Heap budget** in Java Buildpack (`JBP_CONFIG_OPEN_JDK_JRE: '{ memory_calculator: { stack_threads: 250 } }'`). If Tomcat's `server.tomcat.threads.max` defaults to 200 and you have HikariCP/Kafka/scheduler threads, reducing `stack_threads` or switching to **Java 21 Virtual Threads** (`spring.threads.virtual.enabled=true`) dramatically shrinks native stack reservations and gives more memory back to Heap (or lets you shrink container size).

---

### 2.3 `VCAP_SERVICES`, `VCAP_APPLICATION` & Spring Cloud Bindings

When you bind a managed PostgreSQL or RabbitMQ instance (`cf bind-service order-service orders-pg-db`), Cloud Foundry injects a JSON blob into the container's `VCAP_SERVICES` environment variable:

```json
{
  "aws-rds-postgres": [
    {
      "name": "orders-pg-db",
      "label": "aws-rds-postgres",
      "tags": ["relational", "postgresql"],
      "credentials": {
        "uri": "postgres://u123:secret@rds-prod.internal:5432/orders",
        "jdbcUrl": "jdbc:postgresql://rds-prod.internal:5432/orders",
        "username": "u123",
        "password": "secret"
      }
    }
  ]
}
```

- **Modern Spring Boot 3.x Way (`spring-cloud-bindings`):** Legacy `spring-cloud-connectors` / JBP Auto-Reconfiguration is deprecated/removed for Boot 3. Modern apps (via **Paketo** or `java-buildpack` 4.x with `spring-cloud-bindings` v2) use `Spring Boot EnvironmentPostProcessor` to read `VCAP_SERVICES` (or K8s Service Binding volumes `/bindings/*`) and automatically set `spring.datasource.url`, `username`, and `password`—with zero CF-specific Java code.
- **Explicit Property Alternative:** In `application-cloud.yml`, Spring Boot natively parses `VCAP_SERVICES` via `vcap.services.<service-name>.credentials.*` (injected by Spring Boot's `CloudFoundryVcapEnvironmentPostProcessor` when `VCAP_APPLICATION` is present).

---

### 2.4 Zero-Downtime Deployments: Rolling vs. Blue-Green Route Switching

1. **Native Rolling Deployment (`cf push --strategy rolling`):**
   - Cloud Controller creates a new Deployment resource and spins up new instances ("web" process) one-by-one (or canary batch) *alongside* old instances.
   - Once a new instance passes its `/actuator/health/readiness` check, GoRouter adds it to the route pool and drains/stops an old instance.
   - **Limitation:** Old and new code serve traffic *simultaneously* during rollout (DB schemas and API contracts must be backward-compatible), and `manifest.yml` route/service changes are trickier to roll back instantaneously compared to blue-green.

2. **Classic Blue-Green (Route Switching):**
   ```text
     Phase 1 (Deploy Green Dark):  orders.corp.com ──► [order-service-blue (v1)]
                                   orders-dark.corp ──► [order-service-green (v2)] (smoke test!)

     Phase 2 (Map Prod Route):     orders.corp.com ──┬─► [order-service-blue (v1)]
                                                     └─► [order-service-green (v2)]

     Phase 3 (Unmap Blue):         orders.corp.com ──► [order-service-green (v2)]
                                   (Keep Blue stopped as instant warm rollback!)
   ```

---

## 3. Practical Config & CLI Examples

### 3.1 Production `manifest.yml` for `order-service`

```yaml
---
applications:
  - name: order-service
    instances: 4                          # Spread across Diego AZs by Auctioneer
    memory: 1536M                         # Container cgroup limit fed to JBP Memory Calculator
    disk_quota: 1G
    path: target/order-service-3.4.0.jar
    buildpacks:
      - java_buildpack_offline            # Pinned offline buildpack for air-gapped/reproducible builds
    health-check-type: http
    health-check-http-endpoint: /actuator/health/readiness
    health-check-invocation-timeout: 5
    timeout: 120                          # Max startup time before Diego kills container
    routes:
      - route: orders.apps.prod.internal
    services:
      - orders-pg-db                      # Bound via VCAP_SERVICES
      - orders-redis
      - ecommerce-rabbitmq
    env:
      SPRING_PROFILES_ACTIVE: cloud
      # Tune JBP Memory Calculator: Java 21 + Virtual Threads need fewer OS platform threads
      JBP_CONFIG_OPEN_JDK_JRE: '{ jre: { version: 21.+ }, memory_calculator: { stack_threads: 120 } }'
      JAVA_OPTS: >-
        -XX:+UseZGC
        -XX:+ZGenerational
        -Dnetworkaddress.cache.ttl=5
```

### 3.2 Spring Boot 3.4 `application-cloud.yml` Reading `VCAP_SERVICES`

```yaml
# order-service/src/main/resources/application-cloud.yml
spring:
  threads:
    virtual:
      enabled: true # Java 21 virtual threads — minimizes platform thread stack memory
  datasource:
    # Works out-of-the-box via Spring Boot's CloudFoundryVcapEnvironmentPostProcessor
    url: ${vcap.services.orders-pg-db.credentials.jdbcUrl}
    username: ${vcap.services.orders-pg-db.credentials.username}
    password: ${vcap.services.orders-pg-db.credentials.password}
    hikari:
      maximum-pool-size: 10 # 4 instances × 10 = 40 DB connections total
      connection-timeout: 3000

server:
  shutdown: graceful

spring.lifecycle.timeout-per-shutdown-phase: 25s
```

### 3.3 Blue-Green & Rolling CLI Workflow

```bash
# Option A: Built-in Zero-Downtime Rolling Push
cf push order-service -f manifest.yml --strategy rolling
# If smoke check fails mid-rollout:
cf cancel-deployment order-service

# Option B: Explicit Blue-Green Route Switching (Full Smoke Test Before Prod Traffic)
cf push order-service-green -f manifest.yml --no-route
cf map-route order-service-green apps.prod.internal --hostname orders-smoke
# ... run automated smoke suite against https://orders-smoke.apps.prod.internal ...
cf map-route order-service-green apps.prod.internal --hostname orders
cf unmap-route order-service-blue apps.prod.internal --hostname orders
cf stop order-service-blue   # Keep stopped for instant cf map-route rollback
```

---

## 4. Trade-offs & Comparisons: Cloud Foundry vs. Kubernetes (EKS)

| Dimension | Cloud Foundry (PaaS) | Kubernetes / EKS 1.31 (CaaS) |
|-----------|----------------------|------------------------------|
| **Abstraction Level** | **App-centric** (`cf push` from JAR/code) | **Container/Infra-centric** (Dockerfiles, Pods, Services, Ingress, RBAC) |
| **Developer Velocity** | Very high for standard 12-factor HTTP/worker apps | Slower initially; requires Helm/Kustomize/platform templates |
| **Runtime Flexibility** | Constrained (buildpacks, HTTP/TCP via GoRouter, no custom sidecars easily) | **Arbitrary** (Init containers, DaemonSets, Envoy/Istio sidecars, GPUs, StatefulSets) |
| **Service Binding** | Built-in (`cf bind-service` → `VCAP_SERVICES`) | DIY / External Secrets Operator / AWS IRSA + Terraform |
| **Networking / Mesh** | GoRouter L7 only (container-to-container via CF internal DNS optional) | CoreDNS, NetworkPolicies, Service Mesh (mTLS, canary traffic weights) |
| **Licensing & Lock-in** | Heavy VMware/Tanzu licensing cost; CF-specific manifests | CNCF open standard; massive ecosystem & cloud-native talent pool |
| **Migration Strategy** | Target platform for legacy rapid standardization | Target platform for modern microservices, FinOps, and AWS-native services |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha — Memory Calculator `OOMKilled` on Uncapped Direct Memory / Threads:** The Java Buildpack Memory Calculator assumes a fixed `stack_threads` count (default `250`). If `order-service` spawns unbounded `Executors.newCachedThreadPool()` or Kafka/Reactor Netty threads beyond `stack_threads` + direct memory headroom, native RSS exceeds the Garden container's `1536M` cgroup limit and Diego kills the app with **exit code 137 (`OUT OF MEMORY`)** — even while Heap usage looks healthy at 50%! Always monitor **container RSS** vs **JVM Heap**, cap thread pools, and prefer Java 21 Virtual Threads.

> **⚠️ Gotcha — `spring-cloud-connectors` Removal in Spring Boot 3:** During a legacy Spring Boot 2.x → 3.x upgrade on Cloud Foundry, older apps relying on `spring-cloud-spring-service-connector` or JBP's legacy `spring-auto-reconfiguration` fail to boot or miss `VCAP_SERVICES` bindings. Replace them with `spring-cloud-bindings` (or explicit `${vcap.services.<name>.credentials.*}` properties).

> **⚠️ Gotcha — `health-check-type: port` vs `http` During Spring Boot Startup:** With `health-check-type: port`, Diego marks an app healthy the instant Tomcat binds port 8080—even if Liquibase migrations or Kafka consumers haven't finished initializing, causing GoRouter to send live traffic into an unready pod (503/500 errors). Always set `health-check-type: http` pointing to `/actuator/health/readiness` (never an endpoint that checks downstream DBs as a *liveness* check, or a DB blip will cause Diego to crash-loop every container!).

> **⚠️ Gotcha — CF-to-AWS Migration Blind Spots:** Teams migrating from CF to ECS/EKS often forget three CF features they took for granted: (1) **Buildpack-managed JDK security patching** (on EKS you must rebuild Docker base images on CVEs), (2) **Loggregator stdout shipping** (on ECS/EKS you must configure CloudWatch / Fluent Bit), and (3) **GoRouter sticky sessions / zero-downtime `SIGTERM` drain** (you must configure ALB deregistration delay + Spring Boot `server.shutdown=graceful`).

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip — Explaining How You Migrated Off Cloud Foundry:** Frame it as trading PaaS convenience for architectural control and unit economics: *"Cloud Foundry gave us tremendous developer speed via `cf push`, Java Buildpack memory math, and `VCAP_SERVICES`, but licensing cost, limited sidecar/mesh support, and friction integrating AWS-native IAM/MSK pushed us to ECS Fargate / EKS. To migrate safely without losing PaaS ergonomics, we standardized on Paketo/multi-stage Docker images, `spring-cloud-bindings` / AWS Secrets Manager + IRSA, ALB readiness probes, and GitHub Actions golden templates."*

> **🎯 Interview Tip — Explaining JVM Container Memory (`-Xmx` Sizing):** If asked why a `1 GB` container shouldn't have `-Xmx1024m`, quote the exact breakdown: *"JVM memory is Heap + Metaspace + Thread Stacks (`count × -Xss`) + Code Cache + Direct/Native buffers + OS headroom. Cloud Foundry's Java Buildpack Memory Calculator popularized this rule by deducting non-heap footprints from the cgroup limit before calculating `-Xmx`—the exact same math applies in Docker/Kubernetes using `-XX:MaxRAMPercentage=70.0`."*
