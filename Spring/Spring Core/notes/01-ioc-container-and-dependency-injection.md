# 01 — IoC Container & Dependency Injection

> **Prerequisites:** None  
> **Pinned Stack:** Java 21 · Spring Framework 6.2.x · Spring Boot 3.4.x

---

## 1. Concept / Mental Model

**Inversion of Control (IoC)** shifts object creation and dependency wiring from your business classes to a container. **Dependency Injection (DI)** is the specific pattern Spring uses to realize IoC: objects declare *what* they need (collaborators), and the container supplies them at startup.

Think of the Spring IoC container as a **two-phase assembly factory**:
1. **Metadata Registration Phase:** Scans `@Component` classes and `@Configuration` methods, turning them into blueprints called `BeanDefinition`s (no business objects instantiated yet).
2. **Instantiation & Wiring Phase:** Instantiates singletons eagerly in dependency order, resolves injection points, applies `BeanPostProcessor`s (including AOP proxies), and stores ready-to-use instances in a `ConcurrentHashMap` (`singletonObjects`).

```text
@ComponentScan / @Configuration
              │
              ▼
   ┌─────────────────────────┐
   │  BeanDefinitionRegistry │  ◄── BeanFactoryPostProcessor (e.g., PropertySourcesPlaceholderConfigurer,
   │  (Blueprints / Metadata)│      ConfigurationClassPostProcessor) can inspect/modify definitions
   └────────────┬────────────┘
                │ instantiate & wire
                ▼
   ┌─────────────────────────┐
   │   DefaultListableBean   │  ◄── BeanPostProcessor (e.g., @Autowired, @PostConstruct, AOP proxies)
   │        Factory          │      transforms instances before they enter the singleton cache
   └────────────┬────────────┘
                │
                ▼
   ┌─────────────────────────┐
   │   ApplicationContext    │  Adds: Events, Environment/Profiles, Resource loading, i18n, auto-BPP registration
   └─────────────────────────┘
```

---

## 2. How It Works (Internals)

### `BeanFactory` vs `ApplicationContext`
- **`BeanFactory`** (`DefaultListableBeanFactory`): The core DI engine. Lazy by default; does **not** automatically register `BeanPostProcessor`s or `BeanFactoryPostProcessor`s.
- **`ApplicationContext`** (e.g., `AnnotationConfigServletWebServerApplicationContext`): Extends `BeanFactory` and adds eager singleton pre-instantiation (fail-fast at startup), `ApplicationEventPublisher`, `Environment`/`PropertySource`, `ResourceLoader`, `MessageSource`, and automatic detection of `BeanPostProcessor`s and `BeanFactoryPostProcessor`s. In production, you always use `ApplicationContext`.

### `@Configuration` Full Mode (`proxyBeanMethods = true`) vs Lite Mode (`false`)
- **Full Mode (default, `proxyBeanMethods = true`):** `ConfigurationClassPostProcessor` enhances the `@Configuration` class with a **CGLIB subclass** at startup. When `@Bean` method `orderService()` calls `paymentGateway()` directly in Java, the CGLIB proxy intercepts the call and returns the **container-managed singleton** instead of executing `new StripePaymentGateway()` a second time.
- **Lite Mode (`@Configuration(proxyBeanMethods = false)` or `@Bean` inside `@Component`):** No CGLIB proxy is generated. Faster startup and lower memory, **but** calling one `@Bean` method from another creates a plain Java object bypassing the container. Always pass dependencies as `@Bean` method parameters in Lite Mode.

### Resolving Ambiguity: `@Primary`, `@Qualifier`, and `List<T>` / `Map<String, T>`
When multiple beans implement `PaymentGateway` (`StripePaymentGateway`, `RazorpayPaymentGateway`):
1. **`@Primary`**: Marks the default candidate when no qualifier is specified.
2. **`@Qualifier("stripe")`**: Selects a specific bean (beats `@Primary`).
3. **Collection Injection (`Map<String, PaymentGateway>` or `List<PaymentGateway>`)**: Spring injects **all** matching beans (ordered by `@Order` / `Ordered` for `List`). Ideal for Strategy pattern routing without `if/else` factories.

### Circular Dependencies & Why Spring Boot Bans Them
Suppose `OrderService` depends on `PaymentService`, and `PaymentService` depends on `OrderService`:
- **With Constructor Injection:** Fails immediately with `BeanCurrentlyInCreationException`. Neither object can be constructed first.
- **With Field/Setter Injection:** Spring *historically* broke cycles using a **3-level singleton cache** (`singletonObjects`, `earlySingletonObjects`, `singletonFactories`), exposing an early raw/proxied reference before full initialization.
- **Spring Boot 2.6+ / 3.x Default:** `spring.main.allow-circular-references=false` — **circular dependencies fail fast at startup** even for field/setter injection. Circularity is almost always a design smell (missing domain boundary or mediator).

---

## 3. Practical Code / Config Example

Using our **Order Management** domain with constructor injection, Strategy map injection, and Lite `@Configuration`:

