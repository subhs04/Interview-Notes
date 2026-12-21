# 01 — Angular Core Mental Model (Components, Binding, Lifecycle & Control Flow)

> **Tracker ID:** `NG-01`  
> **Prerequisites:** None *(Foundation for `NG-02`–`NG-04`)*  
> **Pinned Stack:** Angular 18 / 19 (Standalone Components, Signals `input()`/`output()`, `@if`/`@for`) · TypeScript 5.5 · Legacy Equivalents (`NgModule`, `@Input`/`@Output`, `*ngIf`/`*ngFor`)  
> **Target Depth:** Bug-fixing & code-reading fluency for a 14 YoE backend engineer

---

## 1. Concept / Mental Model

Think of an Angular component as a **strictly typed, reactive ViewModel + HTML template pair** compiled into efficient DOM instructions at build time:

1. **Component Class (`.ts`):** Holds UI state (fields or Signals), receives inputs from its parent, emits output events up to its parent, and delegates API/business work to injected Services (`NG-02`).
2. **Template (`.html`):** Declares *what* the DOM looks like as a function of component state using four binding syntaxes and control-flow blocks (`@if`, `@for`).
3. **Standalone vs. `NgModule`:** In modern Angular (17–19), every component is **self-contained** (`imports: [...]` right on `@Component`). In older enterprise apps (Angular ≤ 15), components are grouped inside **`NgModule`** registries (`declarations` + `imports`).

```text
  Parent Component (OrderListComponent)
     │
     │  1. Data DOWN via [property] / input()       [order]="selectedOrder"
     ▼
  Child Component (OrderDetailCardComponent)
     │  • Lifecycle: ngOnChanges -> ngOnInit -> ngAfterViewInit -> ngOnDestroy
     │  • Template:  {{ order().totalAmount }}  |  @if / @for (track item.skuId)
     │
     │  2. Events UP via (event) / output()         (cancelled)="onOrderCancelled($event)"
     ▼
  Parent Component handles API call via OrderService
```

> **Core Mental Model for Backend Engineers:** Angular data flow is **unidirectional by default** (inputs flow **down**, events flow **up**). When you see a strange UI bug where data changes unexpectedly in a parent component or a table flashes and loses input focus, 80% of the time someone either **mutated an `@Input()` object in place**, **called an expensive method inside `{{ }}`**, or **omitted `track` / `trackBy` in a loop**.

---

## 2. How It Works (Internals & Mechanics)

### 2.1 The Four Template Data Binding Syntaxes

| Syntax | Direction | Name | Admin Order Dashboard Example | Common Bug / Trap |
|--------|-----------|------|-------------------------------|-------------------|
| `{{ expr }}` | TS → DOM | **Interpolation** | `<td>{{ order.totalAmount }}</td>` | Always converts to string. **Never call heavy functions** (`{{ formatAndSort(orders) }}`) — runs on every change detection pass! |
| `[prop]="expr"` | TS → DOM | **Property Binding** | `<button [disabled]="isSubmitting()">Cancel</button>` | `[disabled]="isSubmitting"` without `()` passes the function ref (truthy!) if `isSubmitting` is a signal/method. Brackets `[]` mean **evaluate right-hand TS expression**; without `[]`, `prop="false"` passes the literal string `"false"` (truthy!). |
| `(event)="fn($event)"` | DOM → TS | **Event Binding** | `<button (click)="cancelOrder(order.id)">Cancel</button>` | Forgetting `$event` when passing DOM input values or custom `@Output` payloads. |
| `[(ngModel)]="prop"` | TS ↔ DOM | **Two-Way Binding** | `<input [(ngModel)]="searchTerm" name="search">` | "Banana in a box" `[()]` = syntactic sugar for `[ngModel]="x" (ngModelChange)="x = $event"`. Requires importing `FormsModule`, and inside `<form>` requires a `name` attribute! |

---

### 2.2 Component Communication: Classic `@Input`/`@Output` vs Modern Signal `input()`/`output()`

Both styles coexist in real codebases (Angular 17.1+ introduced signal inputs/outputs):

- **Classic Decorators (you will see this in 90% of existing apps):**
  - `@Input({ required: true }) order!: OrderSummary;`
  - `@Output() cancelled = new EventEmitter<string>();` (emits via `this.cancelled.emit(id)`)
