# 03 — REST API Design, Validation & Error Handling

> **Prerequisites:** [01 — `DispatcherServlet` & Request Lifecycle](01-dispatcher-servlet-and-request-lifecycle.md), [02 — Filters, Interceptors & Argument Resolution](02-filters-interceptors-and-argument-resolution.md)  
> **Pinned Stack:** Java 21 · Spring MVC 6.2.x · Spring Boot 3.4.x · Jakarta Validation 3.0 · RFC 7807 `ProblemDetail`

---

## 1. Concept / Mental Model

A senior-grade REST controller is **thin**: it validates input at the boundary, delegates business rules to `@Service`, returns consistent HTTP semantics (`201` + `Location`, `ETag`, `Pagination`), and never leaks stack traces or inconsistent error JSON.

In Spring 6 / Boot 3, **RFC 7807 (`ProblemDetail`)** is built directly into the framework—giving you a standardized, machine-readable error contract (`application/problem+json`) with `type`, `title`, `status`, `detail`, `instance`, and custom extension fields.

```text
Invalid Request (negative quantity)
   │
   ▼
@Valid triggers Jakarta Validation BEFORE controller body runs
   │  throws MethodArgumentNotValidException
   ▼
@RestControllerAdvice (GlobalExceptionHandler)
   │  maps field errors → RFC 7807 ProblemDetail (400 Bad Request)
   ▼
{
  "type": "https://api.acme.com/errors/validation-failed",
  "title": "Validation Failed",
  "status": 400,
  "detail": "One or more fields are invalid",
  "instance": "/api/v1/orders",
  "errors": { "items[0].quantity": "must be greater than or equal to 1" }
}
```

---

## 2. How It Works (Internals)

### Bean Validation: `@Valid` vs `@Validated`
- **`@Valid` (`jakarta.validation.Valid`):** Standard Jakarta annotation. Triggers validation on `@RequestBody` DTOs and **cascades into nested objects/lists** (`@Valid List<OrderItemRequest>`). Does **not** support validation groups.
- **`@Validated` (`org.springframework.validation.annotation.Validated`):** Spring's extension.
  - Supports **validation groups** (e.g., `CreateGroup.class` vs `UpdateGroup.class`).
  - Placed at the **class level** on `@RestController` or `@Service` to enable **method-parameter validation** (e.g., `@Min(1) @PathVariable Long id`, `@NotBlank @RequestParam String status`).
- **Exception Types to Handle:**
  - Invalid `@RequestBody` → throws `MethodArgumentNotValidException`
  - Invalid `@PathVariable` / `@RequestParam` → throws `HandlerMethodValidationException` (Spring 6.1+ default) or `ConstraintViolationException`

### Centralized Error Handling (`@RestControllerAdvice` + `ProblemDetail`)
- `@RestControllerAdvice` combines `@ControllerAdvice` + `@ResponseBody`.
- Extend **`ResponseEntityExceptionHandler`** (optional) or handle specific exceptions explicitly to guarantee every framework error (`400`, `404`, `405`, `415`) and domain error (`OrderNotFoundException` → `404`, `InsufficientStockException` → `409 Conflict`) returns the **exact same `ProblemDetail` structure**.
- Always include a catch-all `@ExceptionHandler(Exception.class)` that logs the full stack trace server-side (with `correlationId`) and returns a **generic `500`** `ProblemDetail`—never leaking SQL errors or class names to clients.

### Production REST Essentials
- **Idempotency (`Idempotency-Key`):** `PUT` and `DELETE` are naturally idempotent; `POST /api/v1/orders` is **not**. Accept a client-generated `Idempotency-Key` (UUID), store `(key, requestHash, responseSnapshot)` in DB/Redis atomically, and replay the stored response on network retries (return `409`/`422` if the same key is reused with a different payload).
- **Optimistic Concurrency with `ETag` / `If-Match`:** Return `ETag: "v3"` (backed by JPA `@Version`) on `GET /api/v1/orders/{id}`; require `If-Match: "v3"` on `PATCH`/`PUT` and return **`412 Precondition Failed`** if stale.
- **API Versioning:** URI path (`/api/v1/orders`) is the pragmatic industry default (cacheable, easy to route at API Gateway); header versioning (`Accept: application/vnd.acme.v2+json`) is cleaner REST purism but harder to test/debug.
- **Pagination:** Always enforce a **max page size cap** (`spring.data.web.pageable.max-page-size=100`) so a malicious `?size=1000000` doesn't OOM your service.

---

## 3. Practical Code / Config Example

Validated `OrderController` + RFC 7807 `GlobalExceptionHandler`:

