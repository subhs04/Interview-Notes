# 01 — API & Application Security (OAuth 2.1, OIDC, JWT, mTLS, OWASP & Secrets)

> **Tracker ID:** `ST-01`  
> **Prerequisites:** `S-05` *(Spring Security 6 filter chain internals — recommended, not duplicated here)*  
> **Pinned Stack:** OAuth 2.1 · OIDC 1.0 · JWT (`RS256`/`ES256`) · TLS 1.3 · mTLS · OWASP API Top 10 (2023) · Java 21 · Spring Boot 3.4.x · AWS Secrets Manager / HashiCorp Vault

---

## 1. Concept / Mental Model

In a distributed microservices backend, security is no longer a perimeter wall around a monolith—it is **zero-trust defense in depth** across every hop:

1. **Identity & Delegation (OAuth 2.1 + OIDC):** *Who* is the user (AuthN), *what* client app is acting on their behalf, and *which* scopes/permissions are delegated?
2. **Cryptographic Verification (JWT + JWKS):** How does `order-service` verify a token statelessly at 10k RPS without calling the Identity Provider (IdP) on every request—and what happens when a token must be revoked immediately?
3. **Transport & Workload Identity (TLS 1.3 + mTLS):** How do `order-service` and `payment-service` prove *service identity* on the wire and prevent lateral movement if one pod is compromised?
4. **Application-Layer Authorization & Hardening (OWASP API Top 10):** Even with a valid JWT and mTLS, can User A read User B's order (`BOLA`), set `status=PAID` (`BOPLA`), force `payment-service` to call `169.254.169.254` (`SSRF`), or exhaust DB connections (`API4`)?
5. **Zero Static Credentials (Secrets Management):** How do services obtain DB passwords and PSP API keys at runtime with automatic rotation and zero secrets in Git, env vars, or logs?

> **Core Mental Model:** **Authentication proves identity; Authorization checks ownership and capability at the exact resource.** A valid JWT only tells you *who* the caller is—never trust it to imply they own `/api/v1/orders/{orderId}` or are allowed to pass arbitrary fields in a request body.

---

## 2. How It Works (Internals & Architecture)

### 2.1 End-to-End Security Topology (Shared Checkout Domain)

```text
  Web/Mobile Client ──(TLS 1.3 + OAuth 2.1 Auth Code + PKCE)──► API Gateway / BFF
                                                                     │
                                            (JWT Validated + Rate Limited + Edge WAF)
                                                                     │
                                                                     ▼
  ┌───────────────────────────┐   mTLS (X.509) + Client Creds   ┌───────────────────────────┐
  │       order-service       ├────────────────────────────────►│      payment-service      │
  │  • GET /orders/{id} (BOLA)│   (or Token Exchange RFC 8693)  │  • POST /api/v1/charges   │
  │  • POST /orders (DTOs)    │                                 │  • Webhook / SSRF Guard   │
  └──────┬─────────────┬──────┘                                 └──────┬─────────────┬──────┘
         │             │                                               │             │
         ▼             ▼                                               ▼             ▼
  [PostgreSQL 16] [IdP JWKS]                                    [Secrets Mgr /  [External PSP]
  (Vault DynCred) (Cached kid)                                   KMS Envelope]  (HMAC-SHA256)
```

---

### 2.2 OAuth 2.1 Flows & OIDC (`id_token` vs `access_token`)

OAuth 2.1 consolidates OAuth 2.0 best practices and **explicitly removes** two dangerous legacy grants:
- **Implicit Grant (`response_type=token`) removed:** Exposed access tokens in browser URL fragments (`#access_token=...`), leaking via browser history, `Referer` headers, and XSS.
- **Resource Owner Password Credentials (`grant_type=password`) removed:** Forces apps to collect raw user passwords, breaking MFA/SSO/federation and training users to phish themselves.

