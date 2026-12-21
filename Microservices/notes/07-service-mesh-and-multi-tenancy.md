# 07 — Service Mesh (Istio / Envoy) & Multi-Tenancy Concepts

> **Tracker ID:** `MS-07`  
> **Prerequisites:** `MS-06` (API Gateway, Discovery & Load Balancing)  
> **Priority:** 🟡 Good-to-Have *(Brief, high-signal Staff/Principal architecture coverage)*  
> **Pinned Stack:** Istio / Envoy Sidecar & Ambient Mesh · Kubernetes · Java 21 · Spring Boot 3.4.x · PostgreSQL

---

## 1. Concept / Mental Model

As microservices grow across polyglot teams (Java, Go, Python), implementing **mTLS certificate rotation, L7 retries, traffic shifting, and distributed telemetry headers** inside every application SDK becomes brittle and inconsistent. A **Service Mesh** extracts **east-west** (service-to-service) networking out of application code into an infrastructure proxy layer.

Separately, when your platform serves multiple enterprise customers (**B2B SaaS**), **Multi-Tenancy** decides how compute, data, and rate quotas are isolated across tenants so one noisy tenant cannot degrade or leak data to another.

```text
  API GATEWAY (North-South: External -> Cluster)      SERVICE MESH (East-West: Service <-> Service)
  ──────────────────────────────────────────────      ─────────────────────────────────────────────
  Client ──► [Gateway] ──► [Envoy Sidecar] ══mTLS══► [Envoy Sidecar] ──► [inventory-service]
                              ▲   ▲                     ▲
                              │   │ (localhost)         │ xDS config (mTLS certs, canary weights)
                              └───┴── [order-service]   └─────── [ Control Plane: istiod ]
```

> **Core Mental Model:** An **API Gateway** governs **North-South** business ingress; a **Service Mesh** governs **East-West** pod-to-pod security (mTLS), L7 observability, and traffic control. Don't adopt a Service Mesh until polyglot services, zero-trust mTLS compliance, or canary traffic management outweigh its operational and latency cost.

---

## 2. How It Works (Internals & Mechanics)

### 2.1 Service Mesh Architecture: Data Plane vs. Control Plane

- **Data Plane (Envoy Proxies):** Intercepts all inbound and outbound TCP/HTTP/gRPC traffic for each pod (traditionally via `iptables` / eBPF redirection into a sidecar container on `localhost`). Executes L7 routing, HTTP/2 connection pooling, mTLS encryption/verification, circuit breaking, and Prometheus/OTel metrics emission—zero Java code changes required.
- **Control Plane (`istiod`):** Never touches user request packets. Watches Kubernetes `Services`, `Endpoints`, `VirtualServices`, and `DestinationRules`, translates them into **Envoy xDS API** configs pushed over gRPC, and acts as a Certificate Authority (issuing short-lived X.509 **SPIFFE** identities like `spiffe://cluster.local/ns/prod/sa/order-service`).

### 2.2 Core Mesh Capabilities (What You Actually Use)

1. **Zero-Trust mTLS:** Every pod proves its cryptographic ServiceAccount identity before exchanging bytes, with automatic 24-hour cert rotation (`STRICT` mTLS mode blocks plaintext east-west calls).
2. **L7 Load Balancing for gRPC/HTTP2:** Envoy terminates and re-originates HTTP/2 per request across `inventory-service` endpoints (solving the `kube-proxy` L4 pinning problem from `MS-06`).
3. **Progressive Traffic Shifting:** Split 95% to `order-service:v1` and 5% to `order-service:v2` (Canary), route by header (`X-Beta-Tenant: acme`), or **traffic mirror (shadow)** live production reads to `v2` asynchronously without affecting caller latency.

### 2.3 Sidecar Mesh vs. Sidecarless (Ambient Mesh)

Traditional Istio injects an Envoy container into **every single pod**:
- **Sidecar Overhead:** With 1,000 pods, running 1,000 Envoy proxies consumes significant RAM/CPU, adds ~1–3ms per hop (2 extra proxy traversals + kernel iptables hops), and causes pod startup/shutdown race conditions (`order-service` starts before Envoy is ready, or Envoy kills network before Spring Boot drains).
- **Istio Ambient Mesh (Modern Evolution):** Splits L4 and L7 out of pods:
  - **ztunnel (Node-level DaemonSet):** Lightweight Rust proxy per Kubernetes node handling **mTLS, L4 telemetry, and SPIFFE identity** for all pods on that node.
  - **Waypoint Proxy (Shared Namespace L7 Envoy):** Deployed *only* for services that actually need L7 routing, canary splits, or L7 auth policies—eliminating per-pod sidecar bloat.

