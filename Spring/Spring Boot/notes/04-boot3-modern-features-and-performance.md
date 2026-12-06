# 04 — Boot 3.x Modern Features & Performance

> **Prerequisites:** [01 — Boot Architecture & Auto-Configuration](01-boot-architecture-and-auto-configuration.md), [03 — Actuator, Observability & Lifecycle](03-actuator-observability-and-lifecycle.md)  
> **Pinned Stack:** Java 21 · Spring Boot 3.4.x · Embedded Tomcat 10.1 · Testcontainers

---

## 1. Concept / Mental Model

Spring Boot 3.4 on Java 21 fundamentally changes how backend teams think about **throughput**, **startup time**, and **local/CI testing**:
1. **Java 21 Virtual Threads (`spring.threads.virtual.enabled=true`):** Lets blocking Spring MVC + JDBC code achieve high I/O concurrency without rewriting the codebase into reactive WebFlux—*provided you understand carrier-thread pinning and downstream bottlenecks*.
2. **Embedded Tomcat Tuning:** Knowing the three knobs that actually govern saturation (`max-threads`, `max-connections`, `accept-count`).
3. **Startup & Memory Optimization (CDS vs AOT/GraalVM Native vs CRaC):** Picking the right lever for your deployment model (long-lived K8s pods vs serverless/scale-to-zero).
4. **First-Class Testcontainers (`@ServiceConnection`):** Eliminates boilerplate `@DynamicPropertySource` wiring in integration tests.

```text
Incoming TCP Connections
   │
   ▼
┌──────────────────────────────────────────────────────────┐
│  Embedded Tomcat 10.1                                    │
│   1. accept-count (OS backlog queue, default: 100)       │
│   2. max-connections (concurrent sockets, default: 8192) │
│   3. Request Execution:                                  │
│      • Platform Threads: max-threads (default: 200)      │
│      • Virtual Threads:  1 virtual thread per request    │
│        (unmounted during blocking HTTP / JDBC I/O!)      │
└──────────────────────────┬───────────────────────────────┘
                           │  ⚠️ Still bounded by downstream limits!
                           ▼
             HikariCP Pool (e.g., 10-20 DB connections)
             Downstream PaymentGateway rate limits
```

---

## 2. How It Works (Internals)

### Embedded Tomcat Tuning (Platform Threads)
By default, Spring Boot's embedded Tomcat configures:
- `server.tomcat.threads.max=200` (worker thread pool)
- `server.tomcat.max-connections=8192` (max concurrent open sockets)
- `server.tomcat.accept-count=100` (OS listen backlog once `max-connections` is full; beyond this, connections are refused)
- **Rule of thumb:** Raising `threads.max` to 1000 rarely helps if your HikariCP DB pool is 20—it just increases context-switching and heap usage (each platform thread reserves ~1 MB stack).

### Java 21 Virtual Threads in Spring Boot 3.2+ / 3.4
Setting `spring.threads.virtual.enabled=true` automatically switches:
- Tomcat/Jetty/Undertow request handling to a virtual-thread-per-task executor.
- `@Async`, `@Scheduled`, Spring Kafka, and RabbitMQ listeners to virtual threads.

**When Virtual Threads Shine:** I/O-bound microservices making slow downstream HTTP/gRPC calls (`RestClient`) or waiting on DB/Redis I/O—giving reactive-level concurrency with simple imperative stack traces.
**Two Critical Caveats in Java 21:**
1. **Carrier Thread Pinning:** Inside a `synchronized` block/method doing blocking I/O (or JNI), a virtual thread **pins** its underlying OS carrier thread (sized to CPU cores), stalling other virtual threads. *(Fixed in Java 24 via JEP 491, but still a real concern on Java 21 LTS—diagnose with `-Djdk.tracePinnedThreads=short` or JFR `jdk.VirtualThreadPinned` events, and prefer `ReentrantLock` over `synchronized` around I/O.)*
2. **No Pooling + Downstream Saturation:** Never pool virtual threads. Instead, use a **`Semaphore`** (or Resilience4j Bulkhead) to bound concurrency to downstream services/DBs—otherwise 50,000 virtual threads will hammer a 20-connection HikariCP pool and trigger `SQLTransientConnectionException` timeouts.

### Faster Startup: CDS (AppCDS) vs AOT / GraalVM Native Image
- **Spring Boot 3.3+/3.4 CDS (Class Data Sharing):** Extracts the fat JAR (`-Djarmode=tools extract`), runs a training run to archive parsed class metadata (`.jsa`), and cuts startup time by **30–50%** with **zero** code changes and full JIT peak throughput.
- **Spring AOT + GraalVM Native Image:** Compiles to a native binary (~50–100 ms startup, ~3–5× lower RSS memory). Trade-offs: slow builds (2–5 min), closed-world reflection/proxy limitations, lower peak throughput than C2 JIT, harder profiling. Best for **AWS Lambda / scale-to-zero**; for long-lived K8s pods, **JVM + CDS** usually wins.

