# 04 — Web Security: CORS, CSRF & Hardening

> **Prerequisites:** [01 — Security Filter Chain & Architecture](01-security-filter-chain-and-architecture.md), [03 — JWT, OAuth2 & OIDC in Spring Security 6](03-jwt-oauth2-and-oidc-in-spring-security-6.md)  
> **Pinned Stack:** Java 21 · Spring Security 6.4.x · Spring Boot 3.4.x · RFC 7807 `ProblemDetail`

---

## 1. Concept / Mental Model

Three topics trip up even senior backend engineers in interviews and production:
1. **CORS (Cross-Origin Resource Sharing):** A **browser-enforced** mechanism controlling which frontend origins (`https://shop.acme.com`) may read responses from your API (`https://api.acme.com`). Because Spring Security runs **before** Spring MVC, CORS **must** be enabled in Spring Security—otherwise preflight `OPTIONS` requests get blocked with `401 Unauthorized` before reaching `@CrossOrigin`!
2. **CSRF (Cross-Site Request Forgery):** Exploits **automatic browser cookie attachment**. A malicious site tricks the user's browser into sending a state-changing request (`POST /orders`) carrying the victim's `JSESSIONID` or Auth cookie.
   - **Pure Stateless Bearer-Token API (token in `Authorization` header, NO auth cookies):** Safe to **disable CSRF** (browsers never auto-attach `Authorization` headers).
   - **Cookie-Based Auth (Session or HttpOnly JWT Cookie / BFF):** **MUST keep CSRF enabled** (`CookieCsrfTokenRepository` + `SameSite=Lax/Strict`).
3. **Consistent 401/403 Error Contracts:** Because Spring Security runs *outside* `DispatcherServlet`, `@RestControllerAdvice` does **not** catch filter-level `401` / `403` errors unless you wire `AuthenticationEntryPoint` and `AccessDeniedHandler`.

```text
Browser (https://shop.acme.com)
   │  1. Preflight: OPTIONS /api/v1/orders (no Authorization header!)
   ▼
Spring Security FilterChain
   ├── CorsFilter (MUST run BEFORE BearerTokenAuthenticationFilter!)
   │     └── Returns 200 + Access-Control-Allow-Origin: https://shop.acme.com
   ├── BearerTokenAuthenticationFilter ──► fails? ──► AuthenticationEntryPoint (401 ProblemDetail)
   └── AuthorizationFilter             ──► fails? ──► AccessDeniedHandler      (403 ProblemDetail)
```

---

## 2. How It Works (Internals)

