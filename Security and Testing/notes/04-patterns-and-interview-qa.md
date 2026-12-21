# 04 — Security & Testing Patterns Cheatsheet, Incident Playbooks & Interview Q&A

> **Tracker ID:** `ST-01`–`ST-03` *(Closing Synthesis)*  
> **Prerequisites:** `01` through `03` *(and `S-05` for Spring Security 6 filter chain internals)*  
> **Pinned Stack:** Java 21 · Spring Boot 3.4.x · OAuth 2.1 · OIDC 1.0 · JWT (`ES256`/`RS256`) · TLS 1.3 · mTLS · OWASP API Top 10 (2023) · JUnit 5.11 · Mockito 5 · Testcontainers 1.20 (`@ServiceConnection`, PostgreSQL 16, Kafka) · Pact 4.6 · k6

---

## 1. Concept / Mental Model

At a Senior / Staff / Principal backend interview (14 YoE), Security and Testing are tested together because both answer the same architectural question: **how do you ship changes fast with high confidence and minimal blast radius?**

```text
  SECURITY DEFENSE-IN-DEPTH                    CONFIDENCE & RELEASE PIPELINE
  ─────────────────────────                    ─────────────────────────────
  Client ──(TLS 1.3 + OAuth 2.1 PKCE)          PR: Unit (<5ms) + Slices (@WebMvcTest/@DataJpaTest)
    │                                              │
    ▼                                              ▼
  BFF / API Gateway (HttpOnly Cookie,          PR/Merge: Singleton Testcontainers 1.20
    │  Rate Limit, Phantom Token)                (Real PostgreSQL 16 + Kafka + WireMock + Awaitility)
    │                                              │
    ▼                                              ▼
  order-service ──(mTLS + Client Creds)        Pact Broker: Consumer/Provider Contract Check
    │  • BOLA (findByIdAndCustomerId)            (`pact-broker can-i-deploy --to-environment prod`)
    │  • BOPLA (Immutable record DTOs)             │
    │  • Vault/Secrets Mgr (No static keys)        ▼
    ▼                                          Staging: k6 Open-Model Load Test (ramping-arrival-rate)
  payment-service (SSRF IP guard + HMAC)         (Gates p95/p99 SLOs without Coordinated Omission)
```

---

## 2. Master Security & Testing Decision Cheatsheet

| Decision Area | Option A | Choose A When... | Option B | Choose B When... |
|---------------|----------|------------------|----------|------------------|
| **SPA Token Storage** (`ST-01`) | **BFF + `HttpOnly` Cookie** | Browser SPAs where XSS token theft (`localStorage`) is unacceptable *(default recommendation)* | **Public Client + PKCE in Memory** | Pure static SPA with zero backend proxy, paired with short TTL + rotating refresh tokens |
| **Token Format & Revocation** (`ST-01`) | **Short-lived `ES256` JWT (5m) + Refresh Rotation** | High-RPS internal microservices needing stateless verification | **Phantom Token (Opaque Edge → Internal JWT)** | Financial/compliance APIs requiring instant session kill without exposing claims to browsers |
| **Service-to-Service Auth** (`ST-01`) | **mTLS (Mesh / SSL Bundles)** | Workload-to-workload transport identity (`order-service` → `payment-service`) | **OAuth2 Client Creds / RFC 8693 Token Exchange** | Fine-grained scope checks (`payments:charge`) or propagating end-user `sub` + actor claims |
| **JWT Signing Algorithm** (`ST-01`) | **`ES256` / `RS256` (Asymmetric + JWKS)** | Multiple verifier microservices (`order-service`, `inventory-service`) | **`HS256` (Symmetric)** | Single-service monolith only — never share signing secrets across services |
| **Test Layer Selection** (`ST-02`) | **Pure Unit + `@WebMvcTest` / `@DataJpaTest`** | Domain math, Bean Validation, Security 401/403, custom SQL queries | **`@SpringBootTest` + Singleton Testcontainers** | Full checkout flow: HTTP → `@Transactional` → PostgreSQL 16 → Kafka + `Awaitility` |
| **DB Test Engine** (`ST-02`) | **Testcontainers PostgreSQL 16 (`@ServiceConnection`)** | Production uses PostgreSQL (`JSONB`, `SKIP LOCKED`, Flyway parity) | **H2 In-Memory** | Legacy toy demos only — creates false green tests for Postgres workloads |
| **Cross-Service Compatibility** (`ST-03`) | **Pact 4.6 CDCT + `can-i-deploy`** | Polyglot / independently deployed microservices (HTTP + Kafka Message Pact) | **Shared E2E Staging Cluster** | Final post-deploy smoke test of a single golden path — never as a PR gate |
| **Load Testing Arrival Model** (`ST-03`) | **Open Model (`ramping-arrival-rate` in k6)** | Measuring real `p95`/`p99` tail latency under stalls (avoids Coordinated Omission) | **Closed Model (Fixed VUs)** | Modeling strictly bounded internal worker pools (e.g., fixed batch consumers) |

