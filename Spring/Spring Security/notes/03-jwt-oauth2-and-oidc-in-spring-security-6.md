# 03 — JWT, OAuth2 & OIDC in Spring Security 6

> **Prerequisites:** [01 — Security Filter Chain & Architecture](01-security-filter-chain-and-architecture.md), [02 — Authentication & Authorization Internals](02-authentication-and-authorization-internals.md)  
> **Pinned Stack:** Java 21 · Spring Security 6.4.x · Spring Boot 3.4.x · `spring-boot-starter-oauth2-resource-server`

---

## 1. Concept / Mental Model

In modern microservice architectures, **your Spring Boot service should NOT build its own login/JWT-issuing system**. Instead, delegate identity to a dedicated **Identity Provider (IdP)** (Keycloak, Okta, Auth0, AWS Cognito, Entra ID), and run `order-service` as an **OAuth2 Resource Server**:
- **OAuth 2.0 = Authorization (Delegated Access):** Issues an **Access Token** (usually a signed JWT) with `scope` / `roles` / `aud` claims granting API access.
- **OIDC (OpenID Connect) = Authentication layer on top of OAuth 2.0:** Adds an **ID Token** (JWT proving *who* the user is to the client app) and standard discovery (`/.well-known/openid-configuration`).

```text
1. Client authenticates with IdP (Auth Code + PKCE for SPA/Mobile; Client Credentials for Service-to-Service)
2. IdP signs JWT Access Token with its PRIVATE key (RS256 / ES256)
3. Client calls order-service:  Authorization: Bearer <header>.<payload>.<signature>

order-service (OAuth2 Resource Server)
   │
   ├── BearerTokenAuthenticationFilter extracts Bearer token
   ├── JwtDecoder fetches & caches IdP's PUBLIC keys from JWKS URI (/.well-known/jwks.json)
   │     ├── Verifies cryptographic signature (RS256/ES256)
   │     ├── Verifies exp (expiration), nbf, iss (issuer), aud (audience)
   │     └── Zero network call to IdP per request (keys cached locally!)
   └── JwtAuthenticationConverter maps JWT claims ("roles", "scope") ──► GrantedAuthorities
```

---

## 2. How It Works (Internals)

### The Two OAuth2 Flows Every Backend Engineer Must Know
1. **Authorization Code + PKCE (User-facing SPA / Mobile / Web):**
   - Replaced the deprecated *Implicit* and *Resource Owner Password* flows (both removed in OAuth 2.1).
   - Client generates a random `code_verifier` and sends its SHA-256 hash (`code_challenge`) to the IdP. When exchanging the authorization `code` for tokens, the client proves it holds `code_verifier`—preventing authorization-code interception even for public clients (SPAs/mobile) that cannot keep a `client_secret`.
2. **Client Credentials (Machine-to-Machine / Microservice-to-Microservice):**
   - No end user involved. `billing-service` authenticates directly with the IdP using `client_id` + `client_secret` (or mTLS / private-key JWT) to obtain a short-lived Access Token for calling `order-service`.

### Spring Security `oauth2-resource-server` Internals
With `spring-boot-starter-oauth2-resource-server` and just `spring.security.oauth2.resourceserver.jwt.issuer-uri`:
- Boot auto-configures `NimbusJwtDecoder` using OIDC discovery (`/.well-known/openid-configuration`) to locate the **JWKS endpoint** and **cache public keys** (automatically refreshing when a new `kid` arrives during key rotation!).
- **Customizing Claim-to-Authority Mapping:** By default, Spring maps the `scope` / `scp` claim to `SCOPE_<name>`. Real IdPs (Keycloak `realm_access.roles`, Cognito `cognito:groups`, Entra `roles`) put roles in custom claims—supply a custom `JwtAuthenticationConverter` to map them to `ROLE_*` authorities.
- **Validating `aud` (Audience):** By default, Spring validates `iss`, `exp`, and `nbf`, **NOT `aud`**! Always add a `JwtClaimValidator` for `aud` so a JWT issued for `analytics-service` cannot be replayed against `order-service`.

### Stateless JWT vs Opaque Token (Revocation Trade-Off)
- **Self-contained JWT:** Zero IdP round-trip per request (fast, scales linearly), **but cannot be instantly revoked** before `exp`.
  - **Production mitigation:** Keep Access Token TTL **short (5–15 minutes)** + use rotating **Refresh Tokens** stored safely (HttpOnly cookies or BFF). For emergency instant revocation (compromised account), maintain a tiny **Redis denylist** keyed by `jti` with TTL = remaining token lifetime.
- **Opaque Token (Introspection):** Resource server calls IdP's `/introspect` endpoint (or caches briefly). Instant revocation, smaller token, hides claims from clients—at the cost of network latency and IdP load.

---

