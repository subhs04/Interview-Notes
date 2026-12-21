# 04 — Modern Angular State: Signals & High-Level NgRx

> **Tracker ID:** `NG-04`  
> **Prerequisites:** [`NG-01`](01-angular-core-mental-model.md), [`NG-02`](02-services-di-httpclient-interceptors-and-rxjs.md), [`NG-03`](03-routing-forms-change-detection-and-debugging.md)  
> **Pinned Stack:** Angular 18 / 19 (Signals, `computed`, `effect`, `toSignal`, `toObservable`) · NgRx Store/Effects (Conceptual Code-Reading)  
> **Target Depth:** Code-reading & bug-tracing fluency for a 14 YoE backend engineer

---

## 1. Concept / Mental Model

Frontend state management answers one question: **"Where does shared UI + server-cached data live, and how do components stay in sync when it changes?"**

In enterprise Angular apps today, you will encounter **three generations** of state management:

1. **Angular Signals (Modern Default — Angular 16–19):** Lightweight, synchronous reactive primitives (`signal`, `computed`, `effect`) built directly into Angular. Replaces most `BehaviorSubject` boilerplate for UI/local/service state and enables **fine-grained change detection**.
2. **Service + `BehaviorSubject` (Classic Mid-Size App):** An `@Injectable({ providedIn: 'root' })` service wrapping a private `BehaviorSubject` (`NG-02`). Still everywhere in Angular 12–17 codebases.
3. **NgRx (Redux Pattern for Large Enterprise Apps):** Strict unidirectional architecture (`Store`, `Actions`, `Reducers`, `Selectors`, `Effects`) designed for complex multi-team apps with shared global state (auth session, shopping cart, multi-step workflows, undo/redo, Redux DevTools time-travel).

```text
  Signals (Fine-Grained Graph)               NgRx (Redux Unidirectional Loop)
  ────────────────────────────               ────────────────────────────────
  orders = signal([...])                     Component ──dispatch──► Action
     │                                                                  │
     ├──► computed(() => filter(orders))               ┌────────────────┴────────────────┐
     │       │                                         ▼                                 ▼
     │       ▼                                   Reducer (pure sync)               Effect (async HTTP)
     └──► Template {{ orders() }}                      │                                 │
          (updates ONLY affected view!)                ▼                                 │
                                                 Store (immutable tree) ◄──(dispatches)──┘
                                                       │
                                                       ▼
                                                 Selector ──► Component (selectSignal / | async)
```

---

## 2. How It Works (Internals & Mechanics)

### 2.1 Angular Signals (`signal`, `computed`, `effect`, & RxJS Interop)

A **Signal** is a wrapper around a value that **automatically tracks which templates or `computed()` expressions read it**, and notifies only those consumers when it changes:

- **`signal<T>(initialValue)` — Writable State:**
  - Read: `this.orders()` (calling it as a function registers the dependency!).
  - Replace: `this.orders.set(newList)`.
  - Derive from previous: `this.orders.update(list => list.filter(o => o.orderId !== id))`.
- **`computed(() => ...)` — Lazy, Memoized Derived State:**
  - Automatically tracks any signals read inside its callback.
  - **Lazy** (only computes when read) and **memoized** (returns cached value until an upstream signal changes). Read-only!
- **`effect(() => ...)` — Side Effects on Signal Changes:**
  - Runs asynchronously when tracked signals change (e.g., syncing filter preference to `localStorage` or logging).
  - **Warning:** Never use `effect()` to copy/derive one signal into another—use `computed()`! Writing to signals inside `effect()` is disallowed by default (`NG0600`) to prevent infinite loops.
- **RxJS ↔ Signal Interop (`@angular/core/rxjs-interop`):**
  - **`toSignal(obs$, { initialValue: [] })`:** Subscribes to an `Observable` (like `orderService.orders$`), exposes it as a read-only Signal, and **auto-unsubscribes** on destroy! *(No `| async` pipe or manual `takeUntilDestroyed` needed.)*
  - **`toObservable(mySignal)`:** Converts a Signal into an `Observable` when you need RxJS timing/cancellation operators (`debounceTime`, `switchMap`).

---

### 2.2 NgRx High-Level Mental Model (Tracing Bugs in Enterprise Codebases)

Think of NgRx as an **in-memory event-sourced state machine** inside the browser:

| NgRx Building Block | Backend Analogy | Responsibility | Where Bugs Usually Hide |
|---------------------|-----------------|----------------|------------------------|
| **Store** | In-memory read DB | Single immutable JSON state tree for the app | Mutating state directly instead of returning a new copy |
| **Action** | Command / Domain Event | Plain object `{ type: '[Orders Page] Load Orders', status }` | Typo or forgetting to dispatch it; dispatching same action twice |
| **Reducer** | Pure Event Handler `(state, action) => newState` | Synchronous pure function `on(loadOrdersSuccess, (state, { orders }) => ({ ...state, orders, loading: false }))` | **Mutating `state.orders.push(...)`** instead of `{ ...state, orders: [...] }` → UI freezes! |
| **Selector** | Memoized SQL View | `createSelector(selectOrderState, s => s.orders.filter(...))` | Returning a brand-new array without `createSelector` memoization, or wrong feature key |
| **Effect** | Async Saga / Event Listener | Listens to `actions$`, calls `OrderService` (`HttpClient`), dispatches `Success` or `Failure` action | **`catchError` outside `switchMap`!** Kills the Effect permanently after one 500 error! |

---

## 3. Practical Code Examples (Admin Order Dashboard)

### 3.1 Modern Signal-Based Store Service + `toSignal()` Interop

```typescript
// features/orders/order-state.service.ts (Modern Angular 18/19 — Zero NgRx boilerplate)
import { Injectable, computed, inject, signal } from '@angular/core';
import { toObservable, toSignal } from '@angular/core/rxjs-interop';
import { catchError, debounceTime, of, switchMap, tap } from 'rxjs';
import { OrderService, OrderSummary } from './order.service';

@Injectable({ providedIn: 'root' })
export class OrderStateService {
  private readonly orderService = inject(OrderService);

  // Writable signals
  readonly statusFilter = signal<string>('');
  readonly isLoading = signal<boolean>(false);
  readonly errorMessage = signal<string | null>(null);

  // Bridge Signal -> Observable (for debounceTime + switchMap) -> back to Signal!
  private readonly orders$ = toObservable(this.statusFilter).pipe(
    debounceTime(250),
    tap(() => {
      this.isLoading.set(true);
      this.errorMessage.set(null);
    }),
    switchMap((status) =>
      this.orderService.getOrders(status).pipe(
        catchError((err) => {
          this.errorMessage.set(err.message);
          return of([] as OrderSummary[]);
        })
      )
    ),
    tap(() => this.isLoading.set(false))
  );

  // Auto-subscribes & auto-unsubscribes!
  readonly orders = toSignal(this.orders$, { initialValue: [] as OrderSummary[] });

  // Derived read-only state (recomputed ONLY when orders() changes)
  readonly pendingCount = computed(
    () => this.orders().filter((o) => o.status === 'PENDING').length
  );
  readonly totalPendingRevenue = computed(() =>
    this.orders()
      .filter((o) => o.status === 'PENDING')
      .reduce((sum, o) => sum + o.totalAmount, 0)
  );
}
```

### 3.2 Reading an Enterprise NgRx Feature Slice (Code-Reading Reference)

If you open a ticket in a legacy/large Angular app using NgRx, these 4 files are the entire flow:

```typescript
// 1. orders.actions.ts (Events/Commands)
import { createActionGroup, props } from '@ngrx/store';
import { OrderSummary } from './order.service';

export const OrdersActions = createActionGroup({
  source: 'Orders Page',
  events: {
    'Load Orders': props<{ status: string }>(),
    'Load Orders Success': props<{ orders: OrderSummary[] }>(),
    'Load Orders Failure': props<{ error: string }>()
  }
});

// 2. orders.reducer.ts (Pure synchronous state transition — NEVER mutate state!)
import { createReducer, on } from '@ngrx/store';

export interface OrdersState {
  orders: OrderSummary[];
  loading: boolean;
  error: string | null;
}
const initialState: OrdersState = { orders: [], loading: false, error: null };

export const ordersReducer = createReducer(
  initialState,
  on(OrdersActions.loadOrders, (state) => ({ ...state, loading: true, error: null })),
  on(OrdersActions.loadOrdersSuccess, (state, { orders }) => ({
    ...state,
    orders, // Immutable replacement
    loading: false
  })),
  on(OrdersActions.loadOrdersFailure, (state, { error }) => ({
    ...state,
    loading: false,
    error
  }))
);

// 3. orders.effects.ts (Async HTTP bridge — watch where catchError sits!)
@Injectable()
export class OrdersEffects {
  private readonly actions$ = inject(Actions);
  private readonly orderService = inject(OrderService);

  loadOrders$ = createEffect(() =>
    this.actions$.pipe(
      ofType(OrdersActions.loadOrders),
      switchMap(({ status }) =>
        this.orderService.getOrders(status).pipe(
          map((orders) => OrdersActions.loadOrdersSuccess({ orders })),
          // MUST be inside switchMap! Outside switchMap kills the Effect forever on error!
          catchError((err) => of(OrdersActions.loadOrdersFailure({ error: err.message })))
        )
      )
    )
  );
}

// 4. orders.selectors.ts (Memoized reads for Components)
export const selectOrdersState = createFeatureSelector<OrdersState>('orders');
export const selectAllOrders = createSelector(selectOrdersState, (s) => s.orders);
export const selectOrdersLoading = createSelector(selectOrdersState, (s) => s.loading);
```