```java
// 1. Request DTO with nested validation
public record CreateOrderRequest(
        @NotNull Long customerId,
        @NotEmpty @Valid List<OrderItemRequest> items // @Valid cascades into each element!
) {
    public record OrderItemRequest(
            @NotBlank String sku,
            @Min(1) @Max(100) int quantity
    ) {}
}

// 2. Thin REST Controller with 201 + Location + ETag
@RestController
@RequestMapping("/api/v1/orders")
@Validated // Enables validation on @PathVariable / @RequestParam
public class OrderController {

    private final OrderService orderService;

    public OrderController(OrderService orderService) {
        this.orderService = orderService;
    }

    @PostMapping
    @Idempotent
    public ResponseEntity<OrderResponse> createOrder(@Valid @RequestBody CreateOrderRequest req) {
        OrderResponse created = orderService.createOrder(req);
        URI location = ServletUriComponentsBuilder.fromCurrentRequest()
                .path("/{id}")
                .buildAndExpand(created.id())
                .toUri();
        return ResponseEntity.created(location).body(created);
    }

    @GetMapping("/{id}")
    public ResponseEntity<OrderResponse> getOrder(@PathVariable @Positive Long id) {
        OrderResponse order = orderService.findById(id);
        return ResponseEntity.ok()
                .eTag("\"" + order.version() + "\"") // Supports If-None-Match (304) & If-Match (412)
                .body(order);
    }
}

// 3. Global RFC 7807 ProblemDetail Exception Handler
@RestControllerAdvice
public class GlobalExceptionHandler {

    private static final Logger log = LoggerFactory.getLogger(GlobalExceptionHandler.class);

    @ExceptionHandler(MethodArgumentNotValidException.class)
    ProblemDetail handleValidation(MethodArgumentNotValidException ex) {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, "Validation failed");
        pd.setTitle("Invalid Request");
        pd.setType(URI.create("https://api.acme.com/errors/validation-failed"));
        Map<String, String> fieldErrors = ex.getBindingResult().getFieldErrors().stream()
                .collect(Collectors.toMap(
                        FieldError::getField,
                        fe -> Objects.requireNonNullElse(fe.getDefaultMessage(), "invalid"),
                        (a, b) -> a));
        pd.setProperty("errors", fieldErrors);
        return pd;
    }

    @ExceptionHandler(OrderNotFoundException.class)
    ProblemDetail handleNotFound(OrderNotFoundException ex) {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
        pd.setTitle("Order Not Found");
        return pd;
    }

    @ExceptionHandler(Exception.class)
    ProblemDetail handleUnexpected(Exception ex) {
        log.error("Unhandled exception", ex); // Full stack trace in logs ONLY
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(
                HttpStatus.INTERNAL_SERVER_ERROR, "An unexpected error occurred");
        pd.setTitle("Internal Server Error");
        return pd;
    }
}
```

---

## 4. Trade-offs & Comparisons

### HTTP Status Codes Senior Engineers Get Right

| Scenario | Status Code | Common Mistake |
|----------|-------------|----------------|
| Resource created | `201 Created` + `Location` header | Returning `200 OK` |
| Async job accepted | `202 Accepted` + status URL | Holding HTTP thread for 30s |
| Validation / malformed JSON | `400 Bad Request` | Returning `500` |
| Missing / invalid JWT | `401 Unauthorized` | Confusing 401 with 403 |
| Valid JWT, lacking role/ownership | `403 Forbidden` | Returning `401` |
| Optimistic lock / duplicate order | `409 Conflict` (or `412` for `If-Match`) | Returning `400` or `500` |
| Rate limit exceeded | `429 Too Many Requests` + `Retry-After` | Returning `503` |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — Forgetting `@Valid` on Nested Objects or Collections:**  
> `@Valid` on `CreateOrderRequest` does **not** automatically validate elements inside `List<OrderItemRequest>`. You must put `@Valid` on the `List` field itself, or invalid line items slip right through!

> **⚠️ Gotcha 2 — Missing `spring-boot-starter-validation`:**  
> Without `spring-boot-starter-validation` on the classpath, `@Valid` and `@NotNull` compile (if Jakarta API is present) or silently do nothing. Always verify with a `@WebMvcTest` asserting `400 Bad Request` on invalid payloads.

> **⚠️ Gotcha 3 — Leaking Internal Details in `ProblemDetail`:**  
> Never pass `ex.getMessage()` directly into `ProblemDetail` for unexpected exceptions (`DataIntegrityViolationException`, `SQLException`)—it exposes table names, constraints, and SQL snippets to attackers.

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip 1 — Why RFC 7807 `ProblemDetail` Matters:**  
> *"In Spring Boot 3, I standardize all API errors on RFC 7807 `ProblemDetail` via `@RestControllerAdvice`. Every client—mobile, web, or partner microservice—parses one predictable schema (`type`, `title`, `status`, `detail`, `errors`), while unexpected exceptions log full stack traces internally with the correlation ID and return a sanitized `500`."*

> **🎯 Interview Tip 2 — Making `POST /orders` Safe for Retries:**  
> *"Network timeouts after the server commits a `POST /orders` will cause clients to retry. We require an `Idempotency-Key` header, persist the key alongside the order creation in the same database transaction (or Redis lock + DB unique constraint), and return the original `201` response on duplicate keys."*
