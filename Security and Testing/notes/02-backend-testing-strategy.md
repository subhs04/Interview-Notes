# 02 — Backend Testing Strategy (JUnit 5, Mockito 5, Test Slices & Testcontainers)

> **Tracker ID:** `ST-02`  
> **Prerequisites:** None *(Foundation for `ST-03`)*  
> **Pinned Stack:** Java 21 · Spring Boot 3.4.x · JUnit 5.11 · Mockito 5.x · AssertJ · Testcontainers 1.20.x (`@ServiceConnection`, PostgreSQL 16, Kafka) · WireMock · Awaitility

---

## 1. Concept / Mental Model

Senior engineers do not measure testing by "code coverage percentage"—they optimize for **confidence per second of CI feedback** and **production parity**.

```text
   Traditional Test Pyramid                   Backend Microservice "Testing Trophy"
           /\                                             ___
          /E2\  Slow, flaky                              /E2E\  Tiny smoke suite (prod-like)
         /----\                                         /-----\
        / Inte-\  Often mocked with H2 ❌              / Integ \  REAL DB/Kafka via Testcontainers ✅
       /--------\                                     /---------\  + Spring Test Slices (@WebMvcTest)
      /   Unit   \  Over-mocked services ❌          /   Unit    \  Pure domain logic (no mocks/Spring)
     /------------\                                 /-------------\
                                                    [Static Analysis / Contract Tests (ST-03)]
```

1. **Unit Tests (Zero Spring, Zero or Minimal Mocks):** Test pure domain rules, state transitions, money math, and validation in < 5 ms per test.
2. **Spring Test Slices (`@WebMvcTest`, `@DataJpaTest`, `@JsonTest`):** Boot only the exact slice of Spring beans (MVC + Security, or JPA + PostgreSQL) to test wiring, serialization, Bean Validation, and SQL queries without loading the entire application.
3. **Integration Tests (`@SpringBootTest` + Testcontainers 1.20):** Exercise the real HTTP/Kafka → Service → Repository → **PostgreSQL 16 / Kafka** path using `@ServiceConnection` and WireMock for external PSPs. **Never use H2 to simulate PostgreSQL.**
4. **E2E Smoke Tests:** Minimal cross-service golden path after deployment; replaced for daily PR gating by Contract Tests (`ST-03`).

> **Core Mental Model:** **Mock boundaries you don't own (external PSP HTTP calls), not internals you do own (your own repositories or SQL queries).** Over-mocking yields 100% green unit tests that crash on day one against real PostgreSQL constraints, Jackson serialization, or `@Transactional` proxy boundaries.

---

## 2. How It Works (Internals & Mechanics)

### 2.1 JUnit 5.11 Mechanics & Test Organization
- **Test Lifecycle (`PER_METHOD` default):** JUnit creates a new test class instance per `@Test` method for isolation. Only use `@TestInstance(Lifecycle.PER_CLASS)` when sharing expensive immutable setup or non-static `@MethodSource`.
- **`@Nested`:** Groups tests by behavior/endpoint (`@Nested class CreateOrderTests`, `@Nested class SecurityAndValidationTests`) while sharing outer `@BeforeEach` fixtures.
- **`@ParameterizedTest`:** Eliminates copy-pasted tests for boundary values, invalid inputs, and enum state transitions (`@ValueSource`, `@EnumSource`, `@CsvSource`, `@MethodSource`).

### 2.2 Mockito 5 Internals & Pitfalls
- **Strict Stubbing by Default (`Strictness.STRICT_STUBS`):** Fails immediately if you declare a stub (`when(...).thenReturn(...)`) that is never invoked during the test, or stub with wrong arguments—catching dead setup and stale tests.
- **Boot 3.4 `@MockitoBean` (replaces deprecated `@MockBean`):**
  - Spring Boot 3.4 introduces `@MockitoBean` and `@MockitoSpyBean` (in `org.springframework.test.context.bean.override.mockito`), replacing legacy `@MockBean`/`@SpyBean`.
  - **Spring TestContext Caching Trap:** Spring caches the `ApplicationContext` across test classes **only if the context configuration key matches**. Every distinct combination of `@MockitoBean`, `@ActiveProfiles`, `@TestPropertySource`, or `@DirtiesContext` forces Spring to boot a **brand new context** (adding 3–15s per test class and blowing up CI memory).