---

## 3. Production Security & Testing Incident Playbooks

| Production / CI Symptom | Root Cause (Internals) | Immediate Mitigation & Permanent Fix |
|-------------------------|------------------------|--------------------------------------|
| **1. Customer reports seeing another user's order receipt by changing `/api/v1/orders/{id}`** | **API1 BOLA (Broken Object Level Authorization):** Controller checked valid JWT via Spring Security, then called `orderRepository.findById(orderId)` without checking `order.customerId == jwt.sub`. | Patch query to `findByIdAndCustomerId(orderId, jwt.getSubject())`, return `404` consistently on miss to block enumeration, and add `@WebMvcTest` BOLA regression tests. |
| **2. All microservices reject valid tokens with `401 Unauthorized` right after IdP key rotation** | **Missing JWKS Pre-Warming or Rate-Limited Unknown-`kid` Fetch:** IdP switched immediately to signing with `kid="k2"` before resource servers refreshed their 15-minute JWKS cache (or threw away `k1` while in-flight tokens existed). | Follow 3-phase JWKS rotation: publish `[k1, k2]` for ≥ 15 min before signing with `k2`, keep `[k1, k2]` for ≥ max access token TTL, and refresh JWKS on unknown `kid` with a 30s rate limit. |
| **3. Attacker extracts AWS IAM credentials via `payment-service` webhook test feature** | **API7 SSRF + IMDSv1:** Webhook validator only checked URL strings; attacker supplied a domain resolving to `169.254.169.254` (or used an HTTP `302` redirect) to hit AWS EC2 metadata. | Require **IMDSv2** (session token PUT header), disable redirects (`Redirect.NEVER`), and enforce IP-cidr validation (`!isSiteLocalAddress()`, `!isLinkLocalAddress()`) inside the HTTP client's socket/DNS resolver. |
| **4. CI integration suite explodes from 45s to 12 minutes and OOMs GitHub runners** | **Spring TestContext Cache Thrashing:** Different test classes used unique `@MockitoBean` combinations, `@TestPropertySource`, or `@DirtiesContext`, forcing Spring to boot 15 separate `ApplicationContext`s + HikariCP pools + Testcontainers. | Standardize one `AbstractIntegrationTest` with static singleton `PostgreSQLContainer` + `KafkaContainer` (`@ServiceConnection`), stub external PSPs via **WireMock** (not `@MockitoBean`), and ban `@DirtiesContext`. |
| **5. Checkout passes every unit/H2 test, then crashes in production on day 1 with `PSQLException` & `LazyInitializationException`** | **H2 False Parity + `@Transactional` Test Masking:** H2 masked PostgreSQL `JSONB` / `FOR UPDATE SKIP LOCKED` syntax errors, while `@Transactional` on the `@SpringBootTest` kept the Hibernate Session open during assertions. | Replace H2 with Testcontainers PostgreSQL 16; remove `@Transactional` from integration test classes and clean state explicitly in `@BeforeEach`. |
| **6. Checkout passes 300 RPS load test at `p99 = 80ms`, then collapses during Black Friday GC/DB blip** | **Coordinated Omission in Closed-Loop VU Test:** Fixed 50-VU test paused sending requests whenever the server stalled for 3 seconds, hiding queue buildup and HikariCP exhaustion. | Switch k6 to `ramping-arrival-rate` (open model), calibrate HikariCP + Tomcat threads via Little's Law ($L = \lambda W$), and enforce timeouts + Resilience4j bulkheads. |
| **7. `inventory-service` renames a JSON field in a Kafka event, silently breaking `order-service` consumers in prod** | **No Schema / Contract Gate:** Unit tests in both repos passed against hand-written mock JSON fixtures that drifted apart. | Adopt **Pact 4.6 Async Message Pact** (or Schema Registry backward-compatibility rules) and gate CI deploys with `pact-broker can-i-deploy`. |

