# 02 — Configuration Properties & Profiles

> **Prerequisites:** [01 — Boot Architecture & Auto-Configuration](01-boot-architecture-and-auto-configuration.md)  
> **Pinned Stack:** Java 21 · Spring Boot 3.4.x · Jakarta Validation 3.0

---

## 1. Concept / Mental Model

12-Factor apps strictly separate **config** from **code** so the exact same immutable artifact (JAR / Docker image) moves from `dev` → `staging` → `prod` with only environment-specific configuration changing.

Spring Boot unifies all configuration sources into a single **`Environment`** backed by an ordered priority stack of `PropertySource`s—**higher-priority sources override lower ones**.

```text
Highest Precedence (Wins)
  1. Command-line arguments (--server.port=9090)
  2. Java System properties (-Dserver.port=9090)
  3. OS Environment variables (SERVER_PORT=9090 / ORDER_SERVICE_TIMEOUT=5s)
  4. External config files outside JAR (./config/application-{profile}.yml)
  5. Profile-specific packaged config (classpath:application-{profile}.yml)
  6. Default packaged config (classpath:application.yml)
  7. @PropertySource / Default properties in SpringApplication
Lowest Precedence
```

---

## 2. How It Works (Internals)

### Immutable `@ConfigurationProperties` (Java 21 `record`) + Fail-Fast Validation
In modern Spring Boot 3.x, **`@ConfigurationProperties` on a Java `record`** is the gold standard for structured config:
- **Constructor binding is automatic** on records (no `@ConstructorBinding` needed since Boot 3.0 when there is a single constructor).
- **Immutable & thread-safe** by design.
- **Relaxed Binding:** `order.payment-gateway-url` (YAML kebab-case) automatically binds to `ORDER_PAYMENT_GATEWAY_URL` (env var) and `paymentGatewayUrl` (Java field).
- **Fail-Fast Validation (`@Validated`):** Combining `@Validated` with Jakarta constraints (`@NotBlank`, `@Min`, `@DurationMin`) causes the app to **refuse to start** with a clear `BindValidationException` if a required production property is missing or malformed—instead of throwing a `NullPointerException` at 3 AM during checkout.

### Spring Profiles & Profile Groups
- Activate via `SPRING_PROFILES_ACTIVE=prod,aws` (never hardcode `prod` in `application.yml`).
- **`@Profile("aws")`** conditionally registers beans only when that profile is active (supports `!local`, `prod & aws`).
- **Profile Groups (Boot 2.4+ / 3.x):** Group granular sub-profiles under one logical name (`spring.profiles.group.prod[0]=aws`, `prod[1]=rds-ssl`, `prod[2]=otel`), keeping deployment env vars clean.
- **`spring.config.import`:** Modern way to import external config files, Kubernetes ConfigMap/Secret volume mounts (`optional:configtree:/etc/secrets/`), or AWS Parameter Store / Vault without custom code.

### Secrets Hygiene
- **Never commit secrets** in `application-prod.yml`.
- Inject secrets at runtime via **Kubernetes Secrets mounted as files (`configtree:`)**, **AWS Secrets Manager / Parameter Store**, or **Cloud Foundry `VCAP_SERVICES`**.
- Note: Mounting secrets as `configtree:` files is safer than env vars because env vars can accidentally leak in crash dumps, `/proc/PID/environ`, or misconfigured `/actuator/env`.

---

## 3. Practical Code / Config Example

Type-safe, validated, immutable configuration for `order-service`:

```java
// 1. Immutable record with Jakarta Validation + Duration type conversion
@Validated
@ConfigurationProperties(prefix = "order.service")
public record OrderServiceProperties(
        @NotBlank String paymentGatewayUrl,
        @DurationMin(millis = 100) @DefaultValue("3s") Duration paymentTimeout,
        @Min(0) @Max(5) @DefaultValue("2") int maxRetries,
        @NotNull FraudCheck fraudCheck
) {
    public record FraudCheck(
            @DefaultValue("true") boolean enabled,
            @DecimalMin("0.0") BigDecimal thresholdAmount
    ) {}
}

// 2. Register via @EnableConfigurationProperties or @ConfigurationPropertiesScan
@SpringBootApplication
@ConfigurationPropertiesScan
public class OrderServiceApplication {
    public static void main(String[] args) {
        SpringApplication.run(OrderServiceApplication.class, args);
    }
}
```

```yaml
# application.yml — safe defaults & structural config
order:
  service:
    payment-gateway-url: ${PAYMENT_GATEWAY_URL:http://localhost:8081}
    payment-timeout: 3s
    max-retries: 2
    fraud-check:
      enabled: true
      threshold-amount: 5000.00

spring:
  profiles:
    group:
      prod: [aws, json-logging]
  config:
    # Reads files in /etc/secrets/<property-name> if present (K8s Secret volume mount)
    import: optional:configtree:/etc/secrets/
```

---

## 4. Trade-offs & Comparisons

### `@ConfigurationProperties` vs `@Value`

| Criterion | `@ConfigurationProperties` (`record`) | `@Value("${...}")` |
|-----------|---------------------------------------|--------------------|
| **Structured / Nested config** | First-class (records, lists, maps, `Duration`, `DataSize`) | Awkward / string-splitting hacks |
| **Relaxed Binding** | **Yes** (`my-prop` ↔ `MY_PROP` ↔ `myProp`) | **No** (exact property name match required) |
| **JSR-380 Validation (`@Validated`)** | **Yes** (fails fast on startup with full report) | **No** |
| **SpEL Support** | No (pure config binding) | Yes (`#{...}`) |
| **IDE / Metadata Support** | Full autocomplete via `spring-boot-configuration-processor` | None |
| **Best For** | Any domain/service config group (95% of cases) | Single ad-hoc constant or SpEL expression |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — `@Value` Ignores Relaxed Binding:**  
> `@Value("${order.paymentTimeout}")` will **not** match `order.payment-timeout` in `application.yml` or `ORDER_PAYMENT_TIMEOUT` in env vars. `@ConfigurationProperties` handles all casing conventions automatically.

> **⚠️ Gotcha 2 — Missing `spring-boot-starter-validation` Silently Disables `@Validated`:**  
> Since Spring Boot 2.3+, `spring-boot-starter-validation` is **not** included transitively in `spring-boot-starter-web`. If you annotate `@ConfigurationProperties` with `@Validated` and `@NotBlank` without adding `spring-boot-starter-validation`, validation is silently skipped!

> **⚠️ Gotcha 3 — Multi-Document YAML (`---`) Profile Ordering:**  
> In `application.yml` using `spring.config.activate.on-profile: prod`, later documents override earlier ones. Never mix `spring.profiles.active` inside a profile-specific document (`InvalidConfigDataPropertyException` in Boot 2.4+/3.x).

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip 1 — Why Prefer `@ConfigurationProperties` Records:**  
> *"In Spring Boot 3, I bind all service config to immutable Java 21 `record` classes annotated with `@ConfigurationProperties` and `@Validated`. That gives us relaxed binding across YAML and Kubernetes env vars, rich types like `Duration` and `DataSize`, and fail-fast startup validation—so a missing production URL fails the deployment immediately instead of failing on the first customer request."*

> **🎯 Interview Tip 2 — Environment Precedence & Secrets:**  
> *"We build one immutable container image and override config via environment variables or Kubernetes `configtree:` secret mounts—which sit higher in Spring Boot's `PropertySource` precedence than packaged `application.yml`. Using `configtree:` mounted secret files also avoids leaking credentials via process environment variables."*
