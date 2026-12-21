# 05 — Angular Bug-Fixing Cheatsheet, Incident Playbooks & Interview Q&A

> **Tracker ID:** `NG-01`–`NG-04` *(Closing Synthesis)*  
> **Prerequisites:** [`01`](01-angular-core-mental-model.md) through [`04`](04-modern-angular-state-signals-and-ngrx.md)  
> **Pinned Stack:** Angular 18 / 19 (Standalone, Signals, `@if`/`@for`, `inject()`, `HttpInterceptorFn`, `OnPush`) · TypeScript 5.5 · RxJS 7.8 · NgRx (code-reading) · Spring Boot 3.4 `order-service`  
> **Target Depth:** Bug-fixing & code-reading fluency for a 14 YoE Senior/Staff Backend Engineer

---

## 1. Concept / Mental Model

As a backend-focused engineer jumping into an **Admin Order Dashboard** PR or production bug, you do not need to memorize CSS grid tricks—you need a **fast fault-isolation map** connecting what the user sees in the browser to what Spring Boot 3.4 (`order-service`) receives over HTTPS.

```text
  [1. Template & Signals / OnPush]  ──►  @if / @for(track) · computed() · input()/output()
                │
                ▼  (Event / Form / Route Param)
  [2. Component / Reactive Form]    ──►  form.getRawValue() · route.paramMap · takeUntilDestroyed()
                │
                ▼  (Calls @Injectable Service)
  [3. OrderService + RxJS Pipe]     ──►  .subscribe() / toSignal() · switchMap vs exhaustMap · catchError
                │
                ▼  (Outgoing XHR)
  [4. HttpInterceptorFn Pipeline]   ──►  authInterceptor (Bearer JWT) · errorInterceptor (ProblemDetail)
                │
                ▼  HTTPS + CORS Preflight (OPTIONS)
  [5. Spring Boot 3.4 order-service]
```

> **80/20 Diagnostic Rule:** Almost every frontend defect you touch maps to one of five boundaries: **(1) Cold `Observable` never subscribed**, **(2) Reference not replaced under `OnPush` / NgRx Reducer**, **(3) Wrong RxJS flattening operator or misplaced `catchError`**, **(4) Stale `route.snapshot` / `form.value`**, or **(5) `401` / CORS header mismatch between Angular and Spring Security**.

---

## 2. Master Angular Bug-Fixing Cheatsheet (`NG-01` – `NG-04`)

### 2.1 Templates, Components & DI (`NG-01`, `NG-02`)

| Area | Buggy Pattern | Why It Breaks | Clean Fix |
|------|---------------|---------------|-----------|
| **Template Calls** | `{{ formatOrderBadge(order) }}` | Re-runs on every Zone.js tick (mouse moves, timers, keystrokes) | Use a pure `@Pipe` or `computed(() => ...)` Signal |
| **HTML Attr vs Prop** | `<button disabled="false">` | String `"false"` is truthy in HTML! | Use property binding: `[disabled]="false"` |
| **Loop Identity** | `*ngFor="let o of orders"` or `track $index` | Destroys/rebuilds DOM rows on refresh; loses focus & scroll | `@for (o of orders(); track o.orderId)` / `trackBy` |
| **Child Input Mutation** | `this.order.status = 'CANCELLED'` | Mutates parent state directly; breaks `OnPush` & `ngOnChanges` | Use read-only `input()` Signal; emit `output()` event up |
| **Cold `Observable`** | `this.orderService.cancelOrder(id);` | `HttpClient` is lazy—zero network call is sent | `.subscribe()`, `\| async`, or `toSignal()` |
| **DI Shadowing** | `providers: [OrderService]` on a Component | Creates isolated child instance; shared state breaks silently | Remove from component `providers`; keep `providedIn: 'root'` |
| **Immutable HTTP** | `params.set('status', 'PAID')` | `HttpParams` & `HttpRequest` are immutable | Reassign `params = params.set(...)`; `req.clone(...)` |
| **Leak Prevention** | Long-lived `.subscribe()` on `valueChanges` | Keeps running after route exit → duplicate API calls & leaks | `takeUntilDestroyed()` / `takeUntilDestroyed(destroyRef)` |

### 2.2 RxJS, Routing, Forms, Signals & NgRx (`NG-02`, `NG-03`, `NG-04`)

