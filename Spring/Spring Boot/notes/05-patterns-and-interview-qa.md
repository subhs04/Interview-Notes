# 05 — Spring Boot Patterns & Interview Q&A

> **Prerequisites:** [01](01-boot-architecture-and-auto-configuration.md)–[04](04-boot3-modern-features-and-performance.md)  
> **Pinned Stack:** Java 21 · Spring Boot 3.4.x · Spring Framework 6.2.x

---

## 1. Production Readiness & Diagnostic Playbook

| Symptom / Failure Mode | Likely Root Cause | Diagnostic / Fix |
|------------------------|-------------------|------------------|
| Auto-config bean missing or unexpectedly created | Classpath conflict, wrong package scan, or `@Conditional*` mismatch | Start with `--debug` and inspect the Condition Evaluation Report |
| App boots fine locally, crashes on first prod request with NPE on config | `@Value` without validation or missing `spring-boot-starter-validation` | Switch to `@Validated` `@ConfigurationProperties` `record` + add validation starter |
| K8s pods crash-looping whenever DB or downstream API has a blip | External dependency included in `/actuator/health/liveness` | Restrict `liveness` group strictly to `livenessState`; move DB check to `readiness` |
| Rolling deployments drop in-flight HTTP requests (502/504) | Missing graceful shutdown or K8s LB race | Enable `server.shutdown=graceful` + `timeout-per-shutdown-phase: 30s` + K8s `preStop: sleep 5` |
| Prometheus / JVM memory grows linearly over days | High-cardinality tag (`orderId`, `userId`) added to Micrometer metrics | Move unbounded IDs to trace span attributes or logs; keep metric tags bounded |
| Virtual threads enabled, but throughput stalls under load | Carrier-thread pinning (`synchronized` around I/O) or HikariCP pool exhaustion | Profile with JFR (`jdk.VirtualThreadPinned`), upgrade JDBC driver, bound concurrency with bulkheads |

---

## 2. Top Senior-Level Interview Q&A

### Q1. How does Spring Boot Auto-Configuration work under the hood, and how does your own `@Bean` override it?
**Answer:**  
`@SpringBootApplication` includes `@EnableAutoConfiguration`, which imports `AutoConfigurationImportSelector` (a `DeferredImportSelector`). Because it is *deferred*, Spring processes all user `@Component` and `@Configuration` classes **first**, and only then loads candidate `@AutoConfiguration` classes from `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`. Each candidate is guarded by `@Conditional*` checks—particularly `@ConditionalOnMissingBean`—so if I already registered a custom `ObjectMapper` or `DataSource`, Boot's default backs off cleanly.

---

### Q2. What changed in Spring Boot 3.x that a senior engineer upgrading from 2.x must know?
**Answer:**  
Five major shifts:
1. **Java 17+ baseline** (21 LTS recommended) and **Jakarta EE 10** (`javax.*` → `jakarta.*`).
2. **Auto-configuration registration** moved from `META-INF/spring.factories` to `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` + `@AutoConfiguration`.
3. **Observability:** Spring Cloud Sleuth retired in favor of **Micrometer `Observation` API** + OpenTelemetry tracing.
4. **Modern HTTP & Errors:** Fluent `RestClient`, declarative `@HttpExchange`, and RFC 7807 `ProblemDetail`.
5. **Runtime performance:** First-class **Java 21 Virtual Threads** (`spring.threads.virtual.enabled=true`), **CDS (AppCDS)**, **AOT/GraalVM Native**, and **built-in structured JSON logging** (Boot 3.4).

---

### Q3. How do you design a custom Spring Boot starter for internal company libraries (e.g., standard audit logging or auth)?
**Answer:**  
Split into two modules: `<name>-spring-boot-autoconfigure` (code) and `<name>-spring-boot-starter` (empty POM pulling in autoconfigure + required deps). Use `@AutoConfiguration` (Lite Mode), register it in `AutoConfiguration.imports`, guard with `@ConditionalOnClass`, `@ConditionalOnProperty` (kill-switch), and `@ConditionalOnMissingBean` (so consuming teams can override defaults), and expose a validated `@ConfigurationProperties` `record` with `spring-boot-configuration-processor` for IDE autocomplete.

---

### Q4. Why should you NEVER put a database or downstream API check inside a Kubernetes Liveness probe?
**Answer:**  
Liveness tells Kubernetes whether the **process itself** is deadlocked or unrecoverable—failing it **kills and restarts the pod**. If a downstream payment gateway or database has a 15-second hiccup, a liveness check tied to it causes Kubernetes to restart every pod in the deployment simultaneously, compounding the outage with cold-start storms and DB connection spikes. Liveness should check only internal `livenessState`; readiness (`/actuator/health/readiness`) controls load-balancer traffic routing.

---

### Q5. How does Spring Boot handle configuration precedence, and how do you safely manage secrets?
**Answer:**  
Boot layers `PropertySource`s inside `Environment`—CLI args > system properties > OS env vars > external config files > `application-{profile}.yml` > `application.yml`. We keep non-sensitive structural defaults in `application.yml`, never commit secrets to Git, and inject secrets via Kubernetes Secret volume mounts (`spring.config.import=optional:configtree:/etc/secrets/`) or AWS Secrets Manager / Cloud Foundry `VCAP_SERVICES`. File-based `configtree:` mounts are safer than env vars because they don't leak into process environment dumps.

---

### Q6. When would you enable Java 21 Virtual Threads in Spring Boot 3.4, and what production checks would you run first?
**Answer:**  
I enable them for **I/O-bound** servlet services (calling external HTTP APIs, DBs, Redis) where Tomcat's 200-thread pool is a concurrency bottleneck. Before flipping `spring.threads.virtual.enabled=true` in prod, I check three things:
1. **Pinning:** Run a load test with JFR enabled to verify no `jdk.VirtualThreadPinned` events from `synchronized` blocks or outdated JDBC drivers.
2. **ThreadLocals:** Audit libraries for heavy `ThreadLocal` caches that would blow up memory across thousands of virtual threads.
3. **Downstream Backpressure:** Ensure HikariCP pool limits and Resilience4j bulkheads/semaphores bound concurrency so virtual threads don't overwhelm downstream databases or APIs.

---

## 3. Quick Revision Checklist

- [ ] Can trace `SpringApplication.run()` and explain why `AutoConfigurationImportSelector` is *deferred*.
- [ ] Know the Boot 3.x file path (`META-INF/spring/...AutoConfiguration.imports`) and `@AutoConfiguration`.
- [ ] Can explain `@ConfigurationProperties` (`record` + `@Validated` + relaxed binding) vs `@Value`.
- [ ] Can explain Liveness vs Readiness probes and zero-downtime graceful shutdown (`server.shutdown=graceful` + `preStop`).
- [ ] Can explain Micrometer `Observation` API (unified metrics + OTel tracing) and the high-cardinality tag trap.
- [ ] Can compare Standard JVM vs CDS vs GraalVM Native Image, and Virtual Threads caveats (pinning, `ThreadLocal`, backpressure).
