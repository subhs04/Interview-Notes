# Spring Boot 3.x Internals — Topic Roadmap

> **Folder:** `Spring/Spring Boot/`  
> **Tracker ID:** `S-02` (Spring Boot 3.x Internals — Auto-Config, Starters, Profiles, Actuator, Config)  
> **Target Depth:** Senior / Staff Backend Engineer (14 YoE) — compact, production-oriented refresher on Boot 3.4 mechanics, configuration, observability, and runtime tuning.

---

## 1. Pinned Versions

| Component | Pinned Version | Notes |
|-----------|---------------|-------|
| **Java** | 21 (LTS) | Records for `@ConfigurationProperties`, Virtual Threads support |
| **Spring Boot** | 3.4.x | `AutoConfiguration.imports`, Micrometer `Observation` API, CDS/AOT support |
| **Spring Framework** | 6.2.x | Jakarta EE namespace (`jakarta.*`) |
| **Micrometer / OTel** | 1.14.x | Unified metrics + distributed tracing |
| **Embedded Server** | Tomcat 10.1.x | Default servlet container |

---

## 2. Locked Scope

### 🔴 Must-Know (In Scope — Core)
- `@SpringBootApplication` anatomy & `SpringApplication.run()` startup sequence
- Auto-Configuration internals: `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`, `@Conditional*` annotations, Condition Evaluation Report, starters & custom starter design
- Externalized configuration precedence order, immutable `@ConfigurationProperties` (Java 21 `record` + `@Validated`) vs `@Value`, Profiles & `spring.config.import`
- Spring Boot Actuator: health indicators, Kubernetes liveness & readiness probes (`AvailabilityState`), metrics/Prometheus, Micrometer `Observation` API, structured logging, graceful shutdown
- Embedded container tuning (Tomcat threads/connections), Java 21 Virtual Threads (`spring.threads.virtual.enabled=true` & pinning pitfalls), Boot 3.x modern features (AOT/Native Image vs CDS trade-offs, Testcontainers `@ServiceConnection`)

### 🟡 Good-to-Have (Brief Coverage Only)
- GraalVM Native Image & CRaC trade-offs (conceptual comparison table, not deep build flags)
- Spring Boot DevTools & Docker Compose support (brief mention)

### ⛔ Explicitly Out of Scope
- Legacy Spring Boot 1.x / 2.x `spring.factories` migration guides (mentioned only as 1-line contrast)
- Spring Cloud Config Server / Consul *(covered in `S-06`)*
- Deep Kubernetes manifest authoring *(covered in `CL-03`)*
- Deep Prometheus / Grafana / OpenTelemetry Collector infrastructure *(covered in `CL-04`)*

---

## 3. Shared Domain Model

Reuses the **Order Management** service (`order-service`) running as a Spring Boot 3.4 microservice:

```text
order-service (Spring Boot 3.4)
 ├── OrderServiceProperties (@ConfigurationProperties record: timeout, maxRetries, paymentGatewayUrl)
 ├── Custom Starter: order-audit-spring-boot-starter (@AutoConfiguration + @ConditionalOnMissingBean)
 ├── PaymentGatewayHealthIndicator (Actuator /actuator/health/readiness)
 └── Micrometer Observation (order.checkout timer & trace span)
```

---

## 4. Planned Note List (Ordered by Learning Dependency)

| # | File | Concept Cluster | Prerequisites | Priority | Status |
|---|------|----------------|---------------|----------|--------|
| 01 | `notes/01-boot-architecture-and-auto-configuration.md` | `@SpringBootApplication`, `SpringApplication.run()`, `AutoConfiguration.imports`, `@Conditional*`, custom starters, `--debug` report | `S-01` | 🔴 Must-Know | Drafted |
| 02 | `notes/02-configuration-properties-and-profiles.md` | Config precedence, immutable `@ConfigurationProperties` (`record` + validation) vs `@Value`, profiles, `spring.config.import`, secrets hygiene | `01` | 🔴 Must-Know | Drafted |
| 03 | `notes/03-actuator-observability-and-lifecycle.md` | Actuator endpoints & security, K8s liveness/readiness probes, Micrometer `Observation` (metrics + tracing), structured logging, graceful shutdown | `01`, `02` | 🔴 Must-Know | Drafted |
| 04 | `notes/04-boot3-modern-features-and-performance.md` | Embedded Tomcat tuning, Java 21 Virtual Threads (`enabled=true` & pinning), AOT/Native vs CDS startup optimization, `@ServiceConnection` | `01`, `03` | 🔴 Must-Know | Drafted |
| 05 | `notes/05-patterns-and-interview-qa.md` | Production tuning & startup diagnostics, Boot 3.x senior interview Q&A | `01`–`04` | 🔴 Must-Know | Drafted |