### 2.4 Multi-Tenancy Isolation Models (B2B Order Platform)

When `acme-corp` and `globex-inc` both use your Order Fulfillment Platform, pick the data/compute isolation tier based on **compliance, noisy-neighbor risk, and cost**:

```text
  1. SILO (Dedicated DB + Compute)    2. BRIDGE (Shared App, Schema/DB per Tenant)    3. POOL (Fully Shared + tenant_id)
  [Tenant A App] -> [Tenant A DB]     [Shared order-service]                           [Shared order-service]
  [Tenant B App] -> [Tenant B DB]        ├──► Schema: acme_orders                         └──► [Shared Orders DB]
                                         └──► Schema: globex_orders                            (WHERE tenant_id = ? + RLS)
```

**Noisy-Neighbor Mitigation (Essential in Pool & Bridge Models):**
- **Per-Tenant Rate Limiting & Quotas:** Enforce tenant-scoped token buckets at the API Gateway (`X-Tenant-Id` / JWT `tid` claim) so `globex` bulk imports cannot starve `acme` checkouts.
- **Tenant-Aware Bulkheads / Fair Queuing:** Separate Kafka partitions/queues or cap concurrent DB connections / in-flight requests per tenant (`maxConcurrentCallsPerTenant`).
- **Defense-in-Depth Data Isolation (PostgreSQL RLS):** Even if a developer forgets `WHERE tenant_id = :tid` in a JPA query, PostgreSQL **Row-Level Security (RLS)** enforced via `SET LOCAL app.current_tenant = 'acme'` guarantees zero cross-tenant data leakage.

---

## 3. Practical Code / Config Example (Order Fulfillment Domain)

### 3.1 Istio Canary Traffic Split + mTLS (`order-service`)

```yaml
# Strict mTLS across the prod namespace (zero plaintext east-west calls allowed)
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default-strict-mtls
  namespace: prod
spec:
  mtls:
    mode: STRICT
---
# Canary 90/10 split + header override for internal QA testing
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: order-service-vs
  namespace: prod
spec:
  hosts:
    - order-service
  http:
    - match:
        - headers:
            x-canary-opt-in:
              exact: "true"
      route:
        - destination:
            host: order-service
            subset: v2
    - route:
        - destination:
            host: order-service
            subset: v1
          weight: 90
        - destination:
            host: order-service
            subset: v2
          weight: 10
      timeout: 1.5s                     # Mesh-level timeout; DO NOT stack retries here if Resilience4j retries!
```

### 3.2 Pool Multi-Tenancy Safety: Tenant Context + PostgreSQL RLS in Spring Boot 3.4

```java
// 1. Hold current tenant safely (Java 21: clear in finally, or use ScopedValue for Virtual Threads)
public final class TenantContext {
    private static final ThreadLocal<String> CURRENT_TENANT = new ThreadLocal<>();

    public static void set(String tenantId) { CURRENT_TENANT.set(tenantId); }
    public static String get() { return CURRENT_TENANT.get(); }
    public static void clear() { CURRENT_TENANT.remove(); }
}

// 2. Bind tenant to PostgreSQL transaction session for Row-Level Security (Defense in Depth)
@Aspect
@Component
public class TenantRlsAspect {

    private final EntityManager entityManager;

    public TenantRlsAspect(EntityManager entityManager) {
        this.entityManager = entityManager;
    }

    @Before("@annotation(org.springframework.transaction.annotation.Transactional)")
    public void applyTenantToDbSession() {
        String tenantId = TenantContext.get();
        if (tenantId == null || tenantId.isBlank()) {
            throw new IllegalStateException("Missing tenant context for transactional DB access");
        }
        // SET LOCAL scopes the variable strictly to the current PostgreSQL transaction (safe with HikariCP pooling!)
        entityManager.createNativeQuery("SELECT set_config('app.current_tenant', :tid, true)")
                .setParameter("tid", tenantId)
                .getSingleResult();
    }
}
```

```sql
-- PostgreSQL RLS policy on pooled orders table: guarantees tenant A can NEVER read/write tenant B rows
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation_policy ON orders
    USING (tenant_id = current_setting('app.current_tenant', true))
    WITH CHECK (tenant_id = current_setting('app.current_tenant', true));
```

---

## 4. Trade-offs & Comparisons

### 4.1 Resilience/Routing in App Library (Resilience4j) vs. Service Mesh (Envoy)

