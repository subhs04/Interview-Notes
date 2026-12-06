# 05 — Spring Security Patterns & Interview Q&A

> **Prerequisites:** [01](01-security-filter-chain-and-architecture.md)–[04](04-web-security-cors-csrf-and-hardening.md)  
> **Pinned Stack:** Java 21 · Spring Security 6.4.x · Spring Boot 3.4.x

---

## 1. Production Architecture & Debugging Playbook

### Recommended Microservices Auth Topology (Gateway + Resource Servers)
- **Browser / Mobile Clients → API Gateway / BFF:** Handles OAuth2 Authorization Code + PKCE with the IdP (Keycloak/Okta/Cognito), keeps Refresh Tokens server-side (or HttpOnly BFF session), and forwards short-lived **JWT Access Tokens** downstream.
- **Downstream Microservices (`order-service`, `payment-service`):** Each runs as a **stateless OAuth2 Resource Server** validating the JWT locally via cached JWKS (Zero-Trust: **never** blindly trust an `X-User-Id` header without mTLS or signed JWT verification!).
- **Internal Service-to-Service Calls:** Use OAuth2 **Client Credentials** (or propagate user JWT when acting on behalf of the user) + **mTLS** at the mesh/network layer.

### Common Production Failure Modes

| Symptom | Root Cause | Fix |
|---------|------------|-----|
| Preflight `OPTIONS` returns `401 Unauthorized` | CORS configured only in MVC, not in `HttpSecurity` | Enable `http.cors(Customizer.withDefaults())` + `CorsConfigurationSource` bean |
| `@PreAuthorize` failure returns `500` instead of `403` | Catch-all `@ExceptionHandler(Exception.class)` in `@RestControllerAdvice` swallowed `AccessDeniedException` | Add explicit `@ExceptionHandler(AccessDeniedException.class)` returning `403 ProblemDetail` |
| Second `SecurityFilterChain` never runs | First `@Order(1)` chain omitted `securityMatcher(...)` | Always scope non-fallback chains with `http.securityMatcher(...)` |
| Custom JWT filter runs twice (even on `/health`) | Filter annotated with `@Component` AND added via `http.addFilterBefore(...)` | Remove `@Component` or disable via `FilterRegistrationBean.setEnabled(false)` |
| `SecurityContext` is `null` inside `@Async` method | `ThreadLocal` doesn't cross thread boundaries | Wrap `TaskExecutor` in `DelegatingSecurityContextAsyncTaskExecutor` |
| Valid JWT from another internal app accepted by `order-service` | Missing `aud` (audience) validation | Set `spring.security.oauth2.resourceserver.jwt.audiences=order-service` |

---

## 2. Top Senior-Level Interview Q&A

### Q1. How does Spring Security integrate with Tomcat, and how do multiple `SecurityFilterChain` beans work?
**Answer:**  
Tomcat registers a standard Servlet filter called `DelegatingFilterProxy`, which delegates to the Spring bean `FilterChainProxy` (`springSecurityFilterChain`). `FilterChainProxy` iterates through all `SecurityFilterChain` beans in `@Order` sequence and selects the **first** one whose `securityMatcher` matches the request URI (at most one chain executes per request). That chain runs its ordered filters (`CorsFilter`, `BearerTokenAuthenticationFilter`, `ExceptionTranslationFilter`, `AuthorizationFilter`) completely before `DispatcherServlet`.

---

### Q2. What are the biggest breaking changes in Spring Security 6 compared to 5.x?
**Answer:**  
1. **`WebSecurityConfigurerAdapter` removed:** Replaced by `@Bean SecurityFilterChain` using the **Lambda DSL** (no `.and()`).
2. **`AuthorizationManager` & `AuthorizationFilter`:** Replaced `AccessDecisionManager` / `FilterSecurityInterceptor`; `authorizeHttpRequests()` + `requestMatchers()` replaced `authorizeRequests()` + `antMatchers()`.
3. **`@EnableMethodSecurity`:** Replaced `@EnableGlobalMethodSecurity` (with `prePostEnabled = true` by default).
4. **Explicit `SecurityContext` saving & stricter CSRF (BREACH XOR masking)** for cookie-based SPAs.