| Area | Decision / Symptom | Root Cause / Rule | Actionable Fix |
|------|--------------------|-------------------|----------------|
| **RxJS Flattening** | Search vs Submit Button | `mergeMap` races on search; `switchMap` cancels rapid mutations | `switchMap` for **reads/search**; `exhaustMap` for **submit/cancel**; `concatMap` for **ordered writes** |
| **RxJS `catchError`** | Search stops working after one `500` | `catchError` placed on outer `Subject.pipe(...)` completes stream | Place `catchError` **inside** `switchMap(q => svc.get(q).pipe(catchError(...)))` |
| **Route Params** | `/orders/1` → `/orders/2` shows stale `1` | `route.snapshot` runs once; component instance is reused | Subscribe to `route.paramMap` or use `withComponentInputBinding()` + `input()` |
| **Reactive Forms** | Disabled email missing in `POST` body | `form.value` omits disabled `FormControl`s | Always submit `form.getRawValue()`; populate via `patchValue(dto)` |
| **Change Detection** | `200 OK` JSON received, UI stays frozen | `this.orders.push(x)` keeps same array reference under `OnPush` | Replace immutably: `this.orders.update(xs => [...xs, x])` |
| **Signals** | `NG0600` error inside `effect()` | Writing to signals inside `effect()` risks infinite loops | Replace `effect()` assignment with `computed()` |
| **`toSignal()`** | Type error `T \| undefined` or `NG0203` | `toSignal` emits `undefined` pre-emission & needs injection context | Pass `{ initialValue: [] }` and declare as class field |
| **NgRx Effects** | Feature stops loading after single `500` | `catchError` placed outside `switchMap` in `createEffect` | Move `catchError` inside `switchMap` and return `Failure` action |

---

## 3. UI-to-Spring Boot Production Incident Playbooks

### 3.1 60-Second Browser Triage Flow

```text
  1. Console Tab        ──► Check NG0xxx code (NG0100 / NG0200 / NG0203 / NG0302 / NG0600) or TypeError
  2. Network Tab        ──► Filter Fetch/XHR:
                            • No request fired?      -> Missing .subscribe() / guard blocked route
                            • OPTIONS failed / st 0? -> Spring Security CORS or un-CORSed 401
                            • 401 / 403?             -> authInterceptor skipped token or expired JWT
                            • 200 OK, wrong screen?  -> JSON field mismatch (snake_case vs camelCase)
  3. Angular DevTools   ──► Inspect Component Tree (inputs/signals), OnPush, Profiler re-renders
  4. Redux DevTools     ──► (If NgRx) Trace Action -> Reducer diff -> Effect Failure action
```

### 3.2 Common Production Bugs & Root Causes

| Production Symptom | Likely Root Cause | Immediate Diagnosis & Fix |
|--------------------|-------------------|---------------------------|
| **1. "Clicked Cancel Order, nothing happens—Network tab is empty"** | Either `orderService.cancelOrder(id)` wasn't `.subscribe()`d, or `exhaustMap` is stuck because an earlier inner observable never completed/errored properly. | Verify `.subscribe()` (or `takeUntilDestroyed()`), and ensure inner HTTP/error paths complete cleanly. |
| **2. "Console screams CORS error, yet `CorsConfigurationSource` is configured on Spring Boot"** | Spring Security rejected `OPTIONS` preflight (`401`/`403`) *before* CORS headers were written, OR an unhandled `401` bypassed CORS filters. Browser masks `401` as `status: 0` CORS error! | Ensure `.cors(Customizer.withDefaults())` is enabled in `SecurityFilterChain` and `HttpMethod.OPTIONS` is permitted; inspect `OPTIONS` response headers in Network tab. |
| **3. "User clicks Order #102 from Order #101 sidebar, URL changes to `/orders/102`, screen still shows #101"** | `OrderDetailComponent` read `this.route.snapshot.paramMap.get('orderId')` in `ngOnInit()`. Angular reuses the active component instance on same-route parameter changes. | Switch to `this.route.paramMap.pipe(switchMap(...))` or enable `withComponentInputBinding()` and bind `orderId = input.required<string>()`. |
| **4. "Live order search randomly shows results for an older keystroke"** | Developer used `mergeMap` instead of `switchMap` on `valueChanges`—first slow query resolved *after* second fast query. | Replace `mergeMap` with `debounceTime(300)` + `distinctUntilChanged()` + `switchMap(...)`. |
| **5. "After one Spring Boot `500` error, typing in the search filter never triggers HTTP calls again"** | `catchError(...)` was placed on the outer `search$` / NgRx `actions$` stream instead of inside `switchMap(...)`, completing the outer subscription permanently. | Move `catchError` **inside** the `switchMap` inner observable and return `of([])` or `OrdersActions.loadOrdersFailure(...)`. |
| **6. "`POST /api/v1/orders` returns `400 Bad Request`: `customerEmail must not be blank`, even though email is visible on screen"** | The email `FormControl` was disabled (`readonly` logic via `.disable()`), and the submit handler sent `this.form.value` (which silently strips disabled fields!). | Change `this.form.value` to `this.form.getRawValue()`. |
| **7. "Order row updates in memory/Redux DevTools, but table row in UI stays stale"** | Component uses `ChangeDetectionStrategy.OnPush` (or NgRx selector memoization), and code mutated an array/object in-place (`orders.push(o)` or `state.orders[0].status = ...`). | Clone immutably (`[...orders, o]`, `{ ...order, status }`) or store state in a Signal (`orders.update(...)`). |
| **8. "Console logs `NG0100: ExpressionChangedAfterItHasBeenCheckedError` in dev mode"** | Component mutated a template-bound field synchronously inside `ngAfterViewInit()` or inside a template getter/method. | Initialize state in `ngOnInit()`, derive values via `computed()`, or avoid side effects during template evaluation. |

