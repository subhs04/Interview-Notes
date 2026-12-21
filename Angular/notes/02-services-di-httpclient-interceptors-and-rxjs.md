# 02 — Services, Dependency Injection, `HttpClient`, Interceptors & RxJS

> **Tracker ID:** `NG-02`  
> **Prerequisites:** [`NG-01`](01-angular-core-mental-model.md)  
> **Pinned Stack:** Angular 18 / 19 (`inject()`, `provideHttpClient`, `HttpInterceptorFn`, `takeUntilDestroyed`) · RxJS 7.8 · Spring Boot 3.4 `order-service`  
> **Target Depth:** Bug-fixing & code-reading fluency for a 14 YoE backend engineer

---

## 1. Concept / Mental Model

If Angular Components are your **Controller/ViewModel**, Angular Services (`@Injectable`) are your **Spring `@Service` / `@Repository` client layer**—holding shared state, calling backend REST APIs via `HttpClient`, and encapsulating RxJS streams.

Three mental models unlock 90% of Angular service and API-integration bugs:

1. **Hierarchical DI (Not Flat Like Spring's `ApplicationContext`):**
   - In Spring, beans are singletons in one `ApplicationContext` unless scoped otherwise.
   - In Angular, injectors form a **tree** mirroring the component tree (`EnvironmentInjector` at root → `NodeInjector` per component). Putting a service in a component's `providers: [OrderService]` creates a **brand-new isolated instance** for that component subtree, silently breaking shared state!
2. **`HttpClient` Returns Cold, Lazy `Observable`s (Not Eager `Promise`s):**
   - Calling `this.http.get('/api/v1/orders')` does **nothing**—no network call appears in Chrome DevTools—until someone subscribes (`.subscribe()` or `| async` pipe or `toSignal()`).
3. **Functional Interceptors Are Angular's `OncePerRequestFilter` / `ClientHttpRequestInterceptor`:**
   - Every outgoing `HttpClient` request passes through an ordered interceptor pipeline before hitting the Spring Boot backend, and every response/error flows back in reverse order.

```text
  OrderListComponent ──(calls)──► OrderService (@Injectable providedIn: 'root')
                                       │
                                       ▼  http.get<OrderSummary[]>('/api/v1/orders')
                         ┌─────────────────────────────────────┐
                         │  HttpClient Interceptor Pipeline     │
                         │  1. authInterceptor (adds JWT)       │
                         │  2. errorInterceptor (401 / Problem) │
                         └─────────────┬───────────────────────┘
                                       │  HTTPS + JSON (only AFTER .subscribe()!)
                                       ▼
                         Spring Boot 3.4 `order-service`
```

---

## 2. How It Works (Internals & Mechanics)

### 2.1 Hierarchical Dependency Injection & `inject()`

Angular resolves dependencies by walking **up** the injector tree from the requesting component toward the root:

```text
  EnvironmentInjector (Root)  ◄── @Injectable({ providedIn: 'root' }) -> App-wide Singleton
         ▲
         │ (walks up if not found locally)
  OrderListComponent (NodeInjector)
     providers: []            ◄── Empty = reuses Root singleton!
         ▲
         │
  OrderDetailCardComponent
     providers: [OrderService] ◄── TRAP! Shadows root with a NEW private instance!
```

**`inject()` Function vs. Constructor Injection:**
- **Modern (Angular 14–19):** `private readonly http = inject(HttpClient);` as a class field initializer. Cleaner inheritance (no `super(...)` boilerplate) and works inside **functional guards and functional interceptors** where no class constructor exists.
- **Legacy / Classic:** `constructor(private readonly http: HttpClient) {}`. Still valid and common.
- **Injection Context Rule:** `inject()` **only** works synchronously during class construction, field initialization, or inside a functional guard/interceptor/factory. Calling `inject()` inside `ngOnInit()` or a `setTimeout()` throws **`NG0203: inject() must be called from an injection context`**.

---

### 2.2 `HttpClient` & Functional Interceptors (`HttpInterceptorFn`)

In Angular 15–19 standalone apps, `HttpClient` is registered once in `app.config.ts`:
- `provideHttpClient(withInterceptors([authInterceptor, errorInterceptor]))`
- *(Legacy `NgModule` apps import `HttpClientModule` in `AppModule` and register `{ provide: HTTP_INTERCEPTORS, useClass: AuthInterceptor, multi: true }`.)*

**Interceptor Execution Order:**
- **Request phase:** Runs in registration order (`authInterceptor` → `errorInterceptor` → network).
- **Response/Error phase:** Unwinds in **reverse** order (network → `errorInterceptor` → `authInterceptor` → component `.subscribe()`).
- **Immutability Rule:** `HttpRequest` is immutable (like `ServerHttpRequest`). You **must** clone it (`req.clone({ setHeaders: { Authorization: ... } })`) and pass the clone to `next(clonedReq)`.

---

### 2.3 RxJS 7.8 Essentials for Reading & Fixing Backend Calls

#### `Observable` vs `Promise` (Why Spring Devs Get Caught Off-Guard)

| Dimension | `Promise<T>` | `Observable<T>` (RxJS) | Bug Impact |
|-----------|--------------|------------------------|------------|
| **Execution** | **Eager** — starts immediately when created | **Lazy (Cold)** — does **nothing** until `.subscribe()` | Calling `orderService.cancelOrder(id)` without `.subscribe()` sends **zero HTTP requests**! |
| **Multiplicity** | Single value (or error) | `0..N` values over time (HTTP emits 1 + completes; `Router.events` / `valueChanges` never complete) | Long-lived streams **leak memory** unless unsubscribed |
| **Cancellation** | Not natively cancellable | `.unsubscribe()` (or `switchMap`) aborts in-flight XHR! | Prevents stale search results overwriting newer results |
| **Composition** | `.then()` / `async-await` | `.pipe(op1(), op2())` declarative stream operators | Error handling (`catchError`) happens inside `.pipe()` |

#### `Subject` vs `BehaviorSubject` (Shared Reactive State)

| Type | Initial Value? | Late Subscriber Gets... | Common Usage in Admin Dashboard |
|------|---------------|------------------------|---------------------------------|
| **`Subject<T>`** | No | Only values emitted **after** subscribing | One-off event bus / `destroy$` notifier |
| **`BehaviorSubject<T>`** | **Yes (required)** | **Immediately** receives the latest cached value, then future updates | Caching current user, active filter state, or loaded orders (`ordersSubject.value` gives sync read) |

> Always expose `.asObservable()` (`readonly orders$ = this.ordersSubject.asObservable();`) so components cannot call `.next()` directly and corrupt service state.

#### Essential `pipe()` Operators & Higher-Order Mapping (The Big 4)

1. **`map(res => ...)`:** Transforms emitted values (like Java `Stream.map`).
2. **`tap(res => ...)`:** Side effects (logging, setting `isLoading` signal) without altering the stream.
3. **`catchError(err => ...)`:** Catches upstream errors. Must return a fallback `Observable` (`of([])`) or rethrow via `throwError(() => err)`.
4. **Flattening Operators (`*Map`) — When One Stream Triggers an HTTP Call:**

```text
  User types "ORD-1" then "ORD-12" rapidly (2 requests):
  ──────────────────────────────────────────────────────────────────────
  switchMap  : Cancels "ORD-1" XHR in-flight! Only keeps "ORD-12"   [Search / Filters]
  mergeMap   : Fires both in parallel; emits in whichever order done [Independent deletes]
  concatMap  : Queues "ORD-12" until "ORD-1" finishes (FIFO order)  [Ordered updates]
  exhaustMap : Ignores "ORD-12" while "ORD-1" is still in-flight!   [Login / Cancel Button]
```

#### Memory Leaks & Subscription Lifecycle

- **`HttpClient` calls** emit once and **auto-complete**, so they don't leak memory on their own—*though cancelling via `takeUntilDestroyed()` avoids running callbacks on an already-destroyed component*.
- **Infinite streams** (`form.valueChanges`, `route.paramMap`, `interval()`, `BehaviorSubject`, WebSockets) **never complete** and **will leak memory + execute duplicate handlers** every time the user navigates away and back.
- **3 Clean Fixes:**
  1. **`| async` pipe in HTML** *(best when rendering directly in template; auto-subscribes & unsubscribes)*.
  2. **`takeUntilDestroyed(this.destroyRef)`** *(Angular 16+; best in `.ts` files)*.
  3. **Legacy `Subject<void>` + `takeUntil(this.destroy$)` in `ngOnDestroy()`** *(common in pre-Angular 16 code)*.

---

## 3. Practical Code Examples (Admin Order Dashboard)

### 3.1 App Config + Functional `HttpInterceptorFn` (JWT + `ProblemDetail` Error Handling)

```typescript
// app.config.ts
import { ApplicationConfig } from '@angular/core';
import { provideHttpClient, withInterceptors } from '@angular/common/http';
import { provideRouter } from '@angular/router';
import { authInterceptor } from './core/auth.interceptor';
import { errorInterceptor } from './core/error.interceptor';
import { routes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter(routes),
    provideHttpClient(withInterceptors([authInterceptor, errorInterceptor]))
  ]
};
```

```typescript
// core/auth.interceptor.ts (Modern functional HttpInterceptorFn)
import { HttpInterceptorFn } from '@angular/common/http';
import { inject } from '@angular/core';
import { AuthService } from './auth.service';

export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const token = inject(AuthService).getAccessToken();

  // Only attach Bearer token to our backend API, never leak JWT to third-party URLs
  if (!token || !req.url.startsWith('/api/')) {
    return next(req);
  }

  // HttpRequest is immutable -> must clone!
  const authReq = req.clone({
    setHeaders: { Authorization: `Bearer ${token}` }
  });
  return next(authReq);
};
```

```typescript
// core/error.interceptor.ts (Handles Spring Boot 401 & RFC 7807 ProblemDetail)
import { HttpErrorResponse, HttpInterceptorFn } from '@angular/common/http';
import { inject } from '@angular/core';
import { Router } from '@angular/router';
import { catchError, throwError } from 'rxjs';

export interface ProblemDetail {
  title: string;
  status: number;
  detail?: string;
}

export const errorInterceptor: HttpInterceptorFn = (req, next) => {
  const router = inject(Router);

  return next(req).pipe(
    catchError((err: HttpErrorResponse) => {
      if (err.status === 401) {
        // Session expired -> redirect to login (avoid infinite loop if already /auth/login)
        router.navigate(['/login']);
      }
      // Extract Spring Boot 3.x ProblemDetail message for UI toast/banner
      const problem = err.error as ProblemDetail | undefined;
      const message = problem?.detail ?? problem?.title ?? `HTTP ${err.status} error`;
      return throwError(() => new Error(message));
    })
  );
};
```

### 3.2 `OrderService` (`providedIn: 'root'`, Typed `HttpClient`, `BehaviorSubject` Cache)

```typescript
// features/orders/order.service.ts
import { HttpClient, HttpParams } from '@angular/common/http';
import { Injectable, inject } from '@angular/core';
import { BehaviorSubject, Observable, catchError, map, of, tap } from 'rxjs';

export interface OrderSummary {
  readonly orderId: string;
  readonly customerEmail: string;
  readonly totalAmount: number;
  readonly status: 'PENDING' | 'PAID' | 'CANCELLED';
  readonly createdAt: string;
}

@Injectable({ providedIn: 'root' }) // App-wide singleton (tree-shakeable)
export class OrderService {
  private readonly http = inject(HttpClient);
  private readonly baseUrl = '/api/v1/orders';

  // Private mutable state; public read-only stream
  private readonly ordersSubject = new BehaviorSubject<OrderSummary[]>([]);
  readonly orders$ = this.ordersSubject.asObservable();

  getOrders(status?: string): Observable<OrderSummary[]> {
    let params = new HttpParams();
    if (status?.trim()) {
      params = params.set('status', status.trim()); // HttpParams is ALSO immutable!
    }

    return this.http.get<OrderSummary[]>(this.baseUrl, { params }).pipe(
      tap((orders) => this.ordersSubject.next(orders)), // Update shared cache
      catchError((err) => {
        console.error('Failed to fetch orders:', err.message);
        return of([]); // Fallback keeps stream alive instead of crashing subscribers
      })
    );
  }

  cancelOrder(orderId: string): Observable<void> {
    return this.http.post<void>(`${this.baseUrl}/${orderId}/cancel`, {});
  }

  // Example reading full HttpResponse (e.g., X-Total-Count pagination header)
  getOrdersPage(page: number, size: number) {
    const params = new HttpParams().set('page', page).set('size', size);
    return this.http
      .get<OrderSummary[]>(this.baseUrl, { params, observe: 'response' })
      .pipe(
        map((resp) => ({
          items: resp.body ?? [],
          totalCount: Number(resp.headers.get('X-Total-Count') ?? 0)
        }))
      );
  }
}
```

### 3.3 Preventing Memory Leaks & Double-Submit Bugs in Component

```typescript
// Using DestroyRef + takeUntilDestroyed() + exhaustMap
import { Component, DestroyRef, OnInit, inject } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { Subject, exhaustMap, switchMap, debounceTime, distinctUntilChanged } from 'rxjs';
import { OrderService } from './order.service';

@Component({ selector: 'app-order-actions', standalone: true, template: `...` })
export class OrderActionsComponent implements OnInit {
  private readonly orderService = inject(OrderService);
  private readonly destroyRef = inject(DestroyRef);

  private readonly search$ = new Subject<string>();
  private readonly cancelClicks$ = new Subject<string>();

  ngOnInit(): void {
    // 1. Live search: switchMap cancels stale HTTP calls if user keeps typing
    this.search$.pipe(
      debounceTime(300),
      distinctUntilChanged(),
      switchMap((status) => this.orderService.getOrders(status)),
      takeUntilDestroyed(this.destroyRef) // Auto-unsubscribes when component is destroyed!
    ).subscribe();

    // 2. Cancel button: exhaustMap ignores frantic double-clicks while POST /cancel is in flight
    this.cancelClicks$.pipe(
      exhaustMap((orderId) => this.orderService.cancelOrder(orderId)),
      takeUntilDestroyed(this.destroyRef)
    ).subscribe(() => this.orderService.getOrders().subscribe());
  }

  onSearchInput(term: string): void { this.search$.next(term); }
  onCancelClick(orderId: string): void { this.cancelClicks$.next(orderId); }
}
```

---

## 4. Trade-offs & Comparisons

### 4.1 Higher-Order Mapping Operators (`switchMap` vs `mergeMap` vs `concatMap` vs `exhaustMap`)

| Operator | When New Outer Value Arrives While Inner HTTP Call Is Running | Classic Bug If You Pick the Wrong One | Ideal Use Case |
|----------|---------------------------------------------------------------|---------------------------------------|----------------|
| **`switchMap`** | **Cancels** previous inner observable, starts new one | **Data loss** on `POST`/`DELETE` if user clicks two different rows quickly! | Typeahead search, filter changes, route param reads (`GET`) |
| **`mergeMap`** | Runs **concurrently** (no limit by default) | **Race condition** on search: slow older response overwrites newer response! | Independent parallel batch requests (no ordering needed) |
| **`concatMap`** | **Queues** inner observables strictly sequentially | UI feels sluggish if previous request hangs | Sequential mutations where order matters (step 1 → step 2) |
| **`exhaustMap`** | **Ignores** new outer emissions until current inner completes | Ignored updates if used on a search input! | Login button, "Cancel Order" / "Submit Payment" double-click guard |

### 4.2 Legacy vs Modern Patterns You Will See in Code Reviews

| Concept | Legacy Pattern (Angular ≤ 15) | Modern Pattern (Angular 16–19) |
|---------|-------------------------------|--------------------------------|
| **DI** | `constructor(private svc: OrderService)` | `private readonly svc = inject(OrderService);` |
| **HTTP Setup** | `HttpClientModule` in `AppModule` | `provideHttpClient(withInterceptors([...]))` |
| **Interceptors** | `@Injectable() class AuthInterceptor implements HttpInterceptor` | `export const authInterceptor: HttpInterceptorFn = (req, next) => ...` |
| **Unsubscribe** | `destroy$ = new Subject<void>(); ... takeUntil(this.destroy$)` in `ngOnDestroy()` | `takeUntilDestroyed()` / `takeUntilDestroyed(this.destroyRef)` |

---

## 5. ⚠️ Gotchas (Top Service, Interceptor & RxJS Bugs)

> **⚠️ Gotcha 1 — Forgetting `.subscribe()` (The "Why Is Nothing in the Network Tab?" Bug):**  
> Writing `this.orderService.cancelOrder(id);` without `.subscribe()` does **not** send an HTTP request. `Observable`s are lazy! Conversely, subscribing **twice** to the same `http.get()` observable fires **two** HTTP requests unless shared with `shareReplay(1)` or stored in a `BehaviorSubject`/Signal.

> **⚠️ Gotcha 2 — Accidental Component-Level `providers: [OrderService]`:**  
> If a developer adds `providers: [OrderService]` on `OrderListComponent` while `OrderService` already has `providedIn: 'root'`, `OrderListComponent` and its children get a **separate private instance** of `OrderService` with an empty `ordersSubject`—so updates in the header or sibling components never appear!

> **⚠️ Gotcha 3 — `HttpParams` & `HttpHeaders` Are Immutable (Just Like `HttpRequest`):**  
> Writing `params.set('status', 'PAID')` without reassigning `params = params.set(...)` silently discards the query parameter! Always reassign `params = params.set(...)`.

> **⚠️ Gotcha 4 — Putting `catchError` on the Outer Stream Instead of Inner `switchMap`:**  
> In `search$.pipe(switchMap(...), catchError(...))`, when the HTTP call returns `500`, `catchError` **completes and kills `search$`**—subsequent typing in the search box stops working forever! **Fix:** Put `catchError` **inside** the inner `switchMap` pipe (`switchMap(q => this.orderService.getOrders(q).pipe(catchError(...)))`).

> **⚠️ Gotcha 5 — `NG0200: Circular Dependency in DI`:**  
> Service A injects Service B, and Service B injects Service A (common when `AuthService` injects `HttpClient`, which runs `AuthInterceptor`, which injects `AuthService`, or `OrderService` ↔ `CustomerService`). **Fix:** Extract shared state (e.g., `TokenStorageService`) or break the cycle by reading the token directly/lazily.

---

## 6. 🎯 Interview Tips (Full-Stack / Bug-Fixing Framing)

> **🎯 Interview Tip 1 — Debugging an Angular-to-Spring Integration Bug:**  
> *"When an Angular UI call fails or doesn't reach Spring Boot, I check four things in order: (1) did the caller actually `.subscribe()` or use `| async` on the cold `Observable`; (2) did `HttpParams` / `HttpRequest.clone()` drop params or the `Authorization` header; (3) is `switchMap` cancelling a mutation or `mergeMap` causing a stale-read race condition; and (4) did `catchError` sit on the outer stream and kill a long-lived `Subject`?"*

> **🎯 Interview Tip 2 — Explain `switchMap` vs `exhaustMap` with Concrete Backend Impact:**  
> *"For read/search inputs hitting `GET /api/v1/orders`, I use `switchMap` so Angular aborts stale in-flight XHRs and prevents out-of-order responses. For state-mutating clicks like `POST /cancel`, I use `exhaustMap` (alongside backend idempotency keys) so frantic double-clicks don't hammer Spring Boot with duplicate requests."*
