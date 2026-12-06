# 01 — Boot Architecture & Auto-Configuration

> **Prerequisites:** `S-01` (Spring Core & IoC)  
> **Pinned Stack:** Java 21 · Spring Boot 3.4.x · Spring Framework 6.2.x

---

## 1. Concept / Mental Model

Spring Boot is **not** a separate framework or code generator—it is an **opinionated bootstrap and auto-wiring layer** on top of Spring Framework. Its entire philosophy boils down to:
1. **Starters (Curated Dependency Bundles):** Pulling `spring-boot-starter-web` or `spring-boot-starter-data-jpa` brings compatible, BOM-managed versions of libraries onto the classpath.
2. **Auto-Configuration (Conditional Bean Registration):** At startup, Spring Boot inspects **what classes are on the classpath**, **what beans you already defined**, and **what properties are set**, then registers sensible default beans *only when you haven't supplied your own*.
3. **Embedded Container:** Packages Tomcat/Jetty/Undertow inside an executable fat JAR so the app is self-contained (12-Factor ready).

```text
@SpringBootApplication
 ├── @SpringBootConfiguration  (marks main class as @Configuration)
 ├── @ComponentScan            (scans your app's package & sub-packages FIRST)
 └── @EnableAutoConfiguration  (loads AutoConfiguration.imports AFTER your beans!)
        │
        ▼
  META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
        │
        ▼
  AutoConfigurationImportSelector ──► Filters via @ConditionalOnClass, @ConditionalOnMissingBean,
                                      @ConditionalOnProperty, @AutoConfigureAfter
        │
        ▼
  Registers default DataSource, ObjectMapper, DispatcherServlet, HikariCP, etc.
  (Your own @Bean ALWAYS wins because @ConditionalOnMissingBean evaluates AFTER user beans!)
```

---

## 2. How It Works (Internals)

### `SpringApplication.run()` Startup Sequence
1. **Deduce Web Application Type:** Checks classpath for `DispatcherServlet` (`SERVLET`), `DispatcherHandler` (`REACTIVE`), or neither (`NONE`).
2. **Load `ApplicationContextInitializer`s & `ApplicationListener`s:** Prepares `Environment` (merges CLI args, env vars, `application.yml`, active profiles).
3. **Create & Refresh `ApplicationContext`:**
   - Scans **your** `@Component` and `@Configuration` classes first.
   - Processes `AutoConfigurationImportSelector` via `DeferredImportSelector`—**deliberately deferred** until after user bean definitions are registered so `@ConditionalOnMissingBean` sees your custom beans.
   - Starts the embedded Tomcat server during `onRefresh()`.
4. **Post-Startup Callbacks:** Fires `ApplicationStartedEvent` → runs `ApplicationRunner` / `CommandLineRunner` → fires `ApplicationReadyEvent` (app is now ready to serve traffic).

### Spring Boot 3.x Change: `AutoConfiguration.imports` (Replaces `spring.factories`)
- In **Spring Boot 2.x**, auto-configurations lived in `META-INF/spring.factories` under `org.springframework.boot.autoconfigure.EnableAutoConfiguration=...`.
- In **Spring Boot 3.x**, that mechanism was **removed**. Auto-configurations **must** be listed (one FQCN per line) in:
  `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`
- Classes are annotated with **`@AutoConfiguration`** (which implies `@Configuration(proxyBeanMethods = false)` — Lite Mode — and supports `before`/`after` ordering).

