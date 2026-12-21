# 05 — CI/CD, Deployment Strategies & 12-Factor App

> **Tracker ID:** `CL-05`  
> **Prerequisites:** `CL-01` (AWS ALB/ECS/EKS), `CL-02` (Cloud Foundry Blue-Green), `CL-03` (Docker & Kubernetes)  
> **Pinned Stack:** Java 21 · Spring Boot 3.4.x · Docker 27 · Kubernetes 1.31 · AWS ALB · Flyway / Liquibase

---

## 1. Concept / Mental Model

Writing clean Spring Boot code is half the job; **getting it into production 10 times a day with zero downtime and instant reversibility** is the other half. Mature delivery pipelines revolve around four principles:

1. **Build Once, Deploy Many (Artifact Immutability):** Compile `order-service` and build its container image **exactly once**, tag it by immutable Git SHA / digest (`sha256:...`), and promote that exact binary across `dev → staging → prod`—injecting environment differences strictly via external config.
2. **Decouple Deployment from Release:** Pushing code to production servers (**Deployment**) should be a boring, non-event guarded by **Feature Flags**; turning the capability on for users (**Release**) is a separate runtime business decision.
3. **Progressive Blast-Radius Control:** Choose **Rolling**, **Blue-Green**, **Canary**, or **Shadow** based on rollback speed, cost, and risk tolerance.
4. **Database Backward Compatibility:** Code can roll back in 30 seconds; **destructive database migrations cannot**. Schema changes must outlive rollback windows via **Expand-and-Contract**.

> **Core Mental Model:** A rollback is only fast if your **artifact is immutable**, your **service is stateless (12-Factor)**, and your **database schema is N-1 backward-compatible**. If any one of those three breaks, a "2-minute rollback" becomes a 2-hour SEV-1 outage.

---

## 2. How It Works (Internals & Architecture)

### 2.1 Immutable CI/CD Pipeline Architecture

```text
  Git Push (Trunk) ──► [ CI Stage: Build & Verify ]
                         1. mvn verify (Unit tests + Testcontainers integration)
                         2. SAST / Dependency / Trivy Image CVE Scan
                         3. Build & Sign OCI Image: ecr.../order-service:a1b2c3d
                                   │
                                   ▼  (Exact same SHA256 digest promoted!)
                       [ CD: Staging ] ──► Smoke + Contract Tests + DB Migration
                                   │
                                   ▼  (Manual Gate or Automated GitOps PR)
                       [ CD: Prod (Canary / Blue-Green) ]
                         1. Run Flyway Expand migration (K8s Job)
                         2. Shift 5% -> 25% -> 100% traffic + SLO Gate
                         3. Auto-rollback on 5xx / p99 spike
```

- **Never rebuild per environment:** If you run `mvn package` for Staging and run `mvn package` again for Prod, subtle Maven transitive updates or timestamps mean Staging did **not** test the binary Prod runs. Build once, promote the digest.
- **Never tag prod deployments with `:latest`:** `:latest` is mutable. If K8s scales up a new Pod 3 days later and pulls `:latest`, two Pods in the same ReplicaSet can accidentally run different code versions! Always deploy immutable SHA tags (`:git-a1b2c3d` or `@sha256:...`).

---

### 2.2 Deployment Strategies: Rolling vs. Blue-Green vs. Canary vs. Shadow

```text
  1. ROLLING UPDATE                 2. BLUE-GREEN                   3. CANARY
  [v1][v1][v1] -> [v1][v1][v2]      ALB ──► [Blue v1] (Live)        ALB ─┬─95%─► [v1][v1][v1]
  -> [v1][v2][v2] -> [v2][v2][v2]           [Green v2] (Idle->Live)      └─ 5%─► [v2] (Monitor SLOs!)
```

1. **Rolling Update (Default in Kubernetes `Deployment`):**
   - Incrementally replaces `v1` Pods with `v2` Pods controlled by `maxSurge` (extra pods allowed during rollout) and `maxUnavailable` (set to `0` for zero capacity dip).
   - **Pros:** Zero extra idle cluster capacity; built natively into K8s.
   - **Cons:** Both `v1` and `v2` handle live traffic concurrently (API/DB/Kafka contracts must be backward-compatible). Rollback takes minutes (must scale `v1` back up and wait for JVM warm-up).