- **Modern Signal-Based (Angular 18/19):**
  - `order = input.required<OrderSummary>();` → read in TS/template as `this.order()` / `{{ order().id }}` (read-only `InputSignal`, automatically works with `computed()` and `OnPush`!).
  - `cancelled = output<string>();` → emits via `this.cancelled.emit(id)` (no RxJS `EventEmitter` overhead).

---

### 2.3 Component Lifecycle Hooks (Execution Order & Where to Look for Bugs)

```text
  [Constructor] ──► (DI only! @Input values are NOT set yet!)
        │
        ▼
  [ngOnChanges(changes)] ──► Runs BEFORE ngOnInit, and AGAIN whenever any @Input reference changes
        │
        ▼
  [ngOnInit()] ──► Runs ONCE after first @Input bindings are ready. Fetch initial data here!
        │
        ▼
  [ngAfterViewInit()] ──► Runs ONCE after child @ViewChild / DOM elements exist.
        │
        ▼
  [ngOnDestroy()] ──► Runs when component leaves DOM. Unsubscribe streams / clear intervals here!
```

**Bug-Fixing Rule of Thumb for Lifecycle Hooks:**
- **Constructor:** Only `inject(...)` services. **Never** make HTTP calls or read `@Input()` values here (they are `undefined`).
- **`ngOnInit()`:** Safe place to read initial `@Input()` values and call `orderService.getOrders()`.
- **`ngOnChanges(changes: SimpleChanges)`:** Only fires when an `@Input()` **reference** changes (`===` check). If the parent pushes to an array (`orders.push(newOrder)`) instead of replacing it (`orders = [...orders, newOrder]`), `ngOnChanges` **will NOT fire**! *(With signal `input()` + `effect()` or `computed()`, reacting to input changes is cleaner without `ngOnChanges`.)*
- **`ngAfterViewInit()`:** First hook where `@ViewChild` / `viewChild()` DOM refs are populated. **Trap:** Updating a template-bound property synchronously inside `ngAfterViewInit()` throws **`NG0100: ExpressionChangedAfterItHasBeenCheckedError`** in dev mode.
- **`ngOnDestroy()` (or `DestroyRef`):** Cleanup hook for RxJS subscriptions, `setInterval`, or WebSocket listeners (`NG-02`).

---

### 2.4 Standalone Components vs Legacy `NgModule`s

| Dimension | **Standalone Components (Angular 17–19 Default)** | **Legacy `NgModule`s (Angular ≤ 15)** |
|-----------|--------------------------------------------------|---------------------------------------|
| **Metadata** | `@Component({ standalone: true, imports: [CommonModule, RouterLink] })` *(In Angular 19, `standalone: true` is implicit default!)* | `@NgModule({ declarations: [OrderListComponent], imports: [CommonModule], exports: [...] })` |
| **Where to find missing pipe/directive errors** | Check the component's own `imports: [...]` array (`NG0302` / `NG8001`). | Check the **owning `NgModule`**'s `declarations` and `imports` (and whether a `SharedModule` forgot to `export` it!). |
| **Lazy Loading** | Route points directly to `loadComponent: () => import('./order-detail.component')`. | Route points to `loadChildren: () => import('./orders.module')`. |
| **App Bootstrap** | `bootstrapApplication(AppComponent, { providers: [provideHttpClient(...)] })` in `app.config.ts`. | `platformBrowserDynamic().bootstrapModule(AppModule)`. |

---

### 2.5 Built-In Control Flow (`@if` / `@for`) vs Legacy `*ngIf` / `*ngFor`

Angular 17+ introduced built-in block syntax (`@if`, `@for`, `@switch`) which requires **no `CommonModule` import**, runs faster, and **forces `track` at compile time** so developers cannot accidentally omit `trackBy`:

| Feature | **Modern Control Flow (Angular 17–19)** | **Legacy Structural Directives (Angular ≤ 16)** |
|---------|-----------------------------------------|-------------------------------------------------|
| **Conditionals** | `@if (loading()) { <spinner /> } @else if (error()) { ... } @else { ... }` | `<spinner *ngIf="loading; else contentTpl" />` + `<ng-template #contentTpl>` |
| **Loops** | `@for (order of orders(); track order.id) { ... } @empty { <p>No orders</p> }` | `<tr *ngFor="let order of orders; trackBy: trackByOrderId">` |
| **Performance Guard** | `track` is **mandatory** (compiler error if omitted!). | `trackBy` was optional — omitting it caused Angular to destroy and rebuild every DOM row on list refresh. |

