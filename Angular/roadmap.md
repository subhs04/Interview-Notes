# Angular Basics (Bug-Fixing Depth) — Topic Roadmap

> **Folder:** `Angular/`  
> **Tracker IDs:** `NG-01` through `NG-04`  
> **Target Depth:** **Bug-Fixing & Code-Reading Level** for a 14 YoE Senior/Staff Backend Engineer (Java/Spring). Designed to quickly read existing Angular templates/TypeScript services, diagnose UI-to-API integration bugs, fix RxJS subscription/change-detection defects, and answer practical full-stack collaboration questions — **not** frontend design-system architecture or CSS animation mastery.

---

## 1. Pinned Versions & Reference Stack

All code snippets, template examples, RxJS pipes, and signal patterns in this topic target modern Angular while calling out legacy patterns still widespread in enterprise codebases:

| Component | Pinned Version | Notes (Modern vs. Legacy You Will Read in Prod) |
|-----------|---------------|-------------------------------------------------|
| **Angular** | Angular 18 / 19 | **Modern default:** Standalone Components, Signals (`input()`, `output()`, `signal()`, `computed()`), new built-in control flow (`@if`, `@for` with mandatory `track`). **Legacy notes included:** `NgModule`s, `@Input()`/`@Output()`, `*ngIf`/`*ngFor` |
| **TypeScript** | TypeScript 5.5 | Strict null checks (`strictNullChecks`), `readonly`, typed `HttpClient` responses, `interface` vs `type` for API DTOs |
| **RxJS** | RxJS 7.8 | `Observable`, `Subject`, `BehaviorSubject`, `pipe()` operators (`map`, `switchMap`, `catchError`, `tap`), `takeUntilDestroyed()` / `async` pipe |
| **Backend Integration** | Spring Boot 3.4 `order-service` REST API | `HttpClient` (`provideHttpClient(withInterceptors([...]))`), functional `HttpInterceptorFn`, JWT `Authorization` header, RFC 7807 `ProblemDetail` error handling |

---

## 2. Locked Scope

### 🔴 Must-Know (In Scope — Bug-Fixing Core)
- **NG-01 — Angular Core Mental Model:**
  - Component anatomy (`@Component` decorator, selector, template, styles) and how Angular compiles templates.
  - Template Data Binding (`{{ interpolation }}`, `[property]="expr"`, `(event)="handler($event)"`, `[(ngModel)]="twoWay"`).
  - Component communication: `@Input()` / `@Output()` (classic) vs signal-based `input()` / `output()` (Angular 17.1+/18/19).
  - Lifecycle hooks (`ngOnChanges`, `ngOnInit`, `ngAfterViewInit`, `ngOnDestroy`) and modern `DestroyRef`.
  - **Standalone Components** (`standalone: true` — default in Angular 19) vs legacy **`NgModule`** (`declarations`, `imports`, `exports`, `providers`) you still encounter in older enterprise apps.
  - Built-in control flow (**`@if` / `@for ... track`**) vs legacy structural directives (**`*ngIf` / `*ngFor` + `trackBy`**).
  - Classic template bugs: mutating `@Input()`, calling non-trivial methods in `{{ ... }}`, missing `track`, `ExpressionChangedAfterItHasBeenCheckedError` (`NG0100`).
- **NG-02 — Services, DI, `HttpClient`, Interceptors & RxJS Basics:**
  - Hierarchical Dependency Injection (`@Injectable({ providedIn: 'root' })`, `inject()` vs constructor injection, component-level `providers` accidental duplicate-instance bug).
  - `HttpClient` typed calls (`GET`, `POST`, `HttpParams`, `observe: 'response'`), `provideHttpClient(withInterceptors(...))`.
  - Functional `HttpInterceptorFn` (attaching JWT Bearer tokens, handling `401` refresh/redirect, mapping `ProblemDetail` errors) vs legacy `class implements HttpInterceptor`.
  - RxJS 7.8 essentials for reading/fixing backend calls: cold vs hot observables, `Observable` vs `Promise` (nothing executes until `.subscribe()` or `async` pipe!), `pipe()` (`map`, `tap`, `catchError`, `switchMap` vs `mergeMap` vs `concatMap` vs `exhaustMap`), `BehaviorSubject`, and fixing memory leaks (`async` pipe, `takeUntilDestroyed()`, `unsubscribe()`).
- **NG-03 — Routing, Forms, Change Detection & Debugging Bugs:**
  - Angular Router: `Routes`, route params (`ActivatedRoute` / `withComponentInputBinding()`), query params, `RouterLink`, lazy loading (`loadComponent` / `loadChildren`), functional route guards (`CanActivateFn`).
  - Forms: **Reactive Forms** (`FormGroup`, `FormControl`, `FormBuilder`, `Validators`, `.valueChanges`) vs **Template-Driven Forms** (`[(ngModel)]`, `FormsModule` pitfalls).
  - Change Detection mental model: Zone.js (`Default` vs `OnPush`) vs Zoneless/Signals direction; why mutating an array in-place fails under `OnPush`.
  - Practical Debugging Workflow: Chrome DevTools Network/Console + **Angular DevTools** extension (component tree, input/signal inspection, profiler) and decoding top runtime errors (`NG0100`, `NG0200` circular DI, `NG0302` missing pipe/import, CORS vs 401/403).