| Dimension | App Library (Resilience4j + Spring Cloud) | Service Mesh (Istio / Envoy) |
|-----------|-------------------------------------------|------------------------------|
| **Language Support** | JVM-only (re-implement in Go/Python/Node) | **Polyglot** — works transparently across all runtimes |
| **Domain Awareness** | **High** — understands business exceptions (`InsufficientStock` vs `500`), custom fallbacks | **Low** — sees only HTTP status codes / gRPC codes; no business fallback payloads |
| **mTLS & Canary Splits** | Manual keystore rotation; coarse LB | **Automatic** SPIFFE mTLS + fine-grained percentage/header routing |
| **Operational Complexity** | Low (in-process library) | High (control plane upgrades, proxy debugging, RAM/latency tax) |
| **Best Practice** | Use **Mesh** for mTLS, L7 gRPC LB, canary routing, telemetry; use **App (Resilience4j)** for business fallbacks, bulkheads, and semantic retries |

### 4.2 Multi-Tenancy Isolation Models

| Model | Isolation & Compliance | Cost Efficiency | Schema Migration Complexity | Best Fit |
|-------|------------------------|-----------------|-----------------------------|----------|
| **Silo** (DB + compute per tenant) | Highest (HIPAA/FedRAMP, physical blast-radius isolation) | Lowest (idle capacity per tenant) | High (orchestrate Flyway across $N$ DBs) | Enterprise / regulated whale tenants |
| **Bridge** (Shared app, DB or Schema per tenant) | High data isolation, shared compute | Medium (connection pool limits across schemas!) | Medium-High ($N$ schemas to migrate) | Mid-market B2B SaaS (10s–100s tenants) |
| **Pool** (Shared app + shared DB + `tenant_id` + RLS) | Logical isolation (relies on RLS/app discipline) | **Highest** (scales to 10,000s tenants) | **Lowest** (single DB migration) | High-volume self-serve SaaS |

---

## 5. ⚠️ Gotchas

1. **Double Retries & Timeout Mismatch (Mesh + App Layer):** If Resilience4j retries 3 times *and* Istio `VirtualService` retries 3 times, one network glitch produces $3 \times 3 = 9\times$ amplification! **Pick one layer for retries** (typically app layer for idempotency-aware `POST` retries, or mesh only for safe `GET`/idempotent calls—never both). Also ensure mesh `timeout` >= app `readTimeout`.
2. **ThreadLocal Tenant Leak & Async Propagation Bug:** Failing to call `TenantContext.clear()` in a servlet `finally` block leaks Tenant A's identity to Tenant B on reused Tomcat threads. Worse, `@Async`, `CompletableFuture`, and **Kafka consumers** run on different threads—you **must** propagate `tenantId` in HTTP headers, TaskDecorators, and Kafka message headers (`X-Tenant-Id`), and validate it before opening any DB session.
3. **Distributed Tracing Header Drop:** Envoy creates and correlates trace spans (`traceparent` / `b3`), **only if your Java service forwards incoming trace headers on every outbound call**. Micrometer Tracing + `RestClient` does this automatically, but raw `HttpClient` or async Kafka producers without context propagation break the trace tree.
4. **HikariCP Connection Explosion in Bridge Multi-Tenancy:** Giving 500 tenants their own `DataSource` / HikariCP pool of 20 connections = 10,000 idle DB connections, crashing PostgreSQL. In Bridge mode, share one `DataSource` pool and switch `SET LOCAL` / schema per transaction—or cap tenants per shard.
5. **PostgreSQL `SET` vs. `SET LOCAL` with Connection Pooling:** Using session-level `SET app.current_tenant = 'acme'` leaves the tenant active when HikariCP returns the connection to the pool. Always use `set_config(..., true)` (`SET LOCAL`) inside an active transaction, and make sure the table owner / migration role isn't bypassing RLS (`FORCE ROW LEVEL SECURITY` if app role owns tables).

---

## 6. 🎯 Interview Tips

- **Pragmatic Service Mesh stance (14 YoE maturity):** *"I don't deploy Istio on day one for a 5-service Java platform—the control plane complexity and sidecar resource overhead aren't justified. I bring in a Service Mesh when we hit compliance-mandated mTLS across polyglot services, L7 gRPC load balancing, or progressive canary delivery. And today I'd evaluate Ambient Mode over per-pod sidecars to cut memory and hop latency."*
- **Explain the division of labor clearly:** *"Keep business-semantic resilience—like ignoring `4xx` domain exceptions or returning a cached fallback—in Resilience4j, and let the mesh handle transport mTLS, L7 gRPC balancing, and traffic splitting. Never enable automatic retries in both places."*
- **Multi-Tenancy security punchline:** *"In a Pooled SaaS DB, app-level `WHERE tenant_id = ?` filters are one developer mistake away from a data breach. Combining Spring tenant context propagation with PostgreSQL Row-Level Security (`SET LOCAL`) and tenant-keyed gateway rate limits solves both data isolation and noisy-neighbor blast radius."*