#### Flow 1: Authorization Code + PKCE (User-Facing SPA / Mobile / BFF)
1. Client generates a high-entropy random `code_verifier` and computes `code_challenge = BASE64URL(SHA256(code_verifier))`.
2. User authenticates at the IdP (`/authorize?response_type=code&code_challenge=...&code_challenge_method=S256`).
3. IdP redirects back with a short-lived single-use `code`.
4. Client (or **BFF — Backend for Frontend**, preferred for SPAs so tokens stay in `HttpOnly; Secure; SameSite=Lax` cookies instead of browser `localStorage`) exchanges `code + code_verifier` at `/oauth/token`.
5. IdP hashes `code_verifier` and verifies it matches `code_challenge`—preventing **authorization code interception** even for public clients without a `client_secret`.

#### Flow 2: Client Credentials (Machine-to-Machine: `order-service` → `payment-service`)
- No end-user involved; `order-service` authenticates with its `client_id` + `client_secret` (or **private_key_jwt** / mTLS client cert, RFC 8705) to get an `access_token` scoped to `payments:charge`.
- **When user context IS needed downstream:** Either forward the end-user JWT (if internal trust boundary allows and `aud` includes downstream) or use **OAuth 2.0 Token Exchange (RFC 8693)** at the IdP to swap the edge token for a narrowly scoped, audience-restricted token for `payment-service` (preserving `sub` + `act` actor claim).

#### OIDC: `id_token` vs `access_token` vs `refresh_token`

| Token | Standard | Intended Audience (`aud`) | Purpose | Should Backend APIs Accept It as Bearer Auth? |
|-------|----------|--------------------------|---------|----------------------------------------------|
| **`id_token`** | OIDC 1.0 (always JWT) | The **Client App** (`client_id`) | Proves **Authentication** (who logged in, `sub`, `nonce`, `auth_time`) | **No!** Never send `id_token` as `Authorization: Bearer` to `order-service` |
| **`access_token`** | OAuth 2.1 (JWT or Opaque) | The **Resource Server** (`api://orders`) | Proves **Authorization** (`scope`, `roles`, short TTL 5–15 min) | **Yes** — validate `iss`, `aud`, `exp`, `nbf`, signature |
| **`refresh_token`** | OAuth 2.1 (Opaque) | Only the **IdP `/token` endpoint** | Obtains fresh access tokens without re-login | **No** — never leaves Client/BFF toward resource APIs |

> **Refresh Token Rotation & Reuse Detection:** For SPAs/mobile clients, each refresh request issues a **new** refresh token and invalidates the old one. If an attacker replays an already-used refresh token, the IdP detects **reuse** and immediately revokes the entire token family/session.

---

### 2.3 JWT Anatomy, Signing (`RS256` vs `ES256`), JWKS Rotation & Revocation

A JWS (signed JWT) has three Base64URL-encoded segments: `Header.Payload.Signature`.
- **Header:** `{"alg": "ES256", "typ": "JWT", "kid": "key-2026-04"}`
- **Payload (Claims):** `iss` (issuer), `sub` (user UUID—never email, which changes!), `aud` (intended API), `exp`, `iat`, `jti` (unique token ID for revocation/replay checks), `scope`/`roles`.
- **Signature:** Cryptographic signature over `Base64Url(Header) + "." + Base64Url(Payload)`.

#### Signing Algorithms
- **Symmetric (`HS256` — HMAC-SHA256):** Single shared secret signs *and* verifies. Dangerous in microservices because every verifier (`order-service`, `inventory-service`) holds the signing secret and can **forge tokens** for other services.
- **Asymmetric (`RS256` / `ES256`):** IdP signs with a **private key**; Resource Servers verify with **public keys** fetched from the IdP's `/.well-known/jwks.json`.
  - **`ES256` (ECDSA P-256)** over `RS256` (RSA 2048+): Smaller keys, smaller signatures, faster signing/verification at high RPS.