## 3. Practical Code / Config Example

Production-hardened OAuth2 Resource Server config with **`aud` validation** and **custom `roles` → `ROLE_*` mapping**:

```yaml
# application.yml — Spring Boot 3.4 OAuth2 Resource Server
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://auth.acme.com/realms/ecommerce
          audiences:
            - order-service # Boot 3.4 built-in audience validation!
```

```java
@Configuration(proxyBeanMethods = false)
public class JwtResourceServerConfig {

    @Bean
    JwtAuthenticationConverter jwtAuthenticationConverter() {
        // 1. Keep default SCOPE_* extraction from "scope" claim
        var scopesConverter = new JwtGrantedAuthoritiesConverter();

        // 2. Also map IdP's custom "roles" claim (e.g., ["ADMIN", "CUSTOMER"]) → ROLE_ADMIN, ROLE_CUSTOMER
        var rolesConverter = new JwtGrantedAuthoritiesConverter();
        rolesConverter.setAuthoritiesClaimName("roles");
        rolesConverter.setAuthorityPrefix("ROLE_");

        var converter = new JwtAuthenticationConverter();
        converter.setJwtGrantedAuthoritiesConverter(jwt -> Stream.concat(
                scopesConverter.convert(jwt).stream(),
                rolesConverter.convert(jwt).stream()
        ).toList());
        return converter;
    }
}

// Accessing verified JWT claims cleanly inside a controller
@GetMapping("/api/v1/orders/me")
public List<OrderResponse> myOrders(@AuthenticationPrincipal Jwt jwt) {
    String customerId = jwt.getSubject(); // Verified "sub" claim
    return orderService.findByCustomer(customerId);
}
```

---

## 4. Trade-offs & Comparisons

### Self-Contained JWT vs Opaque Token (Introspection)

| Dimension | Self-Contained JWT (`jwt()`) | Opaque Token (`opaqueToken()`) |
|-----------|------------------------------|--------------------------------|
| **Per-request IdP call** | **None** (local JWKS signature check) | Yes (HTTP `/introspect` + optional cache) |
| **Instant Revocation** | Hard (short TTL + optional Redis `jti` denylist) | **Immediate** at IdP |
| **Payload Privacy** | Base64-encoded (anyone with token can read claims!) | Opaque random string (claims stay server-side) |
| **Best For** | High-throughput microservices | Strict immediate-revocation / regulatory environments |

### Why Use `oauth2-resource-server` Instead of a Hand-Rolled `JwtFilter`

| Aspect | Spring `oauth2-resource-server` | Custom `OncePerRequestFilter` + `jjwt` |
|--------|----------------------------------|----------------------------------------|
| **JWKS Key Rotation (`kid`)** | Automatic caching & refresh | Must build & harden yourself |
| **Algorithm Confusion Attacks (`alg: none`)** | Hardened by Nimbus + Spring | Frequent source of CVEs |
| **Error handling (401 `WWW-Authenticate`)** | RFC 6750 compliant out of the box | Easy to get wrong |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — Putting Sensitive Data (PII, Secrets) Inside a JWT:**  
> A standard JWT (JWS) is **signed, NOT encrypted**—anyone can Base64-decode the payload. Never put SSNs, passwords, or internal DB secrets in JWT claims.

> **⚠️ Gotcha 2 — Skipping Audience (`aud`) Validation:**  
> If two services share the same IdP (`issuer-uri`), a token issued for `support-portal` has a valid signature and issuer. Without `spring.security.oauth2.resourceserver.jwt.audiences=order-service`, that token can call `order-service` (Confused Deputy attack).

> **⚠️ Gotcha 3 — Long-Lived Access Tokens (24h+):**  
> Issuing 24-hour stateless JWTs means a fired employee or stolen token retains full API access for a full day. Keep Access Tokens short (5–15 min) and rotate Refresh Tokens.

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip 1 — Answering "How Do You Revoke a Stateless JWT?":**  
> *"Pure stateless JWTs can't be revoked before `exp` without state. In production, I combine three layers: keep Access Token TTL short (5–15 minutes) with rotating Refresh Tokens so normal logout revokes the refresh token; for high-risk immediate revocation (compromised account, forced logout), maintain a lightweight Redis denylist of revoked `jti`s (or user `notBefore` timestamps) whose TTL equals the remaining Access Token lifetime."*

> **🎯 Interview Tip 2 — Why Not Hand-Roll a JWT Filter:**  
> *"Instead of writing a custom `OncePerRequestFilter` with `jjwt`, I use Spring Security 6's `spring-boot-starter-oauth2-resource-server`. It gives us RFC-compliant Bearer extraction, automatic JWKS caching and key rotation, built-in `iss`/`exp`/`aud` validation, and zero risk of algorithm-confusion bugs."*