- **Over-Mocking Anti-Pattern:** Mocking `OrderRepository` + `Clock` + `ObjectMapper` + `OrderMapper` in `OrderServiceTest` turns the test into a mirror of the implementation. Any refactoring breaks the test even when behavior is unchanged, while real SQL/transaction bugs slip through.

### 2.3 Spring Boot 3.4 Test Slices

| Slice Annotation | What It Loads | What It Excludes | Primary Use Case in `order-service` |
|-----------------|---------------|------------------|-------------------------------------|
| **`@WebMvcTest(OrderController.class)`** | Controllers, `@ControllerAdvice`, Jackson, Bean Validation, Spring Security filters | `@Service`, `@Repository`, JPA, DataSource | HTTP status codes, `@Valid` errors (`ProblemDetail`), JWT/BOLA 401/403 rules |
| **`@DataJpaTest`** | `@Entity`, Spring Data Repositories, EntityManager, Flyway/Liquibase | `@Controller`, `@Service`, Web layer | Custom JPQL/native queries, `JSONB` mapping, optimistic locking, `SKIP LOCKED` |
| **`@JsonTest`** | `ObjectMapper`, `JacksonTester<T>`, custom serializers | Everything else | Ensuring `OrderCreatedEvent` JSON schema backwards compatibility |
| **`@RestClientTest(PaymentClient.class)`** | `RestClient` / `RestTemplate` + `MockRestServiceServer` | Controllers, DB | Testing client timeouts, error mapping, header propagation |

> **Critical `@DataJpaTest` Rule:** By default, `@DataJpaTest` tries to replace your database with an embedded in-memory DB (H2). Always annotate `@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)` and pair it with Testcontainers PostgreSQL!

### 2.4 Why H2 Breaks Production Parity
- H2 silently accepts non-standard SQL or ignores Postgres-specific features (`JSONB`, `GIN` indexes, `ON CONFLICT DO UPDATE`, `FOR UPDATE SKIP LOCKED`, `DISTINCT ON`, `UUID` casting).
- H2 has different transaction isolation / lock escalation semantics than PostgreSQL MVCC.
- Flyway migrations written for PostgreSQL (`CREATE EXTENSION`, `ALTER TYPE ... ADD VALUE`) fail on H2, causing teams to maintain dual migration scripts—which invalidates migration testing entirely.

### 2.5 Testcontainers 1.20 + `@ServiceConnection` & Singleton Pattern
In Spring Boot 3.1+, **`@ServiceConnection`** eliminates manual `@DynamicPropertySource` boilerplate: Spring inspects the container type (`PostgreSQLContainer`, `KafkaContainer`, `GenericContainer("redis:7")`) and auto-configures `spring.datasource.*`, `spring.kafka.bootstrap-servers`, etc.

**Performance Optimization — Singleton Container Pattern:**
If every `@SpringBootTest` class uses `@Container` (per-class lifecycle), Docker starts and destroys Postgres/Kafka repeatedly. Instead, start containers **once per JVM** in a shared base class or `@TestConfiguration` (`TestcontainersConfiguration` with `.withReuse(true)` locally and static lifecycle in CI) so all test classes share **one Spring context + one Postgres/Kafka instance** with isolated test data cleanup.

### 2.6 Eliminating Flaky Tests & Async Assertions (`Awaitility`)
Top causes of backend test flakiness:
1. **`Thread.sleep(2000)` on async Kafka/SQS consumers:** Too short on loaded CI runners (flaky failure), too slow everywhere else. **Fix:** Use `Awaitility.await().atMost(Duration.ofSeconds(5)).untilAsserted(...)`.
2. **Non-deterministic `Instant.now()` / `UUID.randomUUID()`:** Fails around midnight or TTL boundaries. **Fix:** Inject `java.time.Clock` and pass `Clock.fixed(...)` in tests.
3. **Shared mutable DB/Kafka state across tests:** Test A leaves an order row or unread Kafka message that breaks Test B. **Fix:** Truncate tables (or use unique `orderId`/`topic` keys per test) rather than relying blindly on `@Transactional` rollback (which **hides** lazy-loading `LazyInitializationException` and **does not** roll back HTTP calls running in separate server threads!).

---

## 3. Practical Code Examples (Java 21 + Spring Boot 3.4)

### 3.1 Pure Unit Test with JUnit 5 `@Nested` + `@ParameterizedTest` (Zero Mocks)

