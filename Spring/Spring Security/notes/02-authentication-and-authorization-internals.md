# 02 — Authentication & Authorization Internals

> **Prerequisites:** [01 — Security Filter Chain & Architecture](01-security-filter-chain-and-architecture.md)  
> **Pinned Stack:** Java 21 · Spring Security 6.4.x · Spring Boot 3.4.x

---

## 1. Concept / Mental Model

Spring Security strictly separates **two questions**:
1. **Authentication (AuthN — *"Who are you?"*):** Converts raw credentials (username/password, JWT, API key) into a verified `Authentication` object containing `principal`, `credentials` (wiped after auth), and `authorities`.
2. **Authorization (AuthZ — *"Are you allowed to do this?"*):** Evaluates the verified `Authentication` against URL rules (`AuthorizationFilter`) and/or method-level domain rules (`@PreAuthorize`).

```text
Authentication Flow:
  AuthenticationFilter (e.g., BearerTokenAuthenticationFilter / UsernamePasswordAuthenticationFilter)
     │  creates unauthenticated Authentication token
     ▼
  AuthenticationManager (ProviderManager — loops through registered providers)
     │  delegates to first provider where supports(token.class) == true
     ▼
  AuthenticationProvider (e.g., JwtAuthenticationProvider or DaoAuthenticationProvider)
     │  ├── DaoAuthenticationProvider ──► UserDetailsService + PasswordEncoder (BCrypt/Argon2)
     │  └── JwtAuthenticationProvider ──► JwtDecoder (JWKS) + JwtAuthenticationConverter
     ▼
  Authenticated Authentication stored in SecurityContextHolder

Authorization Flow (Spring Security 6):
  1. URL-level:    AuthorizationFilter ──► RequestMatcherDelegatingAuthorizationManager
  2. Method-level: Spring AOP Proxy    ──► AuthorizationManagerBeforeMethodInterceptor (@PreAuthorize)
```

---

## 2. How It Works (Internals)

### Authentication Mechanics
- **`ProviderManager`** (default `AuthenticationManager`) maintains a list of `AuthenticationProvider`s (e.g., `JwtAuthenticationProvider` for Bearer tokens, `DaoAuthenticationProvider` for username/password) and delegates to the first one whose `supports()` returns `true`.
- **`PasswordEncoder` & `DelegatingPasswordEncoder`:**
  - Never store plaintext or unsalted SHA-256 passwords! Use adaptive, slow hashing: **BCrypt** or **Argon2** (`Argon2PasswordEncoder`).
  - `PasswordEncoderFactories.createDelegatingPasswordEncoder()` prefixes hashes with `{bcrypt}` or `{argon2}`—allowing zero-downtime password algorithm upgrades over time as users log in.
- **`CredentialsContainer`:** After successful authentication, `ProviderManager` automatically calls `eraseCredentials()` so raw passwords never linger in heap memory or `SecurityContext`.

### Authorization in Spring Security 6 (`AuthorizationManager`)
- **Security 6 Shift:** The legacy `AccessDecisionManager` + `AccessDecisionVoter` + `FilterSecurityInterceptor` architecture was replaced by **`AuthorizationManager<T>`** and **`AuthorizationFilter`**—simpler, lambda-friendly, and composable.
- **Roles vs Authorities (Classic Interview Trap):**
  - Internally, Spring Security only has `GrantedAuthority` strings.
  - A **Role** is just an authority with the **`ROLE_`** prefix!
  - `hasRole("ADMIN")` checks for authority **`"ROLE_ADMIN"`**.
  - `hasAuthority("ROLE_ADMIN")` or `hasAuthority("SCOPE_orders:write")` checks the **exact string** with no prefix added.