---

### Q3. How do you protect a REST API against BOLA / IDOR (Customer A accessing Customer B's order)?
**Answer:**  
URL-level security (`hasRole("CUSTOMER")`) only verifies the user's role, not resource ownership. I use **defense-in-depth**:
1. Extract the verified user identity strictly from the signed JWT (`sub` claim via `@AuthenticationPrincipal Jwt`), never from a query param or request body.
2. Enforce ownership either via **`@PreAuthorize("@orderAuthz.canAccessOrder(#orderId, authentication)")`** or directly in the repository query (`findByIdAndCustomerId(orderId, currentCustomerId)`), returning `403` (or `404` to avoid leaking resource existence).

---

### Q4. How do you handle JWT revocation and key rotation in a stateless microservice?
**Answer:**  
- **Key Rotation:** Spring Security's `NimbusJwtDecoder` fetches public keys from the IdP's JWKS URI (`/.well-known/jwks.json`), caches them locally, and automatically refreshes the cache when a JWT arrives with an unknown `kid` (Key ID)—enabling zero-downtime key rotation.
- **Revocation:** Keep Access Token TTL short (5–15 min) with rotating Refresh Tokens. For immediate revocation (compromised account), store revoked `jti`s (or user `revokedAfter` timestamps) in Redis with a TTL matching the Access Token's max lifetime, checked via a custom `OAuth2TokenValidator<Jwt>`.

---

### Q5. Should we disable CSRF in a Spring Boot microservice?
**Answer:**  
It depends strictly on **how the browser sends credentials**:
- **Stateless `Authorization: Bearer <JWT>` header (no auth cookies):** Yes, disable CSRF—browsers never auto-attach `Authorization` headers on cross-site requests.
- **HttpOnly Session or JWT cookies (e.g., BFF for an Angular SPA):** **No**, keep CSRF enabled (`CookieCsrfTokenRepository` + `SameSite=Lax` cookies).

---

### Q6. Why do filter-level `401`/`403` errors bypass `@RestControllerAdvice`, and how do you unify error responses?
**Answer:**  
`@RestControllerAdvice` only intercepts exceptions thrown *inside* `DispatcherServlet`. Filter-level authentication and authorization failures happen *before* `DispatcherServlet` and are caught by `ExceptionTranslationFilter`. To return uniform RFC 7807 `ProblemDetail` JSON for all errors, I configure `authenticationEntryPoint` and `accessDeniedHandler` in `SecurityFilterChain` to delegate to Spring MVC's `HandlerExceptionResolver`, and add explicit `@ExceptionHandler` methods for `AuthenticationException` and `AccessDeniedException` in `GlobalExceptionHandler`.

---

## 3. Quick Revision Checklist

- [ ] Can draw `DelegatingFilterProxy` → `FilterChainProxy` → ordered `SecurityFilterChain`s → `DispatcherServlet`.
- [ ] Know Security 6 APIs: Lambda DSL, `requestMatchers`, `authorizeHttpRequests`, `AuthorizationManager`, `@EnableMethodSecurity`.
- [ ] Can explain `hasRole("ADMIN")` vs `hasAuthority("ROLE_ADMIN")` and BOLA/IDOR prevention with `@PreAuthorize`.
- [ ] Can explain OAuth2 Auth Code + PKCE vs Client Credentials, JWKS caching/rotation, `aud` validation, and JWT revocation strategies.
- [ ] Can explain why CORS must be in `HttpSecurity`, when CSRF can/cannot be disabled, and unifying 401/403 `ProblemDetail` responses.
- [ ] Know how to slice-test security with `@WebMvcTest` + `SecurityMockMvcRequestPostProcessors.jwt()`.
