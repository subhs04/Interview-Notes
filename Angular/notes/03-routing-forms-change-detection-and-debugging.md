# 03 — Routing, Forms, Change Detection & Debugging Angular Bugs

> **Tracker ID:** `NG-03`  
> **Prerequisites:** [`NG-01`](01-angular-core-mental-model.md), [`NG-02`](02-services-di-httpclient-interceptors-and-rxjs.md)  
> **Pinned Stack:** Angular 18 / 19 (Standalone Router `loadComponent`, `CanActivateFn`, `withComponentInputBinding`, Reactive Forms, `OnPush` + Zone.js) · Chrome DevTools & Angular DevTools  
> **Target Depth:** Bug-fixing & code-reading fluency for a 14 YoE backend engineer

---

## 1. Concept / Mental Model

Once components (`NG-01`) and services/HTTP (`NG-02`) are clear, the remaining production bugs cluster in **three areas**:

1. **Routing (URL ↔ Component State):** Maps URL paths (`/orders/:orderId?status=PAID`) to components, lazy-loads feature bundles, and enforces auth/role checks via functional guards (`CanActivateFn`).
2. **Forms (User Input ↔ Validation ↔ DTO):** Reactive Forms treat form fields as explicit `FormControl` RxJS streams in TypeScript (`FormGroup`), whereas Template-Driven Forms hide state inside HTML `[(ngModel)]` directives.
3. **Change Detection (When Angular Updates the DOM):** Zone.js monkey-patches browser async APIs (clicks, `setTimeout`, `HttpClient` XHR) and triggers a top-down template check. Understanding **`Default` vs `OnPush`** explains why "my API returned data, why didn't the screen update?"

```text
  Browser Event / HttpClient Response / Timer
         │
         ▼  (Zone.js intercepts async completion -> schedules ApplicationRef.tick())
  ┌─────────────────────────────────────────────────────────────────────┐
  │  RootComponent  ──►  OrderListComponent (OnPush)                    │
  │                          │  Checks ONLY if:                         │
  │                          │  1. @Input / input() reference changed   │
  │                          │  2. Event originated inside this subtree │
  │                          │  3. | async pipe or Signal updated       │
  │                          │  4. cdr.markForCheck() called manually   │
  │                          ▼                                          │
  │                    OrderDetailComponent                             │
  └─────────────────────────────────────────────────────────────────────┘
```

---

## 2. How It Works (Internals & Mechanics)

### 2.1 Angular Router, Params, Lazy Loading & Functional Guards

- **Lazy Loading (`loadComponent` / `loadChildren`):** Splits feature code into separate JS chunks downloaded only when the user visits `/orders`. Reduces initial bundle size.
- **Route Parameters (`:orderId`) — Classic Trap vs Modern Fix:**
  - **Trap (`snapshot`):** `this.route.snapshot.paramMap.get('orderId')` runs **once** in `ngOnInit`. If the user clicks from `/orders/ORD-1` directly to `/orders/ORD-2`, Angular **reuses the same `OrderDetailComponent` instance** (`ngOnInit` does NOT re-run!), leaving stale `ORD-1` data on screen!
  - **Fix 1 (RxJS):** Subscribe to `this.route.paramMap.pipe(switchMap(...))`.
  - **Fix 2 (Modern Angular 16+):** Enable `withComponentInputBinding()` in `provideRouter(routes, withComponentInputBinding())` and declare `orderId = input.required<string>()`—Angular binds `:orderId` and `?status=...` straight into component signals automatically!
- **Functional Route Guards (`CanActivateFn`):** Intercept navigation before activating a route (e.g., checking JWT auth/roles before loading `/orders`). Can return `boolean`, `UrlTree` (redirect, e.g., `router.createUrlTree(['/login'])`), or `Observable<boolean | UrlTree>`.

---

### 2.2 Reactive Forms vs Template-Driven Forms