```java
class OrderPricingTest {

    @Nested
    class DiscountRules {

        @ParameterizedTest(name = "subtotal={0}, tier={1} => total={2}")
        @CsvSource({
            "100.00, STANDARD, 100.00",
            "100.00, VIP,       90.00",
            "200.00, VIP,      180.00"
        })
        void appliesTierDiscountCorrectly(BigDecimal subtotal, CustomerTier tier, BigDecimal expected) {
            Order order = Order.createNew(UUID.randomUUID(), subtotal, tier);
            assertThat(order.totalAmount()).isEqualByComparingTo(expected);
        }

        @Test
        void rejectsNegativeQuantity() {
            assertThatThrownBy(() -> new OrderLine(UUID.randomUUID(), -1, BigDecimal.TEN))
                .isInstanceOf(IllegalArgumentException.class)
                .hasMessageContaining("quantity must be positive");
        }
    }
}
```

### 3.2 Spring Boot 3.4 `@WebMvcTest` with `@MockitoBean` & JWT Slice

```java
@WebMvcTest(OrderController.class)
@Import(SecurityConfig.class) // Include SecurityFilterChain so 401/403 & BOLA rules are tested!
class OrderControllerSliceTest {

    @Autowired MockMvc mockMvc;
    @MockitoBean OrderService orderService; // Spring Boot 3.4 replacement for @MockBean

    @Test
    void returns401WhenUnauthenticated() throws Exception {
        mockMvc.perform(get("/api/v1/orders/{id}", UUID.randomUUID()))
            .andExpect(status().isUnauthorized());
    }

    @Test
    void returns400ProblemDetailWhenIdempotencyKeyInvalid() throws Exception {
        mockMvc.perform(post("/api/v1/orders")
                .with(jwt().jwt(j -> j.subject("cust-123"))) // spring-security-test
                .contentType(MediaType.APPLICATION_JSON)
                .content("""
                    {"items": [{"skuId": "11111111-1111-1111-1111-111111111111", "quantity": 1}],
                     "idempotencyKey": "bad key!"}
                    """))
            .andExpect(status().isBadRequest())
            .andExpect(jsonPath("$.title").value("Validation Failed"));
    }
}
```

### 3.3 Integration Test: Singleton Testcontainers 1.20 (`@ServiceConnection`) + WireMock + `Awaitility`

```java
// Shared base class => ONE Spring Context + ONE Postgres + ONE Kafka container across the suite
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@ActiveProfiles("test")
public abstract class AbstractIntegrationTest {

    @ServiceConnection
    static final PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16-alpine");

    @ServiceConnection
    static final KafkaContainer kafka = new KafkaContainer("apache/kafka-native:3.8.0");

    static final WireMockServer pspWireMock = new WireMockServer(WireMockConfiguration.options().dynamicPort());

    static {
        postgres.start();
        kafka.start();
        pspWireMock.start();
    }

    @DynamicPropertySource
    static void registerPspUrl(DynamicPropertyRegistry registry) {
        registry.add("clients.payment.base-url", pspWireMock::baseUrl);
    }
}
```

```java
class OrderCheckoutIntegrationTest extends AbstractIntegrationTest {

    @Autowired TestRestTemplate restTemplate;
    @Autowired OrderRepository orderRepository;
    @Autowired OrderEventTestListener eventListener; // Captures consumed Kafka OrderCreatedEvent

    @BeforeEach
    void resetState() {
        orderRepository.deleteAllInBatch();
        pspWireMock.resetAll();
        eventListener.clear();
    }

    @Test
    void createsOrderChargesPspAndPublishesKafkaEvent() {
        pspWireMock.stubFor(WireMock.post("/api/v1/charges")
            .willReturn(WireMock.okJson("{\"chargeId\":\"chg_123\",\"status\":\"CAPTURED\"}")));

        var response = restTemplate.postForEntity("/api/v1/orders", validOrderEntity("cust-42"), OrderResponse.class);

        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.CREATED);
        UUID orderId = response.getBody().orderId();

        // Async verification without Thread.sleep!
        Awaitility.await()
            .atMost(Duration.ofSeconds(5))
            .pollInterval(Duration.ofMillis(100))
            .untilAsserted(() -> {
                assertThat(eventListener.receivedOrderIds()).contains(orderId);
            });
    }
}
```

---

## 4. Trade-offs & Comparisons

### 4.1 Choosing the Right Test Layer