### 🟡 Good-to-Have (Focused, High-Level Awareness)
- **NG-04 — Modern Angular State Concepts (Signals & NgRx Overview):**
  - Angular Signals (`signal()`, `computed()`, `effect()`, `toSignal()` / `toObservable()` RxJS interop) — reading modern components cleanly.
  - NgRx high-level mental model (Store, Actions, Reducers, Selectors, Effects — Redux flow) strictly so you can trace state flow and fix a broken effect/selector without memorizing boilerplate.

### ⛔ Explicitly Out of Scope
- Custom structural directives, custom `ControlValueAccessor` libraries, or Angular CDK internals
- CSS architecture, Tailwind/SCSS theming, responsive layouts, or Angular Material styling minutiae
- NgRx Entity / ComponentStore / SignalStore deep boilerplate authoring
- Angular SSR / Hydration, Webpack/esbuild builder plugin internals, or Jest/Cypress frontend test authoring

---

## 3. Shared Domain Model

Every component, service, interceptor, route, form, and signal example in `Angular/notes/` uses the **Admin Order Dashboard** frontend calling our Spring Boot 3.4 `order-service` REST API (`GET /api/v1/orders`, `GET /api/v1/orders/{orderId}`, `POST /api/v1/orders/{orderId}/cancel`):

```text
  Browser (Angular 18/19 Admin Order Dashboard)
  ├── app.routes.ts          ('/orders' -> OrderListComponent, '/orders/:id' -> OrderDetailComponent)
  ├── auth.interceptor.ts    (AuthInterceptor: attaches Bearer JWT + handles 401 / ProblemDetail)
  ├── order.service.ts       (OrderService: HttpClient + RxJS pipes + signal/BehaviorSubject cache)
  └── features/orders/
      ├── OrderFilterForm    (Reactive Form: status, customerEmail, dateRange -> query params)
      ├── OrderListComponent (Standalone: @for orders, @if loading/error, pagination, cancel action)
      └── OrderDetailComponent (Standalone: input() / route param orderId, items, audit timeline)
                 │
                 ▼  HTTPS + JSON (JWT Bearer + CORS)
  Spring Boot 3.4 `order-service` REST API (`/api/v1/orders`)
```

**Why this domain works well:**
- Directly mirrors the Spring Boot `order-service` backend used across `Spring/`, `Security and Testing/`, and `Cloud and DevOps/`.
- Covers every real bug-fixing touchpoint a backend engineer hits when jumping into a frontend PR: CORS/401 interceptor bugs, unsubscribed `OrderService` streams, `OrderFilterForm` double-API calls (`switchMap`), `OrderListComponent` missing `track` or `OnPush` array-mutation bugs, and `OrderDetailComponent` stale route parameter subscriptions.

---

## 4. Planned Note List (Ordered by Learning Dependency)

| # | Tracker ID | File | Concept Cluster | Prerequisites | Priority | Status |
|---|------------|------|----------------|---------------|----------|--------|
| 01 | `NG-01` | `notes/01-angular-core-mental-model.md` | Components, Templates & Data Binding (`{{}}`, `[]`, `()`, `[()]`), `@Input`/`@Output` vs `input()`/`output()`, Lifecycle Hooks, Standalone vs `NgModule`, `@if`/`@for` vs `*ngIf`/`*ngFor` | None | 🔴 Must-Know | Drafted |
| 02 | `NG-02` | `notes/02-services-di-httpclient-interceptors-and-rxjs.md` | Hierarchical DI & `inject()`, `HttpClient`, Functional `HttpInterceptorFn` (JWT/401/CORS), RxJS 7.8 (`Observable`, `switchMap`/`exhaustMap`/`catchError`, `BehaviorSubject`, memory leak fixes) | `01` | 🔴 Must-Know | Not Started |
| 03 | `NG-03` | `notes/03-routing-forms-change-detection-and-debugging.md` | Router (params, lazy loading, guards), Reactive vs Template Forms, Change Detection (`Default` vs `OnPush`), Angular DevTools & Runtime Error Playbook (`NG0100`/`NG0200`) | `01`, `02` | 🔴 Must-Know | Not Started |
| 04 | `NG-04` | `notes/04-modern-angular-state-signals-and-ngrx.md` | Angular Signals (`signal`, `computed`, `effect`, `toSignal`) & High-Level NgRx Flow (Actions, Reducers, Selectors, Effects) for Code Reading | `01`, `02`, `03` | 🟡 Good-to-Have | Not Started |
| 05 | `NG-01`–`NG-04` | `notes/05-patterns-and-interview-qa.md` | Angular Bug-Fixing Cheatsheet, UI-to-Spring Boot Incident Playbooks & Practical Interview Q&A | `01`–`04` | 🔴 Must-Know | Not Started |