| Dimension | **Reactive Forms (`ReactiveFormsModule`)** | **Template-Driven Forms (`FormsModule`)** |
|-----------|-------------------------------------------|-------------------------------------------|
| **Where model lives** | Explicit TS objects: `FormGroup` + `FormControl` | Implicitly created by Angular from `[(ngModel)]` in HTML |
| **Data flow** | **Synchronous & immutable-ish** (`form.value`, `form.getRawValue()`) | Asynchronous (two-way binding updates after CD tick) |
| **RxJS integration** | Native `.valueChanges` / `.statusChanges` observables | Awkward (`@ViewChild('f')` `NgForm`) |
| **Enterprise usage** | **Standard** for multi-field filters, validation, dynamic rows | Simple 1-field search boxes or legacy forms |
| **Classic bug** | Disabled controls are **omitted** from `form.value`! Use `form.getRawValue()` to include them. | Forgetting `name="..."` attribute on `<input [(ngModel)]="...">` inside `<form>`! |

---

### 2.3 Change Detection (`Default` vs `OnPush`) & Zone.js

- **`ChangeDetectionStrategy.Default`:** Every click, keystroke, timer, or HTTP callback causes Zone.js to walk the **entire component tree** from root to leaves checking every template binding. Easy, but slow on large dashboards (especially if `{{ method() }}` is used!).
- **`ChangeDetectionStrategy.OnPush`:** Angular **skips** checking a component subtree unless one of 4 triggers fires:
  1. An `@Input()` / `input()` **object reference** changes (`===` fails if you mutated `orders.push(...)`!).
  2. A DOM event (`(click)`, `(input)`) fired **inside** that component or its children.
  3. An `| async` pipe emitted a new value, or a **Signal** read in the template changed.
  4. `ChangeDetectorRef.markForCheck()` was explicitly called.
- **Zoneless Direction (Angular 18 Experimental / 19+):** Signals notify Angular directly which exact component/view needs updating without Zone.js monkey-patching every `setTimeout` and scroll listener.

---

### 2.4 Practical Debugging Playbook (Chrome DevTools + Angular DevTools)

When a full-stack ticket lands on you ("Order screen is blank / data stale / button disabled"), follow this 4-step triage:

```text
  1. Console Tab        ──► Look for NG0xxx error codes or uncaught TypeError (undefined DTO field)
  2. Network Tab        ──► Filter Fetch/XHR:
                            • Request missing? -> Forgot .subscribe() or guard blocked route!
                            • OPTIONS failed?  -> CORS preflight issue on Spring Security / Gateway!
                            • 401/403?         -> Missing/expired Bearer token in authInterceptor!
                            • 200 OK, bad UI?  -> Check JSON field name mismatch (snake_case vs camelCase)!
  3. Angular DevTools   ──► Inspect component tree -> check @Input/Signal values & OnPush state
                            -> Run Profiler to spot components re-rendering on every mousemove
  4. Sources Tab        ──► Ctrl/Cmd+P open *.component.ts (via Source Maps) & set breakpoint
```

---

## 3. Practical Code Examples (Admin Order Dashboard)

### 3.1 Routing (`app.routes.ts`), Functional Guard (`CanActivateFn`) & `OrderDetailComponent`

```typescript
// app.routes.ts
import { Routes } from '@angular/router';
import { adminAuthGuard } from './core/admin-auth.guard';

export const routes: Routes = [
  { path: '', redirectTo: 'orders', pathMatch: 'full' },
  {
    path: 'orders',
    canActivate: [adminAuthGuard], // Functional guard runs before lazy chunk even loads!
    loadComponent: () =>
      import('./features/orders/order-list.component').then((m) => m.OrderListComponent)
  },
  {
    path: 'orders/:orderId',
    canActivate: [adminAuthGuard],
    loadComponent: () =>
      import('./features/orders/order-detail.component').then((m) => m.OrderDetailComponent)
  },
  { path: '**', redirectTo: 'orders' } // Fallback route
];
```

```typescript
// core/admin-auth.guard.ts (Modern CanActivateFn)
import { CanActivateFn, Router } from '@angular/router';
import { inject } from '@angular/core';
import { AuthService } from './auth.service';

export const adminAuthGuard: CanActivateFn = (route, state) => {
  const auth = inject(AuthService);
  const router = inject(Router);

  if (auth.isAuthenticated() && auth.hasRole('ROLE_ADMIN')) {
    return true;
  }
  // Return UrlTree instead of side-effect router.navigate() + return false
  return router.createUrlTree(['/login'], { queryParams: { returnUrl: state.url } });
};
```