| Test Type | Speed (per test) | Confidence in Real SQL / Spring Wiring | Context Cache Impact | Best Used For |
|-----------|-----------------|--------------------------------------|----------------------|---------------|
| **Pure Unit (No Spring)** | < 5 ms | None | Zero | Domain entities, pricing, state machines, parsers |
| **Test Slice (`@WebMvcTest`, `@DataJpaTest`)** | 50–200 ms | High for that single slice | Low (if `@MockitoBean` sets are consistent) | Validation, Security 401/403, custom SQL/Flyway |
| **Integration (`@SpringBootTest` + Testcontainers)** | 200–1000 ms (after ~8s suite boot) | **Very High** (real Postgres/Kafka/WireMock) | **Reuse one base context!** | Full vertical checkout flow, transactions, Kafka events |
| **Full E2E Staging Environment** | Seconds–Minutes | Highest, but slow & brittle | N/A | Post-deploy smoke checks only |

### 4.2 Database Testing Approaches

| Approach | Real Postgres SQL & Locks? | Flyway Parity? | Speed | Verdict |
|----------|---------------------------|---------------|-------|---------|
| **H2 In-Memory** | ❌ No (`JSONB`, `SKIP LOCKED`, isolation differ) | ❌ Often breaks | Fastest | **Avoid for Postgres-backed apps** |
| **Testcontainers PostgreSQL 16 (per-class)** | ✅ Yes | ✅ Yes | Slow (boots container per class) | Avoid per-class startup |
| **Testcontainers Singleton (`@ServiceConnection`)** | ✅ Yes | ✅ Yes | **Fast after 1st boot** | **Production standard** |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — `@Transactional` on a `@SpringBootTest` Hides Real Bugs:**  
> Putting `@Transactional` on a test method makes the test thread hold an open transaction and roll it back at the end. Two traps: (1) HTTP calls via `TestRestTemplate` / `WebTestClient` run in a **separate server thread** that cannot see uncommitted test-thread inserts and **won't roll back** server-side writes; (2) An open test-thread `Session` masks `LazyInitializationException` that will explode in production. Clean up explicitly in `@BeforeEach` instead.

> **⚠️ Gotcha 2 — `@DirtiesContext` + Varying `@MockitoBean` Lists Kill CI:**  
> Adding `@MockitoBean` on just one integration test class creates a second Spring `ApplicationContext` (new HikariCP pool, new Kafka consumer threads, double memory). Use a single `AbstractIntegrationTest` context and stub external services via **WireMock**, not `@MockitoBean`.

> **⚠️ Gotcha 3 — `verifyNoMoreInteractions` Brittle Tests:**  
> Overusing `verifyNoMoreInteractions(repo)` couples unit tests to incidental helper calls (e.g., logging or metrics). Assert **observable outcomes** (return values, persisted DB state, emitted Kafka events) rather than internal call choreography.

> **⚠️ Gotcha 4 — Testcontainers Without Docker-in-Docker / Colima Tuning in CI:**  
> Starting Postgres + Kafka + LocalStack in parallel on a 2-vCPU CI runner can trigger container startup timeouts. Keep containers minimal (`postgres:16-alpine`, `apache/kafka-native` instead of Zookeeper+Kafka) and share them via the singleton pattern.

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip 1 — Explain Why You Abandoned H2:**  
> *"We banned H2 for PostgreSQL services because it creates false confidence—it misses `JSONB` operators, `FOR UPDATE SKIP LOCKED` outbox queries, MVCC deadlock behavior, and real Flyway DDL. With Spring Boot 3.4's `@ServiceConnection` and a singleton Testcontainers base class, we get real PostgreSQL 16 and Kafka parity in ~8 seconds of one-time suite startup."*

> **🎯 Interview Tip 2 — Show CI Speed Discipline:**  
> *"The biggest killer of Spring integration test suites isn't Testcontainers—it's breaking Spring's `ApplicationContext` cache with scattered `@MockitoBean` and `@DirtiesContext` annotations. We standardize one shared `@SpringBootTest` context per service, use WireMock for downstream HTTP dependencies, and reserve `@WebMvcTest` for fast controller/security permutations."*

> **🎯 Interview Tip 3 — Handle Async Testing Like a Senior:**  
> *"Never use `Thread.sleep` in Kafka or event-driven tests. Either inject a deterministic `Clock` for time-based logic or poll bounded assertions with `Awaitility` against a test consumer listening on the real Kafka container."*