In the component, you simply read: `orders = this.store.selectSignal(selectAllOrders);` (NgRx 16+) or `orders$ = this.store.select(selectAllOrders);` with `| async`, and trigger loading via `this.store.dispatch(OrdersActions.loadOrders({ status: 'PENDING' }))`.

---

## 4. Trade-offs & Comparisons

### 4.1 Signals vs Service + `BehaviorSubject` vs NgRx Store

| Approach | Boilerplate | Async Handling (`switchMap`, Retry) | Best Fit | Debugging Tooling |
|----------|-------------|-------------------------------------|----------|-------------------|
| **Angular Signals (`signal`/`computed`)** | Very low | Pair with `toObservable` / `rxMethod` for HTTP cancellation | Local UI state, derived state, modern Angular 17–19 services | Angular DevTools (inspect Signal graph) |
| **Service + `BehaviorSubject`** | Low–Medium | Native RxJS (`switchMap`, `catchError`) | Classic Angular 12–17 apps; shared API state | Chrome DevTools + `tap()` logs |
| **NgRx Store (`Actions`/`Reducers`/`Effects`)** | High (many files per feature) | Centralized in `Effects` (`ofType`, `switchMap`) | Large multi-team enterprise apps needing strict auditability, complex cross-feature sync | **Redux DevTools** (see every action & state diff over time!) |

*(Note: Newer Angular apps using NgRx increasingly adopt **NgRx SignalStore**—a lightweight Signal-first alternative that drops Action/Reducer boilerplate while keeping feature modularity.)*

---

## 5. ⚠️ Gotchas (Signals & NgRx Bug Traps)

> **⚠️ Gotcha 1 — Writing Signals Inside `effect()` (`NG0600`):**  
> Calling `this.total.set(...)` inside `effect(() => ...)` throws `NG0600: Writing to signals is not allowed in a computed or an effect` by default to prevent infinite reactive loops. **Fix:** Derived state belongs in `computed()`, never `effect()`.

> **⚠️ Gotcha 2 — Missing `initialValue` on `toSignal()` Causes `T | undefined` Bugs:**  
> `toSignal(this.orderService.getOrders())` returns `Signal<OrderSummary[] | undefined>` because an async `Observable` may not emit synchronously. Templates doing `orders().length` will fail strict type checking unless you pass `{ initialValue: [] }`.

> **⚠️ Gotcha 3 — `toSignal()` / `toObservable()` Outside Injection Context:**  
> Both functions call `inject(DestroyRef)` under the hood! Calling `toSignal(...)` inside `ngOnInit()` or a button `(click)` handler throws **`NG0203`**. Always declare them as **class fields** (or pass `{ injector: this.injector }`).

> **⚠️ Gotcha 4 — NgRx Effect Dies Permanently After One Failed HTTP Call:**  
> The #1 NgRx production bug: placing `catchError(...)` on the outer `this.actions$.pipe(...)` instead of inside `switchMap(...)`. Once Spring Boot returns a `500` or `400`, the Effect stream completes and **never responds to future `Load Orders` dispatches** until the user refreshes the browser!

> **⚠️ Gotcha 5 — Mutating State Inside an NgRx Reducer:**  
> Writing `state.orders.push(newOrder); return state;` mutates the object reference in-place. Selectors are memoized by reference (`===`), so `selectAllOrders` returns the cached result and **no component re-renders**. Always return new objects/arrays (`[...state.orders, newOrder]`).

---

## 6. 🎯 Interview Tips (Full-Stack / Bug-Fixing Framing)

> **🎯 Interview Tip 1 — How to Explain Signals to Another Engineer:**  
> *"Signals are Angular's built-in synchronous reactive graph (`signal`, `computed`, `effect`)—no manual `subscribe()`/`unsubscribe()` leaks, automatic memoization via `computed()`, and fine-grained DOM updates that pave the way for zoneless Angular. I still use RxJS (`toObservable`/`toSignal`) when I need time-based or cancellation operators like `debounceTime` and `switchMap` for HTTP calls."*

> **🎯 Interview Tip 2 — Pragmatic Stance on NgRx vs Signals:**  
> *"I wouldn't introduce full NgRx Store for a standard CRUD dashboard—a Signal-backed service or `BehaviorSubject` keeps velocity high with minimal boilerplate. Where NgRx earns its keep is large multi-team apps with complex cross-screen state, optimistic updates, and Redux DevTools action-replay debugging—and when reading NgRx bugs, the first places I check are Reducer immutability and whether `catchError` is placed inside the Effect's `switchMap`."*