### Modern Testing: Testcontainers `@ServiceConnection`
In Spring Boot 3.1+/3.4, annotating a Testcontainers container field with `@ServiceConnection` automatically configures `spring.datasource.*`, `spring.kafka.*`, or `spring.data.redis.*`—no manual `@DynamicPropertySource` glue code needed.

---

## 3. Practical Code / Config Example

Enabling Virtual Threads + clean Testcontainers `@ServiceConnection` in `order-service`:

```yaml
# application.yml — Java 21 Virtual Threads + Tomcat safety bounds
spring:
  threads:
    virtual:
      enabled: true

server:
  tomcat:
    max-connections: 8192
    accept-count: 100
    connection-timeout: 5s
```

```java
// Boot 3.4 integration test with @ServiceConnection (zero @DynamicPropertySource boilerplate)
@SpringBootTest
@Testcontainers
class OrderServiceIntegrationTest {

    @Container
    @ServiceConnection // Auto-wires spring.datasource.url/username/password!
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16-alpine");

    @Autowired
    OrderService orderService;

    @Test
    void placesOrderAgainstRealPostgres() {
        // Runs against real PostgreSQL 16 with Flyway migrations applied
    }
}
```

---

## 4. Trade-offs & Comparisons

### Startup & Runtime Optimization Options (Spring Boot 3.4)

| Strategy | Startup Time | Peak Throughput (JIT) | Memory (RSS) | Complexity / Risk | Best Fit |
|----------|--------------|-----------------------|--------------|-------------------|----------|
| **Standard JVM (Fat JAR)** | ~2–5 s | Highest (C2 JIT) | Higher | Lowest | Default K8s services |
| **JVM + CDS (AppCDS)** | ~1–2.5 s (-40%) | Highest (C2 JIT) | Slightly lower | Low (Docker build step) | **Sweet spot for most K8s microservices** |
| **GraalVM Native Image** | ~50–150 ms | Lower (~10–25% less) | Very low | High (build time, reflection hints) | Serverless (Lambda), CLI tools, scale-to-zero |
| **CRaC (Checkpoint/Restore)** | ~100 ms | Highest (warm JIT) | Normal | High (Linux CRIU, open socket/secret handling) | Specialized low-latency autoscaling |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — Virtual Threads Do NOT Make CPU-Bound Code Faster:**  
> Virtual threads multiplex onto a small `ForkJoinPool` of OS carrier threads (equal to CPU cores). If your endpoint does heavy JSON parsing, encryption, or image processing, virtual threads add overhead without increasing throughput.

> **⚠️ Gotcha 2 — `ThreadLocal` Memory Bloat Under Virtual Threads:**  
> With 200 platform threads, caching a 1 MB buffer in a `ThreadLocal` uses 200 MB. With 50,000 virtual threads, the exact same `ThreadLocal` allocates **50 GB and OOMs the JVM**. Avoid pooling heavy objects in `ThreadLocal` when Virtual Threads are enabled.

> **⚠️ Gotcha 3 — Enabling Virtual Threads Without Checking JDBC Driver Pinning:**  
> Older JDBC drivers (e.g., MySQL Connector/J < 9.0, older PostgreSQL drivers) used `synchronized` blocks around socket I/O, causing severe carrier-thread pinning on Java 21. Always upgrade drivers (PostgreSQL JDBC 42.7+, HikariCP 5.1+) and verify with JFR under load.

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip 1 — Virtual Threads vs WebFlux:**  
> *"On Java 21 + Spring Boot 3.4, enabling `spring.threads.virtual.enabled=true` eliminates 90% of the reasons teams used to adopt WebFlux—we get high I/O concurrency while keeping readable imperative code, clean stack traces, and standard JDBC/JPA. The main things I watch in production are Java 21 carrier-thread pinning on `synchronized` I/O, `ThreadLocal` memory bloat, and bounding downstream concurrency with semaphores/bulkheads so we don't starve HikariCP."*

> **🎯 Interview Tip 2 — GraalVM Native vs JVM + CDS:**  
> *"For long-running Kubernetes microservices, I rarely jump straight to GraalVM Native Image—you pay a heavy tax in build time, reflection config, and lower peak JIT throughput. Spring Boot 3.4's CDS (AppCDS) support gives us 30–50% faster startup with zero code changes while keeping full C2 JIT performance. I reserve Native Image for serverless / scale-to-zero workloads."*