### CORS Inside Spring Security
- Calling `http.cors(Customizer.withDefaults())` inserts Spring Security's `CorsFilter` at the **front** of the security filter chain and automatically picks up your **`CorsConfigurationSource`** bean.
- **Security rule:** Never combine `allowedOrigins("*")` with `allowCredentials(true)`—browsers reject it (and it's a severe security flaw). Always whitelist explicit origins from `@ConfigurationProperties`.

### CSRF in Spring Security 6 (Cookie-Based SPAs)
- If your Angular/React SPA uses **HttpOnly session/JWT cookies** (e.g., BFF pattern):
  - Keep CSRF enabled using `CookieCsrfTokenRepository.withHttpOnlyFalse()` (Angular's `HttpClient` automatically reads the `XSRF-TOKEN` cookie and echoes it in the `X-XSRF-TOKEN` header!).
  - **Spring Security 6 BREACH protection note:** Security 6 uses `XorCsrfTokenRequestAttributeHandler` by default, which expects masked tokens; SPAs reading the raw cookie need `CsrfTokenRequestAttributeHandler` (or Spring's documented SPA `SpaCsrfTokenRequestHandler`).

### Security Headers (Enabled by Default in Spring Security)
Spring Security automatically attaches defense-in-depth headers:
- `X-Content-Type-Options: nosniff` (stops MIME-sniffing XSS)
- `X-Frame-Options: DENY` (stops clickjacking)
- `Strict-Transport-Security` (HSTS — forces HTTPS)
- `Cache-Control: no-cache, no-store, max-age=0` (prevents caching sensitive API responses)
- Add `Content-Security-Policy` (`headers.contentSecurityPolicy(...)`) when serving any HTML/UI assets.

### `AuthenticationEntryPoint` (401) vs `AccessDeniedHandler` (403)
- `ExceptionTranslationFilter` catches:
  - `AuthenticationException` (missing/expired/invalid JWT) → invokes **`AuthenticationEntryPoint`** → return **`401 Unauthorized`** (`ProblemDetail`).
  - `AccessDeniedException` (valid JWT, missing role/scope) → invokes **`AccessDeniedHandler`** → return **`403 Forbidden`** (`ProblemDetail`).
- **Pro tip:** Delegate both to Spring MVC's `HandlerExceptionResolver` (`@Qualifier("handlerExceptionResolver")`) so your `@RestControllerAdvice` formats **both** filter-level and method-level (`@PreAuthorize`) security errors in one single place!

### Testing Spring Security in `@WebMvcTest`
- **`SecurityMockMvcRequestPostProcessors.jwt()`** (from `spring-security-test`): Mocks a verified JWT with arbitrary claims and authorities—no real IdP or private key needed!
- **`@WithMockUser(username = "cust-1", roles = "CUSTOMER")`**: Quick helper for non-JWT / method-security tests.

---

## 3. Practical Code / Config Example

CORS + unified 401/403 `ProblemDetail` + Security 6 slice test for `OrderController`:

```java
@Configuration(proxyBeanMethods = false)
public class WebSecurityHardeningConfig {

    @Bean
    CorsConfigurationSource corsConfigurationSource() {
        CorsConfiguration cfg = new CorsConfiguration();
        cfg.setAllowedOrigins(List.of("https://shop.acme.com")); // Explicit allowlist — NEVER "*" with credentials!
        cfg.setAllowedMethods(List.of("GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"));
        cfg.setAllowedHeaders(List.of("Authorization", "Content-Type", "Idempotency-Key", "X-Correlation-Id"));
        cfg.setMaxAge(3600L);

        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/api/**", cfg);
        return source;
    }

    @Bean
    SecurityFilterChain hardenedApiChain(
            HttpSecurity http,
            @Qualifier("handlerExceptionResolver") HandlerExceptionResolver resolver) throws Exception {
        return http
                .cors(Customizer.withDefaults())
                .csrf(AbstractHttpConfigurer::disable) // Safe ONLY because auth is stateless Bearer JWT (no cookies)
                .sessionManagement(sm -> sm.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/api/v1/orders/**").hasAuthority("SCOPE_orders:write")
                        .anyRequest().authenticated())
                .oauth2ResourceServer(oauth2 -> oauth2.jwt(Customizer.withDefaults()))
                // Route filter-level 401 & 403 into @RestControllerAdvice for uniform RFC 7807 ProblemDetail!
                .exceptionHandling(ex -> ex
                        .authenticationEntryPoint((req, res, authEx) -> resolver.resolveException(req, res, null, authEx))
                        .accessDeniedHandler((req, res, deniedEx) -> resolver.resolveException(req, res, null, deniedEx)))
                .build();
    }
}
```

```java
// Security slice test — verifies 401, 403, and 201 with mocked JWT (no IdP needed!)
@WebMvcTest(OrderController.class)
@Import(WebSecurityHardeningConfig.class)
class OrderControllerSecurityTest {

    @Autowired MockMvcTester mvc;
    @MockitoBean OrderService orderService;

    @Test
    void returns401WhenNoToken() {
        assertThat(mvc.post().uri("/api/v1/orders"))
                .hasStatus(HttpStatus.UNAUTHORIZED);
    }

    @Test
    void returns403WhenScopeMissing() {
        assertThat(mvc.post().uri("/api/v1/orders")
                .with(SecurityMockMvcRequestPostProcessors.jwt()
                        .authorities(new SimpleGrantedAuthority("SCOPE_orders:read"))))
                .hasStatus(HttpStatus.FORBIDDEN);
    }
}
```

---

## 4. Trade-offs & Comparisons

### When to Enable vs Disable CSRF

| Auth Mechanism | CSRF Protection | Why |
|----------------|-----------------|-----|
| **Stateless Bearer JWT in `Authorization` header** | **Disable** | Browsers never auto-attach `Authorization` headers on cross-site requests |
| **HttpOnly Session or JWT Cookie (Web / BFF SPA)** | **Enable** (`CookieCsrfTokenRepository` + `SameSite=Lax`) | Browsers auto-attach cookies on cross-site form/AJAX requests |
| **Service-to-Service (Client Credentials / mTLS)** | **Disable** | Non-browser clients; no cookies |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — Configuring CORS Only in `WebMvcConfigurer` Without `http.cors()`:**  
> Browser preflight `OPTIONS` requests do **not** include the `Authorization` header. Without `http.cors(Customizer.withDefaults())`, Spring Security rejects the `OPTIONS` request with `401 Unauthorized` before it ever reaches Spring MVC's CORS config!

> **⚠️ Gotcha 2 — Storing JWTs in `localStorage` in SPAs:**  
> Storing Access/Refresh Tokens in `localStorage` exposes them to any XSS vulnerability (third-party script steals the token). Modern best practice for browser SPAs is the **BFF (Backend-for-Frontend)** pattern using `HttpOnly`, `Secure`, `SameSite=Lax` cookies + CSRF protection—keeping raw OAuth2 tokens off the browser entirely.

> **⚠️ Gotcha 3 — Confusing 401 and 403 When `@PreAuthorize` Fails:**  
> `AccessDeniedException` thrown by `@PreAuthorize` inside a `@Service` is caught by `@RestControllerAdvice` *first* if you have a catch-all `@ExceptionHandler(Exception.class)`—turning a `403 Forbidden` into a `500 Internal Server Error`! Always add an explicit `@ExceptionHandler(AccessDeniedException.class)` (or rethrow it) in `GlobalExceptionHandler`.

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip 1 — Explaining Why CORS Fails with 401:**  
> *"CORS preflight `OPTIONS` requests don't carry the `Authorization` header, and Spring Security's filter chain runs before Spring MVC. So you must enable `http.cors(Customizer.withDefaults())` with a `CorsConfigurationSource` bean inside Spring Security so `CorsFilter` handles `OPTIONS` before authentication runs."*

> **🎯 Interview Tip 2 — Explaining CSRF Crisp & Accurately:**  
> *"CSRF only applies when the browser automatically attaches credentials—i.e., cookies or HTTP Basic. For a stateless REST API authenticating strictly via `Authorization: Bearer <JWT>`, disabling CSRF is safe. The moment we use HttpOnly cookies (such as a BFF for an Angular SPA), CSRF protection must stay enabled alongside `SameSite=Lax` cookies."*