```typescript
// features/orders/order-detail.component.ts (Fixing stale route param bug)
import { Component, OnInit, inject, signal } from '@angular/core';
import { ActivatedRoute } from '@angular/router';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { switchMap } from 'rxjs';
import { OrderService, OrderSummary } from './order.service';

@Component({ selector: 'app-order-detail', standalone: true, template: `...` })
export class OrderDetailComponent implements OnInit {
  private readonly route = inject(ActivatedRoute);
  private readonly orderService = inject(OrderService);
  order = signal<OrderSummary | null>(null);

  // BUGGY version:
  // const id = this.route.snapshot.paramMap.get('orderId'); // Stale if navigating /orders/1 -> /orders/2!

  // FIXED version: react to paramMap emissions + switchMap cancels stale fetch
  private readonly paramSub = this.route.paramMap
    .pipe(
      switchMap((params) => this.orderService.getOrderById(params.get('orderId')!)),
      takeUntilDestroyed() // Safe here because called in field initializer (injection context!)
    )
    .subscribe((data) => this.order.set(data));

  ngOnInit(): void {}
}
// Note: With provideRouter(routes, withComponentInputBinding()), you can simply write:
// orderId = input.required<string>(); // Angular updates the signal whenever :orderId changes!
```

### 3.2 Reactive `OrderFilterForm` + `OnPush` Change Detection

```typescript
// features/orders/order-filter.component.ts
import { ChangeDetectionStrategy, Component, OnInit, inject, output } from '@angular/core';
import { NonNullableFormBuilder, ReactiveFormsModule, Validators } from '@angular/forms';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { debounceTime, distinctUntilChanged } from 'rxjs';

export interface OrderFilterCriteria {
  status: string;
  customerEmail: string;
}

@Component({
  selector: 'app-order-filter',
  standalone: true,
  imports: [ReactiveFormsModule], // Required for [formGroup] & formControlName!
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <form [formGroup]="filterForm" (ngSubmit)="applyFilter()">
      <select formControlName="status">
        <option value="">All</option>
        <option value="PENDING">Pending</option>
        <option value="PAID">Paid</option>
      </select>

      <input formControlName="customerEmail" placeholder="Customer email" />
      @if (filterForm.controls.customerEmail.invalid && filterForm.controls.customerEmail.touched) {
        <span class="error">Invalid email format</span>
      }
      <button type="submit" [disabled]="filterForm.invalid">Apply</button>
    </form>
  `
})
export class OrderFilterComponent implements OnInit {
  private readonly fb = inject(NonNullableFormBuilder);
  filterChanged = output<OrderFilterCriteria>();

  // NonNullableFormBuilder avoids string | null types everywhere
  readonly filterForm = this.fb.group({
    status: [''],
    customerEmail: ['', [Validators.email]]
  });

  // Subscribe to live form changes in constructor/field context so takeUntilDestroyed() works
  private readonly changesSub = this.filterForm.valueChanges
    .pipe(debounceTime(300), distinctUntilChanged(), takeUntilDestroyed())
    .subscribe(() => {
      if (this.filterForm.valid) {
        // Use getRawValue() so disabled fields aren't silently dropped
        this.filterChanged.emit(this.filterForm.getRawValue());
      }
    });

  ngOnInit(): void {}