```java
// 1. Strategy interface with multiple implementations
public interface PaymentGateway {
    String providerCode();
    PaymentReceipt charge(Order order);
}

@Component("stripe")
@Primary
public class StripePaymentGateway implements PaymentGateway {
    @Override public String providerCode() { return "STRIPE"; }
    @Override public PaymentReceipt charge(Order order) { /* ... */ return null; }
}

@Component("razorpay")
public class RazorpayPaymentGateway implements PaymentGateway {
    @Override public String providerCode() { return "RAZORPAY"; }
    @Override public PaymentReceipt charge(Order order) { /* ... */ return null; }
}

// 2. Constructor injection (single constructor → @Autowired is optional)
@Service
public class OrderService {

    private final PaymentGateway defaultGateway;
    private final Map<String, PaymentGateway> gatewaysByBeanName;
    private final InventoryClient inventoryClient;

    public OrderService(
            PaymentGateway defaultGateway,                           // gets @Primary (stripe)
            Map<String, PaymentGateway> gatewaysByBeanName,          // {"stripe": ..., "razorpay": ...}
            @Qualifier("primaryInventory") InventoryClient inventoryClient) {
        this.defaultGateway = defaultGateway;
        this.gatewaysByBeanName = gatewaysByBeanName;
        this.inventoryClient = inventoryClient;
    }

    public PaymentReceipt checkout(Order order, String preferredProvider) {
        PaymentGateway gateway = gatewaysByBeanName.getOrDefault(preferredProvider, defaultGateway);
        inventoryClient.reserve(order);
        return gateway.charge(order);
    }
}

// 3. Lite Mode @Configuration (Spring Boot 3 internal best practice — avoids CGLIB overhead)
@Configuration(proxyBeanMethods = false)
public class InventoryConfig {

    @Bean("primaryInventory")
    InventoryClient primaryInventoryClient(RestClient.Builder builder) {
        // Dependencies injected via parameters — no inter-bean method calls needed
        return new HttpInventoryClient(builder.baseUrl("https://inventory.internal").build());
    }
}
```

---

## 4. Trade-offs & Comparisons

### Constructor vs Setter vs Field Injection

| Criterion | Constructor Injection (Recommended) | Setter Injection | Field Injection (`@Autowired`) |
|-----------|------------------------------------|------------------|--------------------------------|
| **Immutability** | `final` fields (thread-safe publication) | Mutable | Mutable |
| **Mandatory vs Optional** | Enforces required dependencies | Good for truly optional deps | Hides dependencies |
| **Unit Testing (no Spring)** | Plain `new OrderService(mock1, ...)` | Requires setters | Needs reflection / Mockito runner |
| **Circular Dep Detection** | Fails fast immediately | Masks design flaws | Masks design flaws |
| **Class Bloat Signal** | 8+ constructor args immediately signals SRP violation | Easy to hide | Very easy to hide |

### `@Component` Stereotypes vs `@Bean`

| Aspect | `@Component` / `@Service` / `@Repository` | `@Bean` in `@Configuration` |
|--------|-------------------------------------------|-----------------------------|
| **When to use** | Your own application classes | Third-party library classes (`ObjectMapper`, `DataSource`) or conditional wiring |
| **Special semantics** | `@Repository` adds persistence exception translation (`DataAccessException`) | Full control over instantiation logic & `@Conditional*` |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — Breaking Circular Dependencies with `@Lazy` Instead of Refactoring:**  
> Slapping `@Lazy` on a constructor parameter injects a proxy that defers resolution until first method call. While it unblocks startup, it **hides architectural coupling** and can trigger surprising initialization errors or lock contention under traffic. Prefer extracting a third service, using `ApplicationEventPublisher`, or inverting the dependency via an interface.

> **⚠️ Gotcha 2 — Calling Another `@Bean` Method in Lite Mode (`proxyBeanMethods = false`):**  
> If you set `proxyBeanMethods = false` and write `return new OrderService(paymentGateway());`, Spring does **not** intercept `paymentGateway()`. You silently create an unmanaged duplicate instance (e.g., a second connection pool or unproxied bean). Always inject via `@Bean` method parameters.

> **⚠️ Gotcha 3 — `@Autowired` Required When Multiple Constructors Exist:**  
> Spring omits `@Autowired` only when a class has a **single** constructor. Add a second constructor (e.g., for tests) without marking the primary one `@Autowired`, and Spring fails with `NoSuchMethodException` or picks the no-arg constructor and leaves fields `null`.

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip 1 — Explaining Why Constructor Injection Wins:**  
> *"I default to constructor injection for three concrete reasons: `final` fields give safe publication under the Java Memory Model, unit tests stay pure Java without reflection or Spring context startup, and a bloated constructor immediately surfaces SRP violations and circular dependencies at boot time rather than in production."*

> **🎯 Interview Tip 2 — Explaining `@Configuration` Internals:**  
> *"By default, `@Configuration` runs in Full Mode (`proxyBeanMethods = true`), meaning `ConfigurationClassPostProcessor` wraps it in a CGLIB subclass so inter-bean method calls return the singleton from the container. In Spring Boot 3.x, we use `proxyBeanMethods = false` (Lite Mode) whenever `@Bean` methods take their dependencies as parameters—it skips CGLIB generation and speeds up startup."*