---

## 4. Senior / Staff Interview Q&A (`ST-01` – `ST-03`)

### Q1 (`ST-01`): "Walk me through how an SPA authenticates users and calls `order-service` → `payment-service` securely in modern OAuth 2.1."
- **Strong Answer:** We drop legacy Implicit and Password grants. The browser authenticates via **Authorization Code + PKCE** terminated at a **BFF (Backend for Frontend)** or API Gateway, so access/refresh tokens never touch `localStorage` and instead stay server-side behind an `HttpOnly; Secure; SameSite=Lax` cookie. The BFF forwards a short-lived (5-minute) **`ES256` JWT** (`access_token`, never `id_token`) to `order-service`, which validates `iss`, `aud` (`api://order-service`), `exp`, and signature via cached JWKS. Between `order-service` and `payment-service`, we layer **mTLS** (via Service Mesh or Spring Boot 3.4 SSL Bundles) for workload identity alongside **OAuth2 Client Credentials** (or **RFC 8693 Token Exchange** when propagating end-user `sub`) for fine-grained scope authorization.

### Q2 (`ST-01`): "If JWTs are stateless, how do you handle immediate logout or compromised token revocation?"
- **Strong Answer:** Pure stateless JWTs cannot be revoked before `exp`, so you combine two levers based on risk tolerance:
  1. **Default:** Keep access tokens very short-lived (5 minutes) and store **rotating refresh tokens** statefully at the IdP with reuse detection—revoking the session kills refresh immediately, bounding exposure to ≤ 5 minutes.
  2. **Immediate Kill-Switch (Fintech/High-Risk):** Either use the **Phantom Token pattern** (opaque token at the edge gateway swapped for an internal JWT via cached Redis/IdP introspection) or check a fast **Redis `jti` / `revokedBefore` denylist** with `TTL = remaining exp`.

### Q3 (`ST-01`): "Why do OWASP API1 (BOLA) and API3 (BOPLA) keep causing breaches even when teams use Spring Security?"
- **Strong Answer:** Spring Security's filter chain answers *authentication* ("is this a valid JWT?") and coarse *function authorization* (`ROLE_USER`), not *object ownership* or *field binding*. **BOLA** happens when `GET /orders/{id}` loads by `id` without filtering `customerId = jwt.getSubject()`. **BOPLA (Mass Assignment)** happens when controllers bind JSON directly into JPA `@Entity` classes, letting attackers inject `status=PAID` or `discountPct=100`. The fix is structural: enforce ownership in repository queries (`findByIdAndCustomerId`), return `404` on misses, and bind every endpoint to dedicated immutable Java `record` DTOs.