---

## 3. Practical Code Examples (Admin Order Dashboard)

### 3.1 Modern Standalone Parent Component (`OrderListComponent` — Angular 18/19)

```typescript
// order-list.component.ts
import { Component, OnInit, inject, signal } from '@angular/core';
import { CurrencyPipe, DatePipe } from '@angular/common';
import { FormsModule } from '@angular/forms';
import { OrderDetailCardComponent } from './order-detail-card.component';
import { OrderService, OrderSummary } from './order.service';

@Component({
  selector: 'app-order-list',
  standalone: true, // Default in Angular 19 (can be omitted in v19, explicit in v18)
  imports: [CurrencyPipe, DatePipe, FormsModule, OrderDetailCardComponent],
  template: `
    <section class="toolbar">
      <!-- Two-way binding requires FormsModule in 'imports' -->
      <input [(ngModel)]="statusFilter" placeholder="Filter status (PAID, PENDING)" />
      <button (click)="loadOrders()">Refresh</button>
    </section>

    @if (isLoading()) {
      <p>Loading orders from order-service...</p>
    } @else {
      <table>
        <tbody>
          <!-- Mandatory 'track order.orderId' preserves DOM nodes & focus on refresh -->
          @for (order of orders(); track order.orderId) {
            <tr (click)="selectedOrder.set(order)"
                [class.selected]="selectedOrder()?.orderId === order.orderId">
              <td>{{ order.orderId }}</td>
              <td>{{ order.customerEmail }}</td>
              <td>{{ order.totalAmount | currency:'USD' }}</td>
              <td>{{ order.createdAt | date:'short' }}</td>
            </tr>
          } @empty {
            <tr><td colspan="4">No orders match filter.</td></tr>
          }
        </tbody>
      </table>
    }

    @if (selectedOrder(); as current) {
      <!-- Data flows DOWN via [order], events flow UP via (cancelled) -->
      <app-order-detail-card
        [order]="current"
        (cancelled)="handleCancelOrder($event)" />
    }
  `
})
export class OrderListComponent implements OnInit {
  private readonly orderService = inject(OrderService);

  orders = signal<OrderSummary[]>([]);
  selectedOrder = signal<OrderSummary | null>(null);
  isLoading = signal(false);
  statusFilter = '';

  ngOnInit(): void {
    // Safe: @Input bindings and DI are ready here (never fetch in constructor!)
    this.loadOrders();
  }

  loadOrders(): void {
    this.isLoading.set(true);
    this.orderService.getOrders(this.statusFilter).subscribe({
      next: (data) => {
        this.orders.set(data);
        this.isLoading.set(false);
      },
      error: () => this.isLoading.set(false)
    });
  }

  handleCancelOrder(orderId: string): void {
    this.orderService.cancelOrder(orderId).subscribe(() => this.loadOrders());
  }
}
```

### 3.2 Child Component Showing Modern `input()`/`output()` vs Legacy `@Input`/`@Output`

```typescript
// order-detail-card.component.ts (Modern Angular 18/19)
import { Component, computed, input, output } from '@angular/core';
import { OrderSummary } from './order.service';

@Component({
  selector: 'app-order-detail-card',
  standalone: true,
  template: `
    <div class="card">
      <h3>Order {{ order().orderId }}</h3>
      <p>Status: <strong>{{ order().status }}</strong></p>

      <!-- Computed signal replaces calling a method directly in the template! -->
      <button [disabled]="!canCancel()" (click)="cancelled.emit(order().orderId)">
        Cancel Order
      </button>
    </div>
  `
})
export class OrderDetailCardComponent {
  // Modern read-only signal input (cannot be accidentally mutated by child!)
  order = input.required<OrderSummary>();
  cancelled = output<string>();

  // Memoized: only recalculates when 'order' signal changes, NOT on every mousemove/click!
  canCancel = computed(() => this.order().status === 'PENDING');
}
```

```typescript
// LEGACY EQUIVALENT you will see in older Spring + Angular codebases (Angular <= 16)
@Component({
  selector: 'app-order-detail-card',
  templateUrl: './order-detail-card.component.html' // Declared in OrdersModule
})
export class LegacyOrderDetailCardComponent implements OnChanges {
  @Input({ required: true }) order!: OrderSummary;
  @Output() cancelled = new EventEmitter<string>();
  canCancel = false;

  ngOnChanges(changes: SimpleChanges): void {
    if (changes['order']) {
      this.canCancel = this.order.status === 'PENDING';
    }
  }
}
```

