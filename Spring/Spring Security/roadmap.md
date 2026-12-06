# Spring Security 6 — Topic Roadmap

> **Folder:** `Spring/Spring Security/`  
> **Tracker ID:** `S-05` (Spring Security 6 — Filter Chain, AuthN/AuthZ, JWT, OAuth2/OIDC, CORS/CSRF)  
> **Target Depth:** Senior / Staff Backend Engineer (14 YoE) — compact, modern Spring Security 6.4 refresher focused on the filter chain architecture, stateless JWT/OAuth2 Resource Servers, method security, and real-world security pitfalls.

---

## 1. Pinned Versions

| Component | Pinned Version | Notes |
|-----------|---------------|-------|
| **Java** | 21 (LTS) | Modern lambda DSL, records for principal/claims |
| **Spring Security** | 6.4.x | Lambda DSL only (`WebSecurityConfigurerAdapter` removed), `AuthorizationManager`, `@EnableMethodSecurity` |
| **Spring Boot** | 3.4.x | `spring-boot-starter-security`, `spring-boot-starter-oauth2-resource-server` |
| **Jakarta Servlet** | 6.0 | `jakarta.servlet.*` |

---

## 2. Locked Scope

### 🔴 Must-Know (In Scope — Core)
- Filter chain architecture: `DelegatingFilterProxy` → `FilterChainProxy` → `SecurityFilterChain`, multiple filter chains (`@Order` + `securityMatcher`), `SecurityContextHolder` & async context propagation
- Spring Security 6 Lambda DSL, stateless vs stateful (`SessionCreationPolicy.STATELESS`)
- Authentication internals: `AuthenticationManager` (`ProviderManager`), `AuthenticationProvider`, `UserDetailsService`, `PasswordEncoder` (BCrypt/Argon2, `DelegatingPasswordEncoder`)
- Authorization internals: `AuthorizationManager` (Security 6 replacement for `AccessDecisionManager`), URL security (`authorizeHttpRequests`), Method security (`@EnableMethodSecurity`, `@PreAuthorize`, `@PostAuthorize`, SpEL), Roles (`ROLE_`) vs Authorities
- OAuth2 & OIDC in Spring Security 6: Authorization Code + PKCE, Client Credentials, `oauth2-resource-server` (`JwtDecoder`/JWKS, `JwtAuthenticationConverter`, opaque token introspection), custom JWT filter pitfalls, token revocation/refresh trade-offs
- Web hardening & error handling: CORS (Security vs MVC), CSRF (when to disable vs keep with `CookieCsrfTokenRepository`), security headers, `AuthenticationEntryPoint` (401) vs `AccessDeniedHandler` (403) returning RFC 7807 `ProblemDetail`, security slice testing (`@WithMockUser`, `jwt()`)

### 🟡 Good-to-Have (Brief Coverage Only)
- Spring Authorization Server (conceptual role vs managed IdPs like Keycloak/Okta/Cognito)
- mTLS / X.509 client certificate auth (brief mention for internal service-to-service)

### ⛔ Explicitly Out of Scope
- Legacy `WebSecurityConfigurerAdapter`, `antMatchers()`, and XML security config (mentioned only as 1-line contrast)
- Reactive Spring Security (`ServerHttpSecurity`, `WebFilter`) *(covered conceptually in `S-08`)*
- Deep cryptography math or TLS handshake internals *(covered in `ST-01`)*
- Custom OAuth2 Authorization Server full implementation

---

## 3. Shared Domain Model

Reuses the **Order Management** API (`order-service`) secured as an **OAuth2 Resource Server** behind an IdP (Keycloak/Okta/Cognito):

```text
Client (SPA / Mobile / Partner Service)
   │  Authorization: Bearer <JWT>
   ▼
DelegatingFilterProxy ──▶ FilterChainProxy ──▶ SecurityFilterChain
                                                  ├── CorsFilter
                                                  ├── BearerTokenAuthenticationFilter (JwtDecoder → JWKS)
                                                  ├── ExceptionTranslationFilter (401 / 403 → ProblemDetail)
                                                  └── AuthorizationFilter (ROLE_CUSTOMER / ROLE_ADMIN / SCOPE_orders:write)
                                                         │
                                                         ▼
                                                  OrderController / OrderService (@PreAuthorize ownership check)
```

---

## 4. Planned Note List (Ordered by Learning Dependency)

| # | File | Concept Cluster | Prerequisites | Priority | Status |
|---|------|----------------|---------------|----------|--------|
| 01 | `notes/01-security-filter-chain-and-architecture.md` | `DelegatingFilterProxy`, `FilterChainProxy`, `SecurityFilterChain`, Lambda DSL, multiple chains, `SecurityContextHolder` & async propagation | `S-01`, `S-03` | 🔴 Must-Know | Drafted |
| 02 | `notes/02-authentication-and-authorization-internals.md` | `ProviderManager`, `AuthenticationProvider`, `PasswordEncoder`, `AuthorizationManager`, `authorizeHttpRequests`, `@EnableMethodSecurity` (`@PreAuthorize`), Roles vs Authorities | `01` | 🔴 Must-Know | Drafted |
| 03 | `notes/03-jwt-oauth2-and-oidc-in-spring-security-6.md` | OAuth2 flows (Auth Code + PKCE, Client Credentials), OIDC, `oauth2-resource-server`, `JwtDecoder`/JWKS, `JwtAuthenticationConverter`, revocation & refresh trade-offs | `01`, `02` | 🔴 Must-Know | Drafted |
| 04 | `notes/04-web-security-cors-csrf-and-hardening.md` | CORS inside Security, CSRF (stateless vs cookie SPA), security headers, 401/403 `ProblemDetail`, testing (`@WithMockUser`, `jwt()`) | `01`, `03` | 🔴 Must-Know | Drafted |
| 05 | `notes/05-patterns-and-interview-qa.md` | Production auth architecture (Gateway + Resource Servers), Security 6 migration traps, senior interview Q&A | `01`–`04` | 🔴 Must-Know | Drafted |