### Key `@Conditional*` Annotations
- `@ConditionalOnClass` / `@ConditionalOnMissingClass` — checks classpath presence (evaluated against bytecode metadata via ASM, so missing classes don't cause `ClassNotFoundException`).
- `@ConditionalOnBean` / `@ConditionalOnMissingBean` — backs off if the user already registered a bean of that type/name.
- `@ConditionalOnProperty(prefix = "...", name = "...", havingValue = "true", matchIfMissing = true)` — feature-flagging auto-config via `application.yml`.
- `@ConditionalOnWebApplication(type = Type.SERVLET)` — activates only in Servlet (non-WebFlux) apps.

### Debugging Auto-Configuration (`--debug`)
Never guess why a bean was or wasn't created. Start the app with `--debug` (or `logging.level.org.springframework.boot.autoconfigure=DEBUG`) to print the **Condition Evaluation Report**:
- **Positive matches:** Auto-configs that activated and why.
- **Negative matches:** Auto-configs that backed off and which `@Conditional` failed.

---

## 3. Practical Code / Config Example

Building a production-grade **custom starter** (`order-audit-spring-boot-starter`) for our **Order Management** ecosystem:

```java
// 1. Auto-configuration class in order-audit-spring-boot-autoconfigure module
@AutoConfiguration // Implicitly proxyBeanMethods = false (Lite Mode)
@ConditionalOnClass(OrderAuditPublisher.class)
@ConditionalOnProperty(prefix = "acme.order.audit", name = "enabled", havingValue = "true", matchIfMissing = true)
@EnableConfigurationProperties(OrderAuditProperties.class)
public class OrderAuditAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean // User's custom OrderAuditPublisher ALWAYS overrides this default
    OrderAuditPublisher defaultOrderAuditPublisher(OrderAuditProperties props) {
        return new LoggingOrderAuditPublisher(props.topic());
    }
}
```

```text
# src/main/resources/META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
com.acme.audit.autoconfigure.OrderAuditAutoConfiguration
```

```java
// 2. Excluding an unwanted auto-configuration explicitly
@SpringBootApplication(exclude = { DataSourceAutoConfiguration.class })
public class OrderEdgeGatewayApplication {
    public static void main(String[] args) {
        SpringApplication.run(OrderEdgeGatewayApplication.class, args);
    }
}
```

---

## 4. Trade-offs & Comparisons

### Spring Boot 2.x vs Spring Boot 3.x Auto-Configuration

| Aspect | Spring Boot 2.x | Spring Boot 3.x (3.4) |
|--------|-----------------|-----------------------|
| **Registration file** | `META-INF/spring.factories` | `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` |
| **Annotation** | `@Configuration(proxyBeanMethods = false)` | `@AutoConfiguration(after = ...)` |
| **Namespace** | `javax.*` | `jakarta.*` (Jakarta EE 10) |
| **AOT / Native compatibility** | Experimental | First-class (`@AutoConfiguration` processed at build time) |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — Putting `@SpringBootApplication` in the Root / Default Package or Too Deep:**  
> `@ComponentScan` scans the package of the `@SpringBootApplication` class and its sub-packages. Putting it in a sub-package (`com.acme.order.web`) misses `com.acme.order.service`. Putting it in the default package scans the entire classpath and crashes startup. Always place it at the root domain package (`com.acme.order`).

> **⚠️ Gotcha 2 — `@ConditionalOnBean` Ordering Trap:**  
> Using `@ConditionalOnBean` on your *own* `@Configuration` class is fragile because bean registration order among user `@Configuration` classes is not guaranteed. `@ConditionalOnBean` is designed for `@AutoConfiguration` classes (which run *after* all user `@Configuration` classes via `DeferredImportSelector`).

> **⚠️ Gotcha 3 — Starter Naming Convention Violation:**  
> Official Spring starters follow `spring-boot-starter-<name>`. Custom internal starters should follow **`<name>-spring-boot-starter`** (e.g., `order-audit-spring-boot-starter`) to avoid namespace collisions and follow Spring's official convention.

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip 1 — Explaining Auto-Configuration in 30 Seconds:**  
> *"`@EnableAutoConfiguration` registers a `DeferredImportSelector` that reads `AutoConfiguration.imports` **after** my application's own beans are registered. Each auto-configuration class is guarded by `@Conditional*` checks—like `@ConditionalOnClass` and `@ConditionalOnMissingBean`—so Boot provides defaults when a library is on the classpath, and cleanly backs off the moment I define my own bean."*

> **🎯 Interview Tip 2 — Debugging Mystery Beans in Production:**  
> *"If a starter isn't wiring a bean or is overriding something unexpectedly, I run with `--debug` (or check `/actuator/conditions` in non-prod) to read the Condition Evaluation Report. It tells you the exact `@Conditional` check that matched or backed off in seconds."*