---

## 4. Trade-offs & Comparisons

### 4.1 Template Expressions vs `computed()` / Pipes

| Pattern in Template | Re-evaluation Frequency | Impact on Admin Dashboard | Verdict |
|---------------------|------------------------|---------------------------|---------|
| `{{ formatOrderBadge(order) }}` *(method call)* | **Every single Change Detection cycle** (every click, timer, keystroke, HTTP event) | Laggy scrolling, noisy console logs if debugging | **Avoid!** |
| `{{ order.totalAmount \| currency }}` *(Pure Pipe)* | **Only when input `order.totalAmount` reference changes** | Fast, cached by Angular | **Use for formatting** |
| `canCancel()` *(Signal `computed()`)* | **Only when upstream signal dependency changes** | Zero redundant recalculation | **Use for derived state** |

---

## 5. ⚠️ Gotchas (Top Template & Lifecycle Bug Traps)

> **⚠️ Gotcha 1 — Mutating an `@Input()` Object/Array in a Child Component:**  
> JavaScript objects/arrays are passed by reference. If `OrderDetailCardComponent` does `this.order.status = 'CANCELLED'` before the backend confirms, it silently mutates `OrderListComponent`'s list row, breaks `OnPush` change detection, and leaves stale UI if the `POST /cancel` API fails. **Fix:** Treat inputs as immutable (use `readonly` TS types or signal `input()`) and emit an event up to the parent.

> **⚠️ Gotcha 2 — Missing `track` / `trackBy` Destroys DOM & Loses Input Focus:**  
> In legacy `*ngFor="let o of orders"` without `trackBy`, replacing `orders` after a poll or filter refresh destroys every `<tr>` and `<input>` inside the loop and rebuilds them from scratch—wiping scroll position, CSS transitions, and cursor focus. **Fix:** Always add `trackBy` in legacy code (or `track order.orderId` in `@for`, using a unique primitive ID—never `track $index` if items can be reordered or deleted!).

> **⚠️ Gotcha 3 — `NG0100: ExpressionChangedAfterItHasBeenCheckedError`:**  
> In dev mode, Angular checks the template twice per cycle to ensure rendering has no side effects. If `ngAfterViewInit()` (or a getter called in `{{ }}`) changes a property bound in the template (e.g., `this.isLoading = true` after view check), Angular throws `NG0100`. **Fix:** Initialize state in `ngOnInit()` or `computed()`, never mutate template-bound state synchronously inside `ngAfterViewInit()`.

> **⚠️ Gotcha 4 — Component Missing from `imports` (Standalone) or `declarations` (`NgModule`):**  
> Seeing `'app-order-detail-card' is not a known element` or `No pipe found with name 'currency'` (`NG0302`) means the standalone component omitted it from `@Component({ imports: [...] })`, or in legacy `NgModule`s, the module neither declared it nor imported the `SharedModule` exporting it.

> **⚠️ Gotcha 5 — Attribute Binding vs Property Binding (`disabled="false"`):**  
> Writing `<button disabled="false">` passes the **non-empty string `"false"`**, which HTML treats as truthy (`disabled` stays enabled!). Always use bracketed property binding: `[disabled]="false"` or `[disabled]="!canCancel()"`.

---

## 6. 🎯 Interview Tips (Full-Stack / Bug-Fixing Framing)

> **🎯 Interview Tip 1 — Explain Angular's Mental Model Concisely:**  
> *"I think of Angular components as unidirectional ViewModels: parent passes data down via `input()`/`@Input`, child emits events up via `output()`/`@Output`, and shared HTTP/state logic lives in injected `@Injectable` services. Modern Angular 18/19 simplifies boilerplate with standalone components, Signals, and `@if`/`@for` with mandatory `track`."*

> **🎯 Interview Tip 2 — Show Sharp Bug-Spotting Instincts:**  
> *"When debugging an Angular template bug, the first three things I check are: (1) is the template calling a method inside `{{ }}` on every change-detection tick instead of using a `computed()` signal or pure pipe; (2) is a child mutating an `@Input()` reference in place so `ngOnChanges` or `OnPush` misses the update; and (3) did a `*ngFor` omit `trackBy` (or use `track $index`) causing DOM thrashing?"*