#### Zero-Downtime JWKS Key Rotation
```text
  T0 (Normal):   IdP signs with kid="k1"   │ JWKS publishes [k1]
  T1 (Pre-warm): IdP signs with kid="k1"   │ JWKS publishes [k1, k2]  (caches warm up!)
  T2 (Cutover):  IdP signs with kid="k2"   │ JWKS publishes [k1, k2]  (in-flight k1 tokens still verify)
  T3 (Retire):   IdP signs with kid="k2"   │ JWKS publishes [k2]      (after max access_token TTL)
```
- Resource servers cache JWKS in memory (e.g., 5–15 min) and **refresh on unknown `kid`**, rate-limited (e.g., max once per 30s) so an attacker sending random `kid` headers cannot trigger a DoS against the IdP's JWKS endpoint.

#### The Stateless JWT Revocation Dilemma
Pure stateless JWTs **cannot be revoked** before `exp`. Production options:
1. **Short-lived Access Tokens (5 min) + Stateful Refresh Tokens (recommended default):** Revoking a session deletes the refresh token at the IdP; maximum exposure window is 5 minutes.
2. **Gateway Introspection / Phantom Token Pattern:** Edge API Gateway receives an opaque token from external clients, calls IdP/Redis introspection (cached briefly), and exchanges it for an internal signed JWT for downstream services.
3. **Redis Denylist (`jti`) for Immediate Kill-Switch:** Store revoked `jti`s (or `userId -> revokedBeforeTimestamp`) in Redis with `TTL = remaining exp`. Keeps normal path fast while supporting immediate logout/compromise kill.

---

### 2.4 TLS 1.3 & mTLS (Service-to-Service Identity)

#### TLS 1.3 Handshake (Why It Matters for Latency & Security)
- **1-RTT Handshake:** Unlike TLS 1.2 (2-RTT), TLS 1.3 sends `ClientHello` + key share (`ECDHE`) in round 1; the server replies with `ServerHello` + key share + encrypted certificate + `Finished` immediately. Cuts connection setup latency in half.
- **Mandatory Perfect Forward Secrecy (PFS):** Static RSA key exchange is removed; ephemeral Diffie-Hellman (`ECDHE`) ensures compromising the server's private key later cannot decrypt past recorded traffic.
- **0-RTT Early Data Warning:** TLS 1.3 supports 0-RTT resumption, **but it is vulnerable to replay attacks**. Never allow 0-RTT on non-idempotent endpoints (`POST /api/v1/orders`, `POST /api/v1/charges`).

#### Mutual TLS (mTLS)
In standard TLS, only the **server** presents an X.509 certificate. In **mTLS**, the **client** (`order-service`) also presents a signed X.509 certificate during the TLS handshake, and `payment-service` verifies the client's SAN (`URI: spiffe://prod.shop/ns/checkout/sa/order-service`) against its trusted CA bundle.
- **How it's operated in production:** Rarely via manual keystores baked into JARs. Use **Service Mesh (Istio/Envoy or Linkerd)** sidecars or **cert-manager + SPIFFE/SPIRE** rotating short-lived certs (e.g., 24h TTL) mounted into pods and hot-reloaded via **Spring Boot 3.1+ SSL Bundles** (`spring.ssl.bundle.pem.*.reload-on-update=true`).

---

### 2.5 OWASP API Security Top 10 (2023) — High-Impact Backend Risks

