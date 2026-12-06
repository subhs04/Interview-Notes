# 01 — Security Filter Chain & Architecture

> **Prerequisites:** `S-01` (Spring Core), `S-03` (Spring MVC)  
> **Pinned Stack:** Java 21 · Spring Security 6.4.x · Spring Boot 3.4.x · Jakarta Servlet 6.0

---

## 1. Concept / Mental Model

Spring Security operates **entirely inside the Jakarta Servlet Filter layer—before `DispatcherServlet` is ever invoked**. This guarantees that unauthenticated or unauthorized requests are rejected before Jackson deserializes untrusted JSON or a controller runs.

The bridge between Tomcat (which knows nothing about Spring beans) and Spring Security (which lives inside `ApplicationContext`) is a **3-layer proxy chain**:
1. **`DelegatingFilterProxy`** (registered in Tomcat's Servlet Filter chain) → looks up the Spring bean named `springSecurityFilterChain`.
2. **`FilterChainProxy`** (the `springSecurityFilterChain` bean) → inspects the incoming request URL and selects **at most ONE matching `SecurityFilterChain`** (evaluated in `@Order` sequence).
3. **`SecurityFilterChain`** → runs an ordered list of ~10–15 security filters (`CorsFilter`, `CsrfFilter`, `BearerTokenAuthenticationFilter`, `ExceptionTranslationFilter`, `AuthorizationFilter`), then hands off to `DispatcherServlet`.

```text
HTTP Request ──► Tomcat Servlet Filter Chain
                    │
                    ├── CorrelationIdFilter (OncePerRequestFilter)
                    └── DelegatingFilterProxy
                           │  delegates to Spring bean "springSecurityFilterChain"
                           ▼
                    FilterChainProxy
                     ├── @Order(1) SecurityFilterChain (/actuator/**)  ──► Internal / Basic / Permit
                     └── @Order(2) SecurityFilterChain (/api/**)       ──► Stateless JWT Resource Server
                                      │
                                      ├── 1. CorsFilter
                                      ├── 2. SecurityContextHolderFilter  (clears ThreadLocal in finally!)
                                      ├── 3. BearerTokenAuthenticationFilter (validates JWT)
                                      ├── 4. ExceptionTranslationFilter   (catches 401/403 → EntryPoint/Handler)
                                      └── 5. AuthorizationFilter          (checks authorizeHttpRequests rules)
                                                │
                                                ▼
                                         DispatcherServlet ──► OrderController
```

---

## 2. How It Works (Internals)

### Spring Security 6 Lambda DSL (`WebSecurityConfigurerAdapter` Is Gone!)
If you last touched Spring Security 5.x:
- `WebSecurityConfigurerAdapter` was **completely removed** in Spring Security 6.
- You now declare one or more **`@Bean SecurityFilterChain`** methods using the **Lambda DSL** (`http.csrf(AbstractHttpConfigurer::disable)`—chaining `.and()` was also removed).
- `antMatchers()` / `mvcMatchers()` were replaced by **`requestMatchers()`**.
- `authorizeRequests()` was replaced by **`authorizeHttpRequests()`**.

### Multiple `SecurityFilterChain` Beans (`@Order` + `securityMatcher`)
In production microservices, different URL prefixes often need completely different security policies (e.g., `/actuator/**` vs `/api/**` vs `/webhooks/**`):
- Scope each chain explicitly with **`http.securityMatcher("/actuator/**")`** and assign **`@Order(1)`**, **`@Order(2)`**, etc.
- Leave the **last** (fallback) chain without `securityMatcher` so it catches everything else—and **deny by default** (`.anyRequest().authenticated()`).

### `SecurityContextHolder` & Async Thread Propagation
- After authentication succeeds, Spring Security stores the `Authentication` object inside `SecurityContextHolder.getContext()`.
- **Default storage strategy:** `MODE_THREADLOCAL` (one `SecurityContext` per servlet worker thread). `SecurityContextHolderFilter` automatically clears it in a `finally` block when the request finishes.
- **Crossing into `@Async` or `CompletableFuture`:** Child threads do **not** inherit `ThreadLocal` by default—`SecurityContextHolder.getContext().getAuthentication()` returns `null` inside `@Async` methods!
- **Fixes:**
  - Wrap your `@Async` `TaskExecutor` with **`DelegatingSecurityContextAsyncTaskExecutor`** (recommended—works safely with thread pools!).
  - Do **not** blindly set `MODE_INHERITABLETHREADLOCAL` with thread pools—pooled threads are created once and reused across different users, causing **catastrophic cross-user identity leaks**.

### Stateless vs Stateful (`SessionCreationPolicy.STATELESS`)
- REST APIs authenticated via Bearer JWTs **must** set `sessionManagement(sm -> sm.sessionCreationPolicy(SessionCreationPolicy.STATELESS))`.
- Otherwise, Spring Security creates an `HttpSession` (`JSESSIONID` cookie) and caches the `SecurityContext` in server memory—breaking horizontal scaling and wasting heap.

---

## 3. Practical Code / Config Example

Dual `SecurityFilterChain` setup in `order-service` (Actuator vs Stateless API) + safe async context propagation:

```java
@Configuration(proxyBeanMethods = false)
@EnableWebSecurity
public class SecurityConfig {

    // Chain 1: Actuator endpoints (evaluated FIRST)
    @Bean
    @Order(1)
    SecurityFilterChain actuatorFilterChain(HttpSecurity http) throws Exception {
        return http
                .securityMatcher(EndpointRequest.toAnyEndpoint()) // Matches /actuator/**
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers(EndpointRequest.to("health", "info")).permitAll()
                        .anyRequest().hasRole("OPS_ADMIN"))
                .httpBasic(Customizer.withDefaults())
                .sessionManagement(sm -> sm.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
                .csrf(AbstractHttpConfigurer::disable)
                .build();
    }

    // Chain 2: Stateless Order API (fallback chain)
    @Bean
    @Order(2)
    SecurityFilterChain apiFilterChain(HttpSecurity http) throws Exception {
        return http
                .sessionManagement(sm -> sm.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
                .csrf(AbstractHttpConfigurer::disable)
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/api/v1/public/**").permitAll()
                        .requestMatchers("/api/v1/orders/**").authenticated()
                        .anyRequest().denyAll()) // Defense-in-depth: deny unmapped paths!
                .oauth2ResourceServer(oauth2 -> oauth2.jwt(Customizer.withDefaults()))
                .build();
    }

    // Safe SecurityContext propagation into @Async threads
    @Bean
    TaskExecutor securityAwareAsyncExecutor() {
        ThreadPoolTaskExecutor delegate = new ThreadPoolTaskExecutor();
        delegate.setCorePoolSize(8);
        delegate.setMaxPoolSize(16);
        delegate.setThreadNamePrefix("order-async-");
        delegate.initialize();
        return new DelegatingSecurityContextAsyncTaskExecutor(delegate);
    }
}
```

---

## 4. Trade-offs & Comparisons

### `SecurityContextHolder` Strategies

| Strategy | Mechanism | Safe with Thread Pools? | Use Case |
|----------|-----------|-------------------------|----------|
| **`MODE_THREADLOCAL`** (default) | Per-thread `ThreadLocal` | Yes (cleared per request) | Standard Servlet apps |
| **`DelegatingSecurityContextAsyncTaskExecutor`** | Copies context per task, clears in `finally` | **Yes (Recommended)** | `@Async` & background tasks needing caller identity |
| **`MODE_INHERITABLETHREADLOCAL`** | Copies on *thread creation* only | **NO — leaks across pooled threads!** | Avoid in production |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — Forgetting `securityMatcher` on the First `SecurityFilterChain`:**  
> If `@Order(1)` omits `securityMatcher(...)`, it matches `/**` (every single URL!). `@Order(2)` becomes completely unreachable dead code, silently disabling your API security rules.

> **⚠️ Gotcha 2 — Registering a Custom Security Filter as a `@Component`:**  
> Adding `@Component` to a custom `OncePerRequestFilter` and also wiring it with `http.addFilterBefore(...)` registers it **twice**—once in Tomcat's main filter chain (running even on `permitAll()` paths!) and once inside Spring Security's filter chain. Instantiate it with `new` inside `SecurityConfig` or disable auto-registration via `FilterRegistrationBean.setEnabled(false)`.

> **⚠️ Gotcha 3 — `WebSecurityCustomizer.ignoring()` Is Discouraged in Security 6:**  
> Bypassing the security filter chain via `web.ignoring().requestMatchers(...)` disables security headers (`X-Content-Type-Options`, `X-Frame-Options`, `HSTS`) and `SecurityContext` cleanup. Use `authorizeHttpRequests(...permitAll())` instead.

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip 1 — Explaining the 3-Layer Filter Architecture:**  
> *"Spring Security hooks into Tomcat via `DelegatingFilterProxy`, which delegates to the `FilterChainProxy` bean. `FilterChainProxy` matches the request URL against ordered `SecurityFilterChain` beans—picking at most one—and runs its internal filters (`CorsFilter`, `BearerTokenAuthenticationFilter`, `ExceptionTranslationFilter`, `AuthorizationFilter`) completely before `DispatcherServlet`."*

> **🎯 Interview Tip 2 — Handling Security Context in `@Async`:**  
> *"Because `SecurityContextHolder` defaults to `ThreadLocal`, `@Async` methods lose the caller's identity. I never use `MODE_INHERITABLETHREADLOCAL` because thread pools reuse threads and leak identities across users; instead I wrap the `TaskExecutor` in `DelegatingSecurityContextAsyncTaskExecutor` (or pass explicit `userId`/`tenantId` parameters)."*