---

## 4. Practical Interview Q&A (14 YoE Backend Engineer Calibration)

### Q1 (`NG-01`–`NG-04`): "You're primarily a Java/Spring backend engineer—how comfortable are you jumping into an Angular PR or fixing a UI bug?"
- **Strong Answer:** *"I'm honest about my lane: I don't architect CSS design systems from scratch, but I am fully comfortable reading Angular components/services, reviewing full-stack API integration PRs, and fixing bugs end-to-end. I understand Angular's unidirectional component model (Standalone components, `input()`/`output()`, Signals, `@if`/`@for`), hierarchical DI (`inject()`), `HttpClient` functional interceptors, Reactive Forms, `OnPush` change detection, and the core RxJS operators (`switchMap`, `exhaustMap`, `catchError`, `takeUntilDestroyed`) that govern how Angular talks to Spring Boot."*

### Q2 (`NG-02`, `NG-03`): "A user reports: 'I clicked Cancel Order and nothing happened—no spinner, no toast, no state change.' How do you triage this?"
- **Strong Answer:** *"I triage from the Network boundary outward in Chrome DevTools:*
  1. *First, check the **Network tab**: if **no request** fired, I look for a missing `.subscribe()` on a cold `HttpClient` `Observable`, a blocked form validation check, or an `exhaustMap` stuck on an incomplete inner stream.*
  2. *If **`OPTIONS` or `POST` failed with `status: 0` / CORS / `401`**, I inspect `authInterceptor` (missing `Bearer` token or dropped `req.clone()`) and Spring Security's `CorsConfigurationSource` / `OPTIONS` preflight rules.*
  3. *If **Spring Boot returned `200 OK`** yet the screen didn't update, I check for in-place array/object mutation breaking `OnPush` change detection, component-level `providers: [OrderService]` shadowing the singleton state, or a stale `route.snapshot` read."*

### Q3 (`NG-02`): "Explain `switchMap` vs `mergeMap` vs `concatMap` vs `exhaustMap` with concrete UI-to-Spring Boot examples."
- **Strong Answer:** *"All four flatten an outer stream into inner `HttpClient` observables, differing in concurrency and cancellation:*
  - *`switchMap` **cancels** the previous in-flight XHR when a new value arrives—ideal for typeahead search or filter dropdowns (`GET /api/v1/orders?status=...`) so stale responses never overwrite newer ones.*
  - *`exhaustMap` **ignores** new triggers while an inner call is in flight—ideal for `POST /cancel` or Submit buttons to prevent double-clicks (alongside backend idempotency keys).*
  - *`concatMap` **queues** calls sequentially in strict FIFO order—use when step 2 depends on step 1 completing.*
  - *`mergeMap` runs calls **concurrently** without cancelling—useful for independent parallel batch calls where order doesn't matter, dangerous for search because responses can arrive out of order."*