| ID | Vulnerability | Checkout API Example & Root Cause | Production Mitigation |
|----|---------------|-------------------------------------|-----------------------|
| **API1** | **Broken Object Level Authorization (BOLA)** | `GET /api/v1/orders/ord-999` checks valid JWT, never checks `order.customerId == jwt.sub` | Enforce ownership predicate in service/query (`findByIdAndCustomerId(id, sub)`) or `@PostAuthorize` |
| **API2** | **Broken Authentication** | Weak JWT verification, accepting `alg: none`, missing `aud`/`iss` validation, credential stuffing | Strict `JwtDecoder` (`iss`, `aud`, allowed algs), PKCE, MFA, brute-force lockouts |
| **API3** | **Broken Object Property Level Auth (BOPLA)** | `POST /api/v1/orders` binds directly to JPA `@Entity Order`; attacker sends `{"status":"PAID","discountPct":99}` | **Never bind JPA entities in controllers.** Use dedicated Java `record` request/response DTOs |
| **API4** | **Unrestricted Resource Consumption** | `GET /orders?size=1000000`, unbounded file uploads, unthrottled checkout retries draining PSP quota | Enforce max page size (`spring.data.web.pageable.max-page-size=100`), Gateway + Redis rate limiting (Token Bucket), request timeouts |
| **API5** | **Broken Function Level Auth (BFLA)** | Normal `ROLE_CUSTOMER` calls `POST /api/v1/admin/orders/{id}/refund` because endpoint lacked role check | Default-deny security chain (`.anyRequest().authenticated()`), explicit `@PreAuthorize("hasRole('ADMIN')")` |
| **API7** | **Server-Side Request Forgery (SSRF)** | Merchant configures webhook URL `http://169.254.169.254/latest/meta-data/iam/` and `payment-service` fetches it | Allowlist domains/schemes (`https` only), resolve DNS & block private/loopback/link-local CIDRs before connect, disable HTTP redirects, require **IMDSv2** on AWS |
| **API8** | **Security Misconfiguration** | `/actuator/env` or `/actuator/heapdump` exposed publicly, wildcard CORS `Access-Control-Allow-Origin: *` with credentials, stack traces leaked | Expose only `/actuator/health` & `/prometheus` on internal port, RFC 7807 `ProblemDetail` without stack traces |

---

### 2.6 Secrets Management & Zero Static Credentials

1. **Zero Static Credentials in Runtime:**
   - **AWS:** Use **IAM Roles for Service Accounts (IRSA)** / EKS Pod Identity / ECS Task Roles for AWS SDK access (S3, SQS, KMS). Never create long-lived `AWS_ACCESS_KEY_ID` keys for workloads.
   - **Databases & External PSP Keys:** Store in **AWS Secrets Manager** or **HashiCorp Vault**.
2. **Dynamic DB Secrets (Vault Database Secrets Engine):** Vault mints a short-lived PostgreSQL user (`v-order-svc-a8f2`, TTL 1h) per pod startup and revokes it automatically on lease expiry—eliminating shared static DB passwords.
3. **Envelope Encryption (AWS KMS):** KMS protects the **Key Encryption Key (KEK)** inside an HSM; the app encrypts sensitive fields/files locally with a **Data Encryption Key (DEK)** and stores the KMS-encrypted DEK alongside the ciphertext (low latency, no network round-trip per byte).
4. **Zero-Downtime Rotation:** Dual-active secret versions (`AWSCURRENT` + `AWSPENDING`), Spring Cloud / Secrets Manager reload + HikariCP connection pool soft-eviction on auth failure, or alternating DB users (`user_a` / `user_b`).

---

## 3. Practical Code / Config Examples (Java 21 + Spring Boot 3.4)

### 3.1 Preventing BOLA, BOPLA & SSRF in `order-service` / `payment-service`