2. **Blue-Green Deployment:**
   - Stand up a complete `Green (v2)` fleet alongside `Blue (v1)`, run smoke tests on a dark route, then flip the AWS ALB Target Group / K8s Service selector (or CF `cf map-route` / `cf unmap-route`) atomically.
   - **Pros:** Instant cutover and **instant rollback** (flip selector back to warm `Blue` in seconds); no mixed `v1`+`v2` serving simultaneously.
   - **Cons:** Doubles compute/RDS connection demand during rollout; risk of **cold JVM/JIT/Caffeine cache stampede** when 100% traffic flips to `Green` at once.
3. **Canary Deployment:**
   - Route 1–5% of production traffic (or internal employees via header `X-Canary: true`) to `v2` (via ALB weighted Target Groups, Gateway API `HTTPRoute`, or Argo Rollouts). Automated analysis checks `order-service` 5xx rate & p99 latency for 10 minutes before stepping to 25% → 50% → 100%.
   - **Pros:** Minimizes blast radius to a tiny slice of real users; catches real-world data edge cases missed in staging.
   - **Cons:** Slower total rollout; requires mature observability (`CL-04`) to evaluate canary health automatically.
4. **Shadow / Dark Launch (Traffic Mirroring):**
   - Proxy/Envoy duplicates live production requests asynchronously to `v2` while discarding `v2`'s response to the caller (user only sees `v1`).
   - **Pros:** Zero user impact; validates performance, memory, and response parity under real prod load.
   - **Cons:** **Dangerous for state-mutating endpoints!** Mirroring `POST /api/v1/orders` to `payment-service` v2 must mock/stub external PSP charges and write to an isolated shadow DB—otherwise you double-charge customers!

---

### 2.3 Feature Flags & Trunk-Based Development (TBD)

- **Trunk-Based Development:** Engineers merge small PRs to `main` daily (eliminating painful multi-week merge conflicts). Incomplete features (`new-bnpl-checkout`) ship dark behind a **Feature Flag** (`boolean enabled = flagClient.isEnabled("bnpl-checkout", userId)`).
- **Decoupling Deploy from Release:**
  - **Ops / Kill-Switch Flags:** Instantly shed load during a crisis (e.g., disable non-critical recommendation calls or switch PSP provider `Stripe -> Adyen`) in < 1 second without a redeploy.
  - **Release / Progressive Flags:** Roll out BNPL checkout to 1% → 10% → 100% of users by region/tier.
- **Flag Debt Discipline:** Every release flag must have an **owner and expiry ticket**; stale `if/else` toggles left for years rot into dead code paths and combinatorial testing nightmares.

---

### 2.4 The Database Rollback Trap (`Expand-and-Contract`)

Suppose `order-service` v2 renames `orders.total_amount` → `orders.gross_amount` in a single Flyway migration:
```sql
ALTER TABLE orders RENAME COLUMN total_amount TO gross_amount; -- ❌ BREAKS ROLLBACK!
```
- During a **Rolling** or **Canary** deploy, `v1` Pods still running immediately crash with `PSQLException: column "total_amount" does not exist`.
- Even in **Blue-Green**, if `v2` fails 20 minutes after cutover and you roll back to `v1`, **`v1` crashes on the mutated schema**!

#### Safe Solution: Expand-and-Contract (3-Step Zero-Downtime Pattern)

| Phase | Code & Migration Deployed | Active Schema Compatibility | Safe to Roll Back? |
|-------|---------------------------|-----------------------------|--------------------|
| **1. Expand** | Flyway adds `gross_amount` (**nullable!**). Deploy `v1.1` which **dual-writes** both `total_amount` and `gross_amount` (and backfill existing rows in batches). | Both `total_amount` & `gross_amount` exist and stay populated. | **Yes** (`v1` ignores `gross_amount`). |
| **2. Migrate Readers** | Deploy `v2` which reads/writes `gross_amount` (still writing `total_amount` if rollback to `v1.1` is needed). | Both columns remain valid. | **Yes** (roll back to `v1.1` anytime). |
| **3. Contract** | *Days later, once `v2` is 100% stable*, deploy Flyway `DROP COLUMN total_amount` + add `NOT NULL` constraint on `gross_amount`. | Only `gross_amount` remains. | Rollback window closed; clean state. |