### Q4 (`NG-02`, `NG-03`): "Why did our Angular dashboard report a CORS error in Console even though we configured CORS in Spring Boot?"
- **Strong Answer:** *"Two common reasons: (1) Spring Security intercepted the browser's `OPTIONS` preflight request before the CORS filter ran and returned `401`/`403` without `Access-Control-Allow-Origin` headers, or (2) the actual request failed with `401`/`500` on an un-CORSed filter/gateway path. Whenever a browser sees a non-2xx/preflight failure lacking CORS headers, it hides the status code and logs a generic CORS error (`status: 0`). Checking the `OPTIONS` request and response headers in the Network tab immediately proves whether it's Spring Security ordering or Gateway config."*

### Q5 (`NG-03`, `NG-04`): "How does `ChangeDetectionStrategy.OnPush` work, and why do backend engineers often break it?"
- **Strong Answer:** *"Under `Default`, Zone.js walks the entire component tree on every async event. `OnPush` skips checking a component subtree unless an `@Input()`/`input()` **object reference** changes, a DOM event originates inside that subtree, an `| async` pipe or Signal updates, or `markForCheck()` is called. Backend engineers used to Java `List.add()` often mutate `this.orders.push(newOrder)` in-place; the array reference remains identical (`===`), so `OnPush` skips re-rendering. Replacing references immutably (`[...orders, newOrder]`) or using Signals fixes it cleanly."*

### Q6 (`NG-04`): "When reading an Angular 18/19 codebase, how do Signals compare to `BehaviorSubject` and NgRx?"
- **Strong Answer:** *"Signals (`signal()`, `computed()`, `effect()`) are synchronous, fine-grained reactive primitives built into Angular—zero `.subscribe()` leak risk, automatic memoization in `computed()`, and direct compatibility with `OnPush`/zoneless rendering. `BehaviorSubject` still dominates Angular 12–17 services and integrates naturally with RxJS pipelines (and bridges cleanly into modern components via `toSignal()`/`toObservable()`). NgRx adds strict Redux indirection (`Actions`, `Reducers`, `Selectors`, `Effects`) justified only in large multi-team apps needing global state traceability and Redux DevTools replay."*

---

## 5. ⚠️ Gotchas (Top Cross-Cutting Angular Traps)

> **⚠️ Gotcha 1 — Runtime Error Code Quick-Decoder:**  
> - `NG0100`: Template expression changed after check (mutated state in `ngAfterViewInit()` or template method).  
> - `NG0200`: Circular DI (often `AuthInterceptor` → `AuthService` → `HttpClient` → `AuthInterceptor`).  
> - `NG0203`: `inject()` or `toSignal()` called outside an injection context (e.g., inside `ngOnInit()` or `(click)`).  
> - `NG0302` / `NG8001`: Missing pipe/component in standalone `@Component({ imports: [...] })`.  
> - `NG0600`: Writing to a Signal inside `effect()` (use `computed()` instead).

> **⚠️ Gotcha 2 — Never Trust Frontend Validation or `exhaustMap` Alone for Financial Safety:**  
> UI validation (`Validators.email`) and `exhaustMap` double-click guards improve UX, not security or data integrity. Anyone can replay `POST /api/v1/orders/{id}/cancel` via `curl`—your Spring Boot backend must still enforce Bean Validation, `@PreAuthorize`, state-machine guards, and `Idempotency-Key` deduplication.

---

## 6. 🎯 Interview Tips (Backend-First Positioning on Frontend Questions)

> **🎯 Interview Tip 1 — Don't Pretend to Be a Frontend Specialist; Show Full-Stack Ownership:**  
> *"Frame your Angular fluency around **unblocking delivery and diagnosing end-to-end incidents**: reading component/service PRs, aligning TypeScript DTOs and `ProblemDetail` contracts with Spring Boot, catching RxJS/CORS/change-detection bugs quickly, and collaborating cleanly with frontend engineers."*

> **🎯 Interview Tip 2 — Anchor Every Angular Answer in Backend Contracts:**  
> *"When asked about Angular forms, interceptors, or RxJS, connect back to the Spring Boot boundary—e.g., matching `NonNullableFormBuilder` with Java `record` DTOs, propagating `Idempotency-Key` and `Authorization: Bearer` headers in `HttpInterceptorFn`, and handling RFC 7807 `ProblemDetail` payloads uniformly across the UI."*