```java
// 1. BOPLA Defense: Immutable Java 21 DTO — client CANNOT inject status, totalAmount, or customerId
public record CreateOrderRequest(
    @NotEmpty @Size(max = 50) List<OrderLineRequest> items,
    @NotBlank @Pattern(regexp = "^[A-Za-z0-9-]{8,64}$") String idempotencyKey
) {
    public record OrderLineRequest(@NotNull UUID skuId, @Min(1) @Max(100) int quantity) {}
}

// 2. BOLA Defense: Ownership enforced inside the query itself (not just "exists")
@RestController
@RequestMapping("/api/v1/orders")
public class OrderController {

    private final OrderService orderService;

    public OrderController(OrderService orderService) {
        this.orderService = orderService;
    }

    @GetMapping("/{orderId}")
    public OrderResponse getOrder(@PathVariable UUID orderId, @AuthenticationPrincipal Jwt jwt) {
        // Always derive actor from verified JWT 'sub', NEVER from a request header or body field
        String customerId = jwt.getSubject();
        return orderService.getOrderForCustomer(orderId, customerId);
        // Service calls: orderRepository.findByIdAndCustomerId(orderId, customerId)
        // Return 404 (or 403) consistently so attackers cannot enumerate existing order IDs
    }
}
```

```java
// 3. SSRF Defense for payment-service outbound merchant webhook delivery
@Component
public class SafeWebhookValidator {

    public URI validateOutboundWebhook(String rawUrl) {
        URI uri = URI.create(rawUrl);
        if (!"https".equalsIgnoreCase(uri.getScheme()) || uri.getHost() == null) {
            throw new IllegalArgumentException("Webhook must use HTTPS with valid host");
        }
        try {
            // Resolve ALL DNS records and inspect the actual IP before opening a socket
            // Note: bind a custom DnsResolver/SocketFactory in HttpClient to prevent DNS rebinding (TOCTOU)
            InetAddress[] addresses = InetAddress.getAllByName(uri.getHost());
            for (InetAddress addr : addresses) {
                if (addr.isAnyLocalAddress()
                        || addr.isLoopbackAddress()
                        || addr.isLinkLocalAddress()   // Blocks 169.254.169.254 (cloud metadata)
                        || addr.isSiteLocalAddress()   // Blocks 10.x, 172.16.x, 192.168.x
                        || addr.isMulticastAddress()) {
                    throw new SecurityException("Blocked SSRF target IP: " + addr.getHostAddress());
                }
            }
            return uri;
        } catch (UnknownHostException ex) {
            throw new IllegalArgumentException("Unresolvable webhook host", ex);
        }
    }
}
```

### 3.2 Spring Boot 3.4 SSL Bundle for Hot-Reloadable mTLS + Strict JWT Audience Validation

```yaml
# application.yml (order-service calling payment-service over mTLS)
spring:
  ssl:
    bundle:
      pem:
        checkout-mtls:
          reload-on-update: true # Watches cert-manager/SPIFFE mounted files for zero-downtime rotation
          keystore:
            certificate: file:/var/run/secrets/tls/tls.crt
            private-key: file:/var/run/secrets/tls/tls.key
          truststore:
            certificate: file:/var/run/secrets/tls/ca.crt
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://auth.shop.internal/realms/checkout
          audiences: api://order-service   # Boot 3.x native audience check (rejects tokens for other APIs!)
```

```java
// Configure RestClient with Spring Boot 3.4 SslBundles + Client Credentials token propagation
@Bean
RestClient paymentRestClient(RestClient.Builder builder, SslBundles sslBundles,
                             ClientHttpRequestFactoryBuilder<?> factoryBuilder) {
    var requestFactory = ClientHttpRequestFactoryBuilder.jdk()
        .withSslBundle(sslBundles.getBundle("checkout-mtls"))
        .build();
    return builder
        .baseUrl("https://payment-service.checkout.svc.cluster.local")
        .requestFactory(requestFactory)
        .build();
}
```

---

## 4. Trade-offs & Comparisons

### 4.1 Token Format & Revocation Architecture

