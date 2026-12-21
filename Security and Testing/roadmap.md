# Security & Testing — Topic Roadmap

> **Folder:** `Security and Testing/`  
> **Tracker IDs:** `ST-01` through `ST-03`  
> **Note on `S-05` Overlap:** Spring Security 6 filter chain internals (`DelegatingFilterProxy`, `SecurityFilterChain`, `AuthorizationManager`, `JwtDecoder`, CORS/CSRF) are already covered in [`Spring/Spring Security/roadmap.md`](../Spring/Spring%20Security/roadmap.md) (`S-05`). **`ST-01` focuses on cross-cutting API & application security architecture** across distributed services (OAuth 2.1 flows, OIDC, JWT signing & JWKS rotation, TLS 1.3 / mTLS, OWASP API Security Top 10 (2023), and Secrets Management).  
> **Target Depth:** Senior / Staff / Principal Backend Engineer (14 YoE) — designing defense-in-depth API security architectures and pragmatic, high-signal testing pyramids (unit, Spring slices, Testcontainers, consumer-driven contracts, and load testing) for production Java/Spring microservices.

---

## 1. Pinned Versions & Reference Stack

All security specifications, code examples, test slices, contract tests, and load scripts in this topic target:

| Component | Pinned Version | Notes |
|-----------|---------------|-------|
| **Java / Spring Boot** | Java 21 (LTS) · Spring Boot 3.4.x | Modern records, `RestClient`, Spring Boot Test (`@SpringBootTest`, `@ServiceConnection`) |
| **Auth & Identity** | OAuth 2.1 · OpenID Connect (OIDC) 1.0 | Authorization Code + PKCE (implicit/password grants removed), Client Credentials, Token Exchange, JWT (`RS256` / `ES256`), JWKS rotation |
| **Transport & API Security** | TLS 1.3 · mTLS · OWASP API Security Top 10 (2023) | 1-RTT TLS 1.3 handshake, X.509 client cert identity, BOLA/BOPLA/SSRF/rate-limiting, Secrets Manager / Vault / KMS |
| **Unit & Slice Testing** | JUnit 5.11 · Mockito 5.x · AssertJ | `@WebMvcTest`, `@DataJpaTest`, `MockMvc` / `RestClient` (`MockRestServiceServer`), `@MockitoBean` (Boot 3.4 replacement for `@MockBean`) |
| **Integration Testing** | Testcontainers 1.20.x | Real PostgreSQL 16, Kafka, Redis, WireMock/LocalStack via `@Testcontainers` + `@ServiceConnection` (never H2 for Prod parity) |
| **Contract & Load Testing** | Pact 4.6.x · k6 (or Apache JMeter) | Consumer-Driven Contract Testing (CDCT) + Pact Broker; load/stress/soak/spike testing & p95/p99 latency SLO validation |

---

## 2. Locked Scope

### 🔴 Must-Know (In Scope — Core)
- **ST-01 — Cross-Cutting API & Application Security:**
  - **OAuth 2.1 & OIDC:** Why OAuth 2.1 drops Implicit and Resource Owner Password grants; Authorization Code + **PKCE** (SPA/Mobile + BFF pattern), **Client Credentials** (`order-service` → `payment-service`), OIDC (`id_token` vs `access_token` vs `refresh_token`, token rotation & reuse detection).
  - **JWT Architecture & Pitfalls:** Asymmetric (`RS256` / `ES256`) vs symmetric (`HS256`) signing, `kid` + JWKS endpoint caching & zero-downtime key rotation, stateless revocation dilemma (short-lived access tokens + refresh rotation + Redis/denylist / opaque introspection trade-offs), `alg: none` & audience (`aud`) / issuer (`iss`) confusion traps.
  - **Transport & Service-to-Service Security:** **TLS 1.3** handshake efficiency & forward secrecy, **mTLS** (two-way X.509 auth at Ingress / Service Mesh / internal APIs, cert rotation via cert-manager/SPIFFE).
  - **OWASP API Security Top 10 (2023):** High-impact backend risks — **API1 BOLA** (Broken Object Level Authorization), **API2 Broken Authentication**, **API3 BOPLA** (Broken Object Property Level Authorization / mass assignment via Entity binding), **API4 Unrestricted Resource Consumption** (rate limits, payload/pagination caps), **API5 BFLA**, **API7 SSRF** (validating webhook/callback URLs), **API8 Security Misconfiguration**.
  - **Secrets Management:** Envelope encryption (KMS DEK/KEK), AWS Secrets Manager / HashiCorp Vault dynamic DB credentials, zero-downtime rotation, and preventing secret leaks in Git/logs/heap dumps.
- **ST-02 — Backend Testing Strategy:**
  - **Testing Pyramid vs. Testing Trophy:** Balancing fast unit tests, focused Spring slices, real-dependency Testcontainers integration tests, and minimal E2E smoke tests.
  - **JUnit 5.11 & Mockito 5:** Lifecycle, `@ParameterizedTest`, `@Nested`, strict stubbing, `@MockitoBean` (Boot 3.4) vs Spring context caching pitfalls (`@DirtiesContext` cost).
  - **Spring Boot 3.4 Test Slices:** `@WebMvcTest` (MVC + validation + security filters + `ProblemDetail`), `@DataJpaTest` (query/mapping verification), `@JsonTest`, `@RestClientTest`, and `Awaitility` for async Kafka/SQS assertions.
  - **Testcontainers 1.20:** `@ServiceConnection` with PostgreSQL 16 & Kafka, singleton container pattern for CI speed, WireMock for external PSP stubs, why **H2 in-memory DB hides production bugs** (`JSONB`, `SKIP LOCKED`, Flyway SQL).