  applyFilter(): void {
    if (this.filterForm.valid) {
      this.filterChanged.emit(this.filterForm.getRawValue());
    }
  }
}
```

---

## 4. Trade-offs & Comparisons

### 4.1 Change Detection Strategies

| Strategy | How Often Checked | Pros | Cons / Bug Risk |
|----------|-------------------|------|-----------------|
| **`Default`** | Every Zone.js async tick (whole tree) | Hard to forget a UI update even with mutated arrays | Performance degrades on large tables/lists; `{{ fn() }}` runs constantly |
| **`OnPush`** | Only on input ref change, local event, `async` pipe, or Signal change | Huge performance win; standard in modern apps | In-place mutation (`orders.push(x)`) or `setTimeout` without `markForCheck()` leaves UI **frozen/stale** |

### 4.2 Top Angular Runtime Error Codes (Quick Decoder)

| Error Code / Symptom | Root Cause | 30-Second Fix |
|----------------------|------------|---------------|
| **`NG0100: ExpressionChangedAfterItHasBeenCheckedError`** | Template-bound property changed synchronously inside `ngAfterViewInit()` or a getter side-effect | Move initialization to `ngOnInit()`, use `computed()`, or defer with `setTimeout` / signal |
| **`NG0200: Circular dependency in DI`** | Service A ↔ Service B (or Interceptor ↔ AuthService) | Extract shared token/state into a third small service |
| **`NG0302: Pipe 'currency' not found`** / **`NG8001: Not a known element`** | Missing import in `@Component({ imports: [...] })` (or `NgModule`) | Add `CurrencyPipe` / `ReactiveFormsModule` / child component to `imports` |
| **`NullInjectorError: No provider for HttpClient`** | Missing `provideHttpClient()` in `app.config.ts` (or `HttpClientModule` in test/module) | Add `provideHttpClient()` to `ApplicationConfig.providers` |
| **CORS error in Console (`0 Unknown Error`)** | Spring Boot / API Gateway missing `Access-Control-Allow-Origin` or blocking `OPTIONS` preflight in `SecurityFilterChain` | Permit `HttpMethod.OPTIONS` + configure `CorsConfigurationSource` on backend (`S-05`) |

---

## 5. ⚠️ Gotchas (Routing, Forms & Change Detection Traps)

> **⚠️ Gotcha 1 — Mutating Arrays/Objects Under `OnPush`:**  
> Doing `this.orders.push(newOrder)` keeps the **same array reference**. Under `OnPush`, Angular compares `oldOrders === newOrders` → `true` → **UI does not update**. Always replace references immutably: `this.orders.update(list => [...list, newOrder])` or `this.orders = [...this.orders, newOrder]`.

> **⚠️ Gotcha 2 — `route.snapshot` Stale Data on Same-Route Navigation:**  
> Navigating from `/orders/100` to `/orders/101` reuses `OrderDetailComponent`. `ngOnInit` does **not** re-run, so `route.snapshot.paramMap.get('orderId')` stays `'100'` forever. Always subscribe to `route.paramMap` or use `withComponentInputBinding()` + `input()`.

> **⚠️ Gotcha 3 — `form.value` Drops Disabled Controls:**  
> If `customerEmail` is disabled (`this.filterForm.controls.customerEmail.disable()`), `this.filterForm.value` **omits `customerEmail` completely**, causing `400 Bad Request` or missing fields when `POST`ing DTOs to Spring Boot! Always use `this.filterForm.getRawValue()`.

> **⚠️ Gotcha 4 — `patchValue()` vs `setValue()`:**  
> `form.setValue(dto)` throws a runtime error if the backend DTO has extra properties (like `createdAt`) or is missing a form field! Use `form.patchValue(dto)` when populating a form from a Spring Boot JSON response.

> **⚠️ Gotcha 5 — CORS vs `401` Confusion in Chrome DevTools:**  
> When Spring Security returns `401` without CORS headers on an error response, the browser hides the `401` status and shows **`status: 0` + CORS error** in Console! Always inspect the **Network tab → `OPTIONS` preflight and actual request headers** before assuming it's a frontend bug.

---

## 6. 🎯 Interview Tips (Full-Stack / Bug-Fixing Framing)

> **🎯 Interview Tip 1 — Diagnosing "Backend Returned 200 OK, UI Didn't Update":**  
> *"If Chrome DevTools Network shows `200 OK` with valid JSON but the Angular UI stays stale, I immediately check three culprits: (1) an `OnPush` component where state was mutated in place (`array.push`) instead of creating a new reference or updating a Signal; (2) an asynchronous update outside Zone.js without `markForCheck()`; or (3) `route.snapshot` used instead of `route.paramMap` / signal inputs when navigating between sibling IDs."*

> **🎯 Interview Tip 2 — Why You Prefer Reactive Forms for Backend-Heavy Apps:**  
> *"Reactive Forms give us explicit TypeScript typing (`NonNullableFormBuilder`), synchronous validation matching our Spring Boot Bean Validation (`@Email`, `@NotBlank`) rules, and `.valueChanges` RxJS streams so we can `debounceTime` + `switchMap` filters cleanly without hammering the backend."*