---

### 2.5 The 12-Factor App Mapped to Spring Boot 3.4 & Kubernetes 1.31

| # | 12-Factor Principle | Spring Boot 3.4 & Kubernetes 1.31 Implementation |
|---|---------------------|-------------------------------------------------|
| **I. Codebase** | One codebase tracked in Git, many deploys | One repo per service (`order-service`), immutable SHA image promoted across envs |
| **II. Dependencies** | Explicitly declare & isolate dependencies | Maven/Gradle lockfile + self-contained multi-stage OCI image (no host JARs) |
| **III. Config** | Store config in the environment | `ConfigMap` + `Secret` / External Secrets injected as env vars / mounted files (`application.yml` placeholders) |
| **IV. Backing Services** | Treat DBs/queues/caches as attached resources | RDS, ElastiCache, SQS bound via URL/credentials—swappable without code changes |
| **V. Build, Release, Run** | Strictly separate build, release, and run stages | CI builds immutable image → CD combines image + env config → K8s runs Pod |
| **VI. Processes** | Execute app as stateless share-nothing processes | No HTTP `HttpSession` in JVM RAM or local `/uploads` disk; store state in Redis/RDS/S3 |
| **VII. Port Binding** | Export services via port binding | Embedded Tomcat binds `:8080`, exposed via K8s `Service` (`ClusterIP`) |
| **VIII. Concurrency** | Scale out via the process model | Scale horizontally via K8s `HPA` replicas (plus Java 21 Virtual Threads per Pod) |
| **IX. Disposability** | Fast startup & graceful shutdown | AppCDS / lean Spring context (<10s boot) + `preStop` + `server.shutdown=graceful` |
| **X. Dev/Prod Parity** | Keep dev, staging, prod as similar as possible | **Testcontainers** (real PostgreSQL 16 + LocalStack/Kafka in tests, never H2!) |
| **XI. Logs** | Treat logs as event streams | JSON to `STDOUT` (`logging.structured.format.console=ecs`), shipped by FluentBit |
| **XII. Admin Processes** | Run admin/migration tasks as one-off processes | Run Flyway/backfills as a **K8s `Job` / Argo PreSync hook**, NOT inside app startup across 10 Pods |

---

## 3. Practical Code / Config Examples

### 3.1 Kubernetes Pre-Deploy Migration `Job` (12-Factor XII)

Why avoid `spring.flyway.enabled=true` inside `order-service` Pod startup when scaling 10 replicas? Every Pod races for Flyway's advisory lock, delays readiness probes (risking `startupProbe` kills on slow index builds!), and couples schema changes to Pod autoscaling.

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: order-service-flyway-a1b2c3d
  namespace: prod
  annotations:
    argocd.argoproj.io/hook: PreSync    # Runs BEFORE Deployment rolls out new Pods
spec:
  backoffLimit: 2
  activeDeadlineSeconds: 300
  template:
    spec:
      restartPolicy: Never
      serviceAccountName: order-service-sa
      containers:
        - name: flyway
          image: flyway/flyway:10-alpine
          args: ["-locations=filesystem:/flyway/sql", "migrate"]
          env:
            - name: FLYWAY_URL
              valueFrom:
                configMapKeyRef: { name: order-service-config, key: db-url }
            - name: FLYWAY_USER
              valueFrom:
                secretKeyRef: { name: order-service-db-secret, key: username }
            - name: FLYWAY_PASSWORD
              valueFrom:
                secretKeyRef: { name: order-service-db-secret, key: password }
          volumeMounts:
            - name: migrations
              mountPath: /flyway/sql
      volumes:
        - name: migrations
          configMap:
            name: order-service-migrations
```

### 3.2 Feature Flag Separation in Spring Boot 3.4 (`order-service`)

```java
@Service
@RequiredArgsConstructor
public class CheckoutRoutingService {

    private final FeatureFlagClient featureFlags; // e.g., LaunchDarkly / Unleash / OpenFeature
    private final LegacyPaymentGateway legacyGateway;
    private final NextGenPspGateway nextGenGateway;