### 🟡 Good-to-Have (Focused, High-Signal Coverage)
- **ST-03 — Contract Testing & Performance / Load Testing:**
  - **Consumer-Driven Contract Testing (Pact 4.6):** Solving slow/flaky distributed E2E environments; Consumer test → Pact JSON contract → Pact Broker → Provider verification (`can-i-deploy` gate in CI), HTTP vs Async Message Pact (Kafka/SQS events), plus OpenAPI schema validation trade-offs.
  - **Performance & Load Testing (k6 / JMeter):** Load vs Stress vs Spike vs Soak testing, modeling realistic user journeys (think time, ramp-up, data parameterization), reading **p50/p95/p99 latency** without **Coordinated Omission**, identifying bottlenecks (HikariCP exhaustion, GC pauses, DB locks, thread starvation), and Shift-Left SLO thresholds in CI.

### ⛔ Explicitly Out of Scope
- Spring Security 6 filter-chain class hierarchy (`FilterChainProxy`, `ProviderManager`, `SecurityFilterChain` DSL) *(already covered in `Spring/Spring Security/` — `S-05`)*
- Deep cryptographic math (elliptic curve arithmetic, RSA modular exponentiation, cipher suite byte layouts)
- Frontend XSS/DOM sanitization deep dives or Selenium/Playwright browser E2E UI test authoring
- Penetration testing tool tutorials (Burp Suite, Metasploit, Nmap CLI flags)

---

## 3. Shared Domain Model

Every security architecture diagram, OWASP mitigation, JUnit/Testcontainers test, Pact contract, and k6 load script in `Security and Testing/notes/` uses the **E-Commerce Checkout API** (`order-service`, `payment-service`, and `inventory-service`):

```text
  Web/Mobile Client ──(TLS 1.3 + OAuth 2.1 PKCE JWT)──► API Gateway / BFF
                                                               │
                                               (JWT validated + Rate Limited)
                                                               │
                                                               ▼
  ┌──────────────────────────┐    mTLS + Client Creds JWT   ┌──────────────────────────┐
  │      order-service       ├─────────────────────────────►│     payment-service      │
  │  (Java 21 / Boot 3.4)    │                              │  (Java 21 / Boot 3.4)    │
  │  • POST /api/v1/orders   │                              │  • POST /api/v1/charges  │
  │  • GET  /api/v1/orders/  │                              │  • External PSP Webhook  │
  │         {orderId} (BOLA) │                              │    (HMAC + SSRF Guard)   │
  └──────┬─────────────┬─────┘                              └──────┬─────────────┬─────┘
         │             │                                           │             │
         ▼             ▼                                           ▼             ▼
  [ PostgreSQL 16 ]  [ Kafka: order.events ]               [ Secrets Mgr ] [ External PSP ]
  (Testcontainers)   (Async Message Pact)                  (KMS Rotation)  (WireMock Stub)
         │             │
         │             └──────► ┌──────────────────────────┐
         │                      │    inventory-service     │
         └─(HTTP/Pact Contract)─┤  • POST /reservations    │
                                └──────────────────────────┘
```

**Why this domain works well:**
- **Security (`ST-01`):** `GET /orders/{orderId}` exercises **BOLA** & JWT `sub` ownership; `POST /orders` DTOs vs Entities illustrate **BOPLA**; `order-service` → `payment-service` demonstrates **mTLS + Client Credentials / Token Exchange**; PSP webhooks cover **HMAC verification + SSRF defense**; DB/PSP keys cover **Secrets Manager + rotation**.
- **Testing (`ST-02`, `ST-03`):** `order-service` gives crisp examples for `@WebMvcTest` (validation + auth), `@DataJpaTest` / **Testcontainers 1.20** (PostgreSQL 16 + Kafka + `Awaitility`), **Pact 4.6** HTTP contracts (`order-service` ↔ `inventory-service`) and Async Message Pacts (`OrderCreatedEvent`), and **k6** checkout load/soak tests.

---

## 4. Planned Note List (Ordered by Learning Dependency)

| # | Tracker ID | File | Concept Cluster | Prerequisites | Priority | Status |
|---|------------|------|----------------|---------------|----------|--------|
| 01 | `ST-01` | `notes/01-api-and-application-security.md` | OAuth 2.1 Flows & PKCE, OIDC, JWT Signing/JWKS/Revocation, TLS 1.3 & mTLS, OWASP API Top 10 (2023), Secrets Management & Rotation | `S-05` *(recommended)* | 🔴 Must-Know | Not Started |
| 02 | `ST-02` | `notes/02-backend-testing-strategy.md` | Testing Pyramid vs Trophy, JUnit 5.11 & Mockito 5, Spring Boot 3.4 Test Slices (`@WebMvcTest`, `@DataJpaTest`, `@MockitoBean`), Context Caching, Testcontainers 1.20 + `Awaitility` | None | 🔴 Must-Know | Not Started |
| 03 | `ST-03` | `notes/03-contract-and-performance-testing.md` | Consumer-Driven Contract Testing (Pact 4.6 HTTP & Async Message, Pact Broker, `can-i-deploy`), Performance & Load Testing (k6/JMeter, Load/Stress/Spike/Soak, Coordinated Omission, Bottleneck Analysis) | `02` | 🟡 Good-to-Have | Not Started |
| 04 | `ST-01`–`ST-03` | `notes/04-patterns-and-interview-qa.md` | Cross-Cutting Security & Testing Decision Cheatsheet, Production Security/Testing Incident Playbooks & 14 YoE Interview Q&A | `01`–`03` | 🔴 Must-Know | Not Started |