### Q4 (`ST-02`): "How do you design a Spring Boot 3.4 testing strategy that gives high production confidence without a 20-minute CI pipeline?"
- **Strong Answer:** Follow the **Testing Trophy** with strict **Spring Context caching discipline**:
  - **Pure Unit Tests** (no Spring, no mocks) for pricing, state transitions, and domain invariants (< 5 ms).
  - **Test Slices** (`@WebMvcTest` for HTTP/validation/`ProblemDetail`/401/403 rules, `@DataJpaTest` against real Postgres for custom queries) where fast permutations matter.
  - **Singleton Testcontainers 1.20 (`@ServiceConnection`)** base class booting **one** `ApplicationContext` + **one** PostgreSQL 16 + **one** Kafka container for the whole suite, using **WireMock** for external PSPs instead of per-class `@MockitoBean` (which fractures the context cache) and **`Awaitility`** instead of `Thread.sleep` for async Kafka assertions.

### Q5 (`ST-03`): "How do you prevent breaking API or Kafka event changes across 15 microservices without a brittle shared staging E2E environment?"
- **Strong Answer:** Replace cross-team E2E gates with **Consumer-Driven Contract Testing (Pact 4.6)** for both HTTP and async Kafka messages (`Message Pact`). Consumers (`order-service`) publish their minimal field expectations to the **Pact Broker**; providers (`inventory-service`) verify those pacts against real provider controllers/serializers in their own CI pipeline; and every deploy runs `pact-broker can-i-deploy --to-environment prod` to confirm compatibility against what is *actually running* in production before shifting traffic.

### Q6 (`ST-03`): "Your load test shows `p99 = 120ms`, yet users see 8-second timeouts under brief DB stalls. What went wrong in your load test?"
- **Strong Answer:** Almost certainly **Coordinated Omission** from a closed-loop Virtual User test: when the server stalled, VUs waited for responses before sending the next request, masking the queue buildup that real traffic produces. Fix it by switching to an **open arrival-rate model** (k6 `ramping-arrival-rate`) at target RPS, and apply **Little's Law** ($L = \lambda W$) to correlate arrival rate and latency spikes against `hikaricp.connections.pending`, PostgreSQL lock waits (`pg_stat_activity`), and JVM GC pause metrics (`jvm.gc.pause`).

---

## 5. ⚠️ Cross-Cutting Anti-Patterns & Gotchas

1. **Accepting `id_token` as API Bearer Auth or Skipping `aud` Validation:** Lets tokens minted for another client/service bypass authorization boundaries.
2. **Storing JWTs in `localStorage` or Secrets in ConfigMaps/Logs:** One XSS payload or debug log dump compromises all active user sessions or PSP credentials.
3. **Testing PostgreSQL Apps Against H2 & Using `@Transactional` on `@SpringBootTest`:** Masks SQL dialect failures, `SKIP LOCKED` bugs, and `LazyInitializationException` until production.
4. **Breaking Spring TestContext Caching with Scattered `@MockitoBean` / `@DirtiesContext`:** Turns a 45-second Testcontainers suite into a 15-minute CI bottleneck.
5. **Closed-Loop VU Load Tests With Hardcoded Payloads:** Hides GC/DB stalls via Coordinated Omission and tests Redis/idempotency cache hits instead of real write contention.

---

## 6. 🎯 Closing Interview Framing Tips (14 YoE Senior / Staff Positioning)

- **Security = Structural Defaults, Not Heroics:** Show that you eliminate entire vulnerability classes by architecture—BFF `HttpOnly` cookies (kills token XSS), Java `record` DTOs (kills BOPLA), tenant/user-scoped repository methods (kills BOLA), IMDSv2 + socket-level IP guards (kills SSRF), and dynamic/rotated secrets via IAM/Vault (kills static key leaks).
- **Testing = Confidence per CI Second:** Frame testing decisions around **context reuse, production parity, and independent deployability**—Testcontainers `@ServiceConnection` over H2, `Awaitility` over `Thread.sleep`, Pact `can-i-deploy` over shared staging bottlenecks, and open-model k6 arrival rates over naive VU loops.