| Approach | Latency / Scale | Immediate Revocation? | Operational Complexity | Best Fit |
|----------|----------------|----------------------|----------------------|----------|
| **Stateless JWT (short TTL 5m) + Rotating Refresh Token** | Very fast (local crypto verify) | Within 5 min (instant for refresh) | Low (JWKS caching) | Most microservice APIs (`order-service`) |
| **Opaque Token at Edge + Gateway Introspection (Phantom Token)** | Medium (Gateway caches Redis/IdP lookup) | **Yes (instant)** | Medium (Gateway + Redis state) | High-security fintech / banking APIs; hides internal claims from browsers |
| **JWT + Redis `jti` Denylist** | Fast (1 Redis GET or bloom check) | **Yes (instant)** | Medium (Redis HA dependency on auth path) | Compliance-mandated immediate logout / account takeover kill |

### 4.2 Service-to-Service Auth: mTLS vs JWT Client Credentials vs Both

| Mechanism | Proves What? | Granularity | Operational Model |
|-----------|-------------|-------------|-------------------|
| **mTLS (X.509 / SPIFFE)** | Workload/pod identity (`order-service` → `payment-service`) | Coarse (service-level) | Service Mesh / cert-manager |
| **OAuth2 Client Credentials / Token Exchange JWT** | Caller app + scopes (`payments:charge`) + optionally end-user `sub` | Fine-grained (scopes, claims, user context) | IdP + Resource Server |
| **Both (Defense in Depth)** | Network transport identity **AND** application-level authorization | **Maximum** | Production financial / checkout backends |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — Missing `aud` (Audience) Validation Enables Token Confusion:**  
> If `order-service` only checks signature + `iss`, a token minted for a less-privileged `catalog-service` (same IdP!) will be accepted by `order-service`. Always configure `spring.security.oauth2.resourceserver.jwt.audiences`.

> **⚠️ Gotcha 2 — Checking SSRF Only on the String URL (DNS Rebinding & Redirects):**  
> Validating the URL string (`!host.equals("169.254.169.254")`) is trivially bypassed via `http://localtest.me`, IPv6 `::ffff:169.254.169.254`, octal IPs, or a `302 Found` redirect to `http://169.254.169.254`. Validate resolved IPs at socket-connect time **and** disable automatic HTTP redirects (`Redirect.NEVER`).

> **⚠️ Gotcha 3 — Leaking Secrets via Spring Boot Actuator, Heap Dumps, or Logs:**  
> Never log `Authorization` headers, `X-Api-Key`, or full request bodies on validation errors. Restrict `/actuator` to an internal management port or strip `/env`, `/configprops`, `/heapdump` completely in production.

> **⚠️ Gotcha 4 — Returning `403` vs `404` on BOLA Enumeration:**  
> Returning `403 Forbidden` for `/orders/ord-999` (when it belongs to someone else) vs `404 Not Found` (when it doesn't exist) lets attackers enumerate valid order IDs. Prefer returning `404` consistently when `findByIdAndCustomerId` misses (and use UUIDv4/ULIDs instead of sequential auto-increment IDs).

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip 1 — Frame OAuth 2.1 + BFF Crisp and Modern:**  
> *"For browser clients, we avoid storing tokens in `localStorage` altogether. We use Authorization Code + PKCE terminated at a lightweight BFF (or API Gateway), keeping tokens server-side behind an `HttpOnly; SameSite=Lax` session cookie, and issuing short-lived `ES256` JWTs with strict `iss`/`aud` validation downstream."*

> **🎯 Interview Tip 2 — Address JWT Revocation Pragmatically:**  
> *"Pure stateless JWTs trade immediate revocation for zero-hop verification. In checkout/payments, we resolve that with 5-minute access tokens, rotating refresh tokens with reuse detection, and either a Redis `jti` denylist for high-risk revocations or the Phantom Token pattern at the gateway."*

> **🎯 Interview Tip 3 — Always Connect BOLA/BOPLA to Code Design:**  
> *"Most API breaches aren't broken TLS—they're missing object-level checks (`BOLA`) or binding JPA entities directly (`BOPLA`). We enforce ownership in repository queries using `jwt.getSubject()`, use separate immutable Java `record` DTOs per endpoint, and never trust client-supplied `userId` or `status` fields."*