    public PaymentReceipt authorize(Order order) {
        // Decouple deploy from release + instant kill switch if NextGen PSP degrades
        boolean useNextGen = featureFlags.isEnabled(
                "nextgen-psp-routing",
                EvaluationContext.of("userId", order.userId(), "region", order.region())
        );
        return useNextGen ? nextGenGateway.charge(order) : legacyGateway.charge(order);
    }
}
```

---

## 4. Trade-offs & Comparisons

### 4.1 Deployment Strategy Comparison

| Strategy | Rollout Speed | Rollback Speed | Extra Infra Cost | Mixed `v1`+`v2` Live? | Best Use Case |
|----------|---------------|----------------|------------------|-----------------------|---------------|
| **Rolling Update** | Medium | Slow (minutes) | Minimal (`maxSurge: 1`) | Yes | Routine stateless backward-compatible releases |
| **Blue-Green** | Instant cutover | **Instant (< 5s)** | **2x compute during deploy** | No (post-cutover) | High-risk releases needing instant fallback |
| **Canary** | Slow (staged gates) | Fast (shift weight to 0%) | Low (1–2 canary Pods) | Yes | Checkout/payment changes validated on real SLOs |
| **Shadow / Mirror** | N/A (non-serving) | N/A | 2x compute for shadow | Yes (read-only/isolated) | Benchmarking major rewrites (e.g., CF → EKS) |

---

## 5. ⚠️ Gotchas & Production Traps

> **⚠️ Gotcha 1 — Blue-Green Connection & Cache Storm on Cutover:**  
> Flipping 100% of traffic from warm `Blue` to cold `Green` instantly sends thousands of requests to un-JIT-compiled JVM methods, empty Caffeine caches, and unopened HikariCP pools—causing latency spikes and RDS CPU saturation. **Fix:** Warm up `Green` via synthetic traffic or AppCDS, or prefer **Canary** (5% → 25% → 100%).

> **⚠️ Gotcha 2 — H2 In-Memory DB Violates 12-Factor X (Dev/Prod Parity):**  
> Testing `order-service` JPA queries against H2 in CI passes locally, then blows up in Prod on PostgreSQL 16 (`JSONB`, `FOR UPDATE SKIP LOCKED`, sequence semantics, SQL dialect quirks). Use **Testcontainers** with the exact `postgres:16-alpine` image in CI.

> **⚠️ Gotcha 3 — Running Destructive DB Migrations Coupled to App Startup:**  
> An `ALTER TABLE orders ADD COLUMN ... DEFAULT ...` or `DROP COLUMN` inside `spring.flyway` blocks Pod startup, breaks `v1` pods mid-rolling-update, and makes rollback impossible. Always run migrations as a **pre-deploy step** (`Job`) using **Expand-and-Contract**.

> **⚠️ Gotcha 4 — Sticky Sessions Break Rolling Updates & Autoscaling:**  
> Storing shopping cart state in JVM `HttpSession` (violating 12-Factor VI) forces you into ALB sticky sessions, causing uneven Pod load and lost user carts whenever K8s replaces a Pod. Store session/cart state in **ElastiCache Redis**.

---

## 6. 🎯 Interview Tips (14 YoE Framing)

> **🎯 Interview Tip — Explaining CI/CD Immutability:**  
> *"We enforce strict build-once-deploy-many: CI compiles `order-service`, runs Testcontainers integration tests and Trivy CVE scans, and pushes one OCI image signed by Git SHA. Staging and Prod pull the exact same image digest—only `ConfigMap` and Secrets Manager bindings differ."*

> **🎯 Interview Tip — Handling the Database Rollback Question:**  
> *"I always remind teams that rolling back a K8s `Deployment` takes 30 seconds, while rolling back a destructive `DROP COLUMN` takes a database restore. We enforce Expand-and-Contract in Flyway—adding nullable columns and dual-writing first—so `v1` and `v2` remain N-1 compatible throughout the rollback window."*

> **🎯 Interview Tip — Choosing Between Blue-Green, Canary & Shadow:**  
> *"For our Cloud Foundry-to-EKS migration of `payment-service`, we used Shadow traffic on read/idempotent validation paths to prove parity without user risk, then used Canary (1% → 10% → 50% → 100%) gated on Prometheus checkout error-rate and p99 SLOs so a bad build auto-reverts before affecting the wider customer base."*