### Method-Level Security (`@EnableMethodSecurity`)
- In Security 6, **`@EnableMethodSecurity`** replaces `@EnableGlobalMethodSecurity(prePostEnabled = true)` (and enables `@PreAuthorize`/`@PostAuthorize` by default!).
- Works via **Spring AOP proxies** (so the exact same self-invocation & `final` method rules from `S-01` apply!).
- **Why combine URL + Method Security (Defense in Depth):**
  - URL security (`authorizeHttpRequests`) enforces coarse-grained boundaries (`POST /api/v1/orders` requires `SCOPE_orders:write`).
  - Method security (`@PreAuthorize`) enforces **resource-level ownership / ABAC** (e.g., *"Customer A can only view/cancel Customer A's own orders, unless they are `ROLE_ADMIN`"*), protecting against **BOLA / IDOR** (OWASP API #1!).

---

## 3. Practical Code / Config Example

Enabling `@EnableMethodSecurity` and enforcing **BOLA/IDOR ownership protection** in `OrderService`:

```java
// 1. Enable Method Security (Spring Security 6 — prePostEnabled is true by default!)
@Configuration(proxyBeanMethods = false)
@EnableMethodSecurity
public class MethodSecurityConfig {
    // Also supports @Bean RoleHierarchy if ROLE_ADMIN > ROLE_SUPPORT > ROLE_CUSTOMER
}

// 2. Dedicated authorization helper bean (cleaner & unit-testable vs giant SpEL strings)
@Component("orderAuthz")
public class OrderAuthorization {

    private final OrderRepository orderRepository;

    public OrderAuthorization(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    public boolean canAccessOrder(Long orderId, Authentication authentication) {
        if (authentication == null) return false;
        boolean isAdmin = authentication.getAuthorities().stream()
                .anyMatch(a -> a.getAuthority().equals("ROLE_ADMIN"));
        if (isAdmin) return true;

        String currentCustomerId = authentication.getName(); // JWT "sub" claim
        return orderRepository.existsByIdAndCustomerId(orderId, currentCustomerId);
    }
}

// 3. Service method guarded by @PreAuthorize (prevents BOLA / IDOR)
@Service
public class OrderService {

    @PreAuthorize("hasAuthority('SCOPE_orders:read') and @orderAuthz.canAccessOrder(#orderId, authentication)")
    @Transactional(readOnly = true)
    public OrderResponse getOrder(Long orderId) {
        // Only executes if caller has orders:read scope AND owns this order (or is ADMIN)
        return ...;
    }

    @PreAuthorize("hasRole('ADMIN')")
    @Transactional
    public void forceCancelOrder(Long orderId) {
        // Requires GrantedAuthority("ROLE_ADMIN")
    }
}
```

---

## 4. Trade-offs & Comparisons

### URL-Level vs Method-Level Security

| Dimension | URL Security (`authorizeHttpRequests`) | Method Security (`@PreAuthorize`) |
|-----------|----------------------------------------|-----------------------------------|
| **Runs at** | `AuthorizationFilter` (before `DispatcherServlet`) | Spring AOP Proxy (around `@Service` method) |
| **Access to domain args/IDs** | Raw path string only | Full typed Java method parameters (`#orderId`, `#cmd`) |
| **Protects non-HTTP callers (Kafka/Batch)?** | No | Yes (when `SecurityContext` is populated) |
| **Best For** | Coarse-grained perimeter (scopes, roles, public endpoints) | Fine-grained ownership / BOLA checks & business rules |

### `@PreAuthorize` vs `@PostAuthorize`

| Annotation | When It Runs | Use Case |
|------------|--------------|----------|
| **`@PreAuthorize`** | **Before** method executes (Preferred) | Almost all checks; prevents unnecessary DB writes/reads |
| **`@PostAuthorize`** | **After** method returns (`returnObject`) | When ownership is only known *after* loading the entity (`returnObject.customerId == authentication.name`) — **never use on mutating methods!** |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — Double `ROLE_` Prefix (`hasRole("ROLE_ADMIN")`):**  
> Calling `hasRole("ROLE_ADMIN")` checks for `ROLE_ROLE_ADMIN` (or throws `IllegalArgumentException` in Security 6!). Use either `hasRole("ADMIN")` or `hasAuthority("ROLE_ADMIN")`.

> **⚠️ Gotcha 2 — `@PreAuthorize` Self-Invocation Bypass:**  
> Because `@EnableMethodSecurity` uses Spring AOP proxies, calling `this.forceCancelOrder(id)` from another method inside `OrderService` **completely bypasses `@PreAuthorize`**!

> **⚠️ Gotcha 3 — Using `@PostAuthorize` on a Mutating `@Transactional` Method:**  
> If `@PostAuthorize` denies access *after* a `DELETE` or `UPDATE`, it throws `AccessDeniedException` (which is a `RuntimeException`, rolling back the transaction only if the security advisor runs *inside* `@Transactional` or triggers rollback). Prefer `@PreAuthorize` so unauthorized mutations never touch the database at all.

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip 1 — Preventing BOLA / IDOR (OWASP API #1):**  
> *"URL-level security only proves a user has `ROLE_CUSTOMER`; it doesn't stop Customer A from calling `GET /api/v1/orders/999` belonging to Customer B. I combine URL-level scope checks with `@EnableMethodSecurity` and a dedicated `@orderAuthz` bean referenced from `@PreAuthorize`, keeping authorization logic testable in plain Java rather than fragile SpEL."*

> **🎯 Interview Tip 2 — Spring Security 6 Modernization:**  
> *"In Spring Security 6, `AuthorizationManager` replaced `AccessDecisionManager`, and `@EnableMethodSecurity` replaced `@EnableGlobalMethodSecurity`. It's cleaner, uses the Lambda DSL, and integrates directly with Spring AOP and AOT."*
