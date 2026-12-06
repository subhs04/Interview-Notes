# Spring Core & IoC — Topic Roadmap

> **Folder:** `Spring/Spring Core/`  
> **Tracker ID:** `S-01` (Spring Core & IoC — DI, Bean Lifecycle, Scopes, Circular Deps, AOP/Proxy Traps)  
> **Target Depth:** Senior / Staff Backend Engineer (14 YoE) — compact, high-signal Spring Framework 6.2 / Boot 3.4 refresher focused on container internals, proxy mechanics, and production failure modes.

---

## 1. Pinned Versions

| Component | Pinned Version | Notes |
|-----------|---------------|-------|
| **Java** | 21 (LTS) | Modern syntax, `record`, sealed types |
| **Spring Framework** | 6.2.x | Jakarta EE namespace (`jakarta.annotation.PostConstruct`), AOT-friendly |
| **Spring Boot** | 3.4.x | Default `proxyTargetClass=true` (CGLIB), circular references banned by default |
| **AspectJ** | 1.9.x | Pointcut expression language used by Spring AOP |

---

## 2. Locked Scope

### 🔴 Must-Know (In Scope — Core)
- IoC container architecture: `BeanFactory` vs `ApplicationContext`, `BeanDefinition`, `BeanFactoryPostProcessor`
- Dependency Injection mechanics: Constructor vs Field vs Setter injection, `@Configuration` Full (`proxyBeanMethods = true`) vs Lite (`false`), `@Primary`, `@Qualifier`, `@Order`, circular dependencies
- Bean lifecycle end-to-end (instantiation → DI → `Aware` → `BeanPostProcessor` before/after → `@PostConstruct` → proxy wrapping → `@PreDestroy`)
- Bean scopes (`singleton`, `prototype`, `request`, `session`) & the singleton-injecting-prototype trap (`ObjectProvider`, `@Lookup`, scoped proxies)
- Spring AOP & proxy internals: JDK Dynamic Proxy vs CGLIB, `AnnotationAwareAspectJAutoProxyCreator`, self-invocation trap, `final` class/method trap, aspect ordering
- Application events (`@EventListener` vs `@TransactionalEventListener`), `Environment`/`PropertySource`, SpEL essentials, `FactoryBean` & `SmartLifecycle`

### 🟡 Good-to-Have (Brief Coverage Only)
- AspectJ compile-time / load-time weaving vs Spring proxy-based AOP (comparison table only)
- Spring AOT bean registration impact on dynamic proxies (brief mention)

### ⛔ Explicitly Out of Scope
- Legacy XML bean definitions (`applicationContext.xml`) and `ClassPathXmlApplicationContext`
- Deep Spring Boot Auto-Configuration internals *(covered in `Spring/Spring Boot/` — `S-02`)*
- Deep `@Transactional` propagation & isolation mechanics *(covered in `Spring/Spring JPA/` — `S-04`)*
- Low-level bytecode engineering with ASM/ByteBuddy

---

## 3. Shared Domain Model

Reuses the **Order Management** domain from `Spring/Spring JPA/` for cross-topic continuity:

```text
OrderController ──▶ OrderService ──▶ PaymentGateway (Strategy: Stripe / Razorpay)
                         │                  ▲
                         ├──▶ InventoryClient (@Qualifier / @Primary)
                         ├──▶ AuditAspect (@Around AOP timing & logging)
                         └──▶ ApplicationEventPublisher ──▶ OrderPlacedEvent
                                                                 │
                                                                 ▼
                                                     NotificationListener (@TransactionalEventListener)
```

---

## 4. Planned Note List (Ordered by Learning Dependency)

| # | File | Concept Cluster | Prerequisites | Priority | Status |
|---|------|----------------|---------------|----------|--------|
| 01 | `notes/01-ioc-container-and-dependency-injection.md` | `BeanFactory` vs `ApplicationContext`, `BeanDefinition`, `@Configuration` Full vs Lite, DI types, `@Primary`/`@Qualifier`, circular deps | None | 🔴 Must-Know | Drafted |
| 02 | `notes/02-bean-lifecycle-and-scopes.md` | Full bean lifecycle, `BeanPostProcessor`, `@PostConstruct`/`@PreDestroy`, scopes, singleton-to-prototype traps (`ObjectProvider`, `@Lookup`) | `01` | 🔴 Must-Know | Drafted |
| 03 | `notes/03-spring-aop-and-proxy-internals.md` | AOP terminology, JDK vs CGLIB proxies, proxy creation lifecycle, self-invocation & `final` traps, aspect ordering (`@Order`) | `01`, `02` | 🔴 Must-Know | Drafted |
| 04 | `notes/04-events-spel-and-core-utilities.md` | `@EventListener` vs `@TransactionalEventListener`, `Environment`/`Resource`, SpEL, `FactoryBean`, `SmartLifecycle` | `02`, `03` | 🔴 Must-Know | Drafted |
| 05 | `notes/05-patterns-and-interview-qa.md` | Senior debugging scenarios (proxies, circular deps, startup failures), top interview Q&A | `01`–`04` | 🔴 Must-Know | Drafted |
