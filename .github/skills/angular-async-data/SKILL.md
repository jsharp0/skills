---
name: Angular Async Data with Signals
description: Handle asynchronous data retrieval in modern Angular (18+) using signals, rxResource, and RxJS. Use when implementing type-ahead search with debouncing and minimum character validation, loading state tracking, page-level search with query parameters, or converting observables to signals. Prioritizes readable code with low cognitive complexity.
---

# Angular Async Data with Signals

Modern Angular async data patterns using signals, rxResource, and RxJS interop for readable, maintainable code with minimal complexity.

## Core Philosophy (2025+)

**Use Signals for:** Local state, UI reactivity, derived values
**Use RxJS for:** Async operations, time-based operators (debounce, throttle), event streams
**Bridge with:** `toSignal()`, `toObservable()`, `rxResource()`

> **Key Principle:** Convert observables to signals at the component boundary. Keep signals pure—never apply time-based operators directly to signals.

## Type-Ahead Search with Minimum Characters

### Pattern: Input Signal → RxJS Pipeline → Signal Result

```typescript
import { Component, signal, computed } from '@angular/core';
import { FormControl, ReactiveFormsModule } from '@angular/forms';
import { toSignal } from '@angular/core/rxjs-interop';
import { debounceTime, distinctUntilChanged, filter, switchMap } from 'rxjs/operators';

@Component({
  selector: 'app-search',
  standalone: true,
  imports: [ReactiveFormsModule],
  template: `
    <input [formControl]="searchControl" placeholder="Type at least 3 characters..." />

    @if (isLoading()) {
      <div>Loading...</div>
    }

    @if (results(); as items) {
      <ul>
        @for (item of items; track item.id) {
          <li>{{ item.name }}</li>
        }
      </ul>
    }
  `
})
export class SearchComponent {
  searchControl = new FormControl('');
  isLoading = signal(false);

  // Convert observable to signal with minimum 3 characters
  results = toSignal(
    this.searchControl.valueChanges.pipe(
      debounceTime(300),
      distinctUntilChanged(),
      filter(value => (value?.length ?? 0) >= 3), // Only search with 3+ chars
      switchMap(query => {
        this.isLoading.set(true);
        return this.searchService.search(query).pipe(
          finalize(() => this.isLoading.set(false))
        );
      })
    ),
    { initialValue: [] }
  );

  constructor(private searchService: SearchService) {}
}
```

**Why this works:**
- ✅ RxJS handles debouncing (time-based operation)
- ✅ `filter()` enforces minimum 3 characters before search
- ✅ `switchMap()` cancels previous requests automatically
- ✅ Signal tracks loading state separately
- ✅ `toSignal()` bridges RxJS → Signal at component boundary

### Alternative: Using rxResource (Experimental)

```typescript
import { Component, signal } from '@angular/core';
import { rxResource } from '@angular/core/rxjs-interop';
import { debounceTime, distinctUntilChanged, filter } from 'rxjs/operators';

@Component({
  selector: 'app-search',
  standalone: true,
  template: `
    <input [(ngModel)]="searchQuery" placeholder="Type at least 3 characters..." />

    @if (searchResults.isLoading()) {
      <div>Loading...</div>
    }

    @if (searchResults.value(); as items) {
      <ul>
        @for (item of items; track item.id) {
          <li>{{ item.name }}</li>
        }
      </ul>
    }

    @if (searchResults.error()) {
      <div>Error: {{ searchResults.error().message }}</div>
    }
  `
})
export class SearchComponent {
  searchQuery = signal('');

  // rxResource automatically provides isLoading, value, error, and status
  searchResults = rxResource({
    request: this.searchQuery,
    loader: ({ request: query }) => {
      if (query.length < 3) return of([]);

      return this.searchService.search(query);
    }
  });

  constructor(private searchService: SearchService) {}
}
```

**Benefits of rxResource:**
- ✅ Built-in `isLoading()`, `value()`, `error()` signals
- ✅ Automatic request cancellation when `request` signal changes
- ✅ No manual subscription management

**Note:** rxResource is experimental as of Angular 19. API may change.

## Page-Level Search with Query Parameters

### Pattern: Query Params → Signal → Data Load

```typescript
import { Component, effect, inject } from '@angular/core';
import { ActivatedRoute, Router } from '@angular/router';
import { toSignal } from '@angular/core/rxjs-interop';
import { map, switchMap } from 'rxjs/operators';

@Component({
  selector: 'app-grid',
  standalone: true,
  template: `
    <input
      [value]="searchTerm()"
      (input)="updateSearch($any($event.target).value)"
      placeholder="Search..."
    />

    <button (click)="updateFilters({ status: 'active' })">Active Only</button>

    @if (isLoading()) {
      <div>Loading...</div>
    }

    @if (data(); as items) {
      <table>
        @for (item of items; track item.id) {
          <tr><td>{{ item.name }}</td></tr>
        }
      </table>
    }
  `
})
export class GridComponent {
  private route = inject(ActivatedRoute);
  private router = inject(Router);
  private dataService = inject(DataService);

  isLoading = signal(false);

  // Convert query params to signal
  queryParams = toSignal(
    this.route.queryParamMap.pipe(
      map(params => ({
        search: params.get('search') || '',
        status: params.get('status') || 'all',
        page: Number(params.get('page')) || 1
      }))
    ),
    { initialValue: { search: '', status: 'all', page: 1 } }
  );

  // Extract individual params as computed signals
  searchTerm = computed(() => this.queryParams().search);
  status = computed(() => this.queryParams().status);
  page = computed(() => this.queryParams().page);

  // Load data reactively when query params change
  data = toSignal(
    toObservable(this.queryParams).pipe(
      debounceTime(300), // Debounce param changes
      switchMap(params => {
        this.isLoading.set(true);
        return this.dataService.getData(params).pipe(
          finalize(() => this.isLoading.set(false))
        );
      })
    ),
    { initialValue: [] }
  );

  // Update query params (preserves other params)
  updateSearch(search: string) {
    this.router.navigate([], {
      queryParams: { search, page: 1 }, // Reset to page 1 on search
      queryParamsHandling: 'merge'
    });
  }

  updateFilters(filters: Record<string, any>) {
    this.router.navigate([], {
      queryParams: { ...filters, page: 1 },
      queryParamsHandling: 'merge'
    });
  }
}
```

**Why this pattern:**
- ✅ Query params persist across navigation
- ✅ Users can bookmark/share filtered URLs
- ✅ Browser back/forward works correctly
- ✅ Reactive: data reloads when query params change
- ✅ Debouncing prevents excessive API calls

### Cleaner Alternative: Using Effect for Side Effects

```typescript
export class GridComponent {
  private route = inject(ActivatedRoute);
  private dataService = inject(DataService);

  isLoading = signal(false);
  data = signal<Item[]>([]);

  queryParams = toSignal(
    this.route.queryParamMap.pipe(
      map(params => ({
        search: params.get('search') || '',
        status: params.get('status') || 'all'
      }))
    ),
    { initialValue: { search: '', status: 'all' } }
  );

  constructor() {
    // Effect runs when queryParams signal changes
    effect(() => {
      const params = this.queryParams();

      this.isLoading.set(true);
      this.dataService.getData(params).subscribe({
        next: data => {
          this.data.set(data);
          this.isLoading.set(false);
        },
        error: () => this.isLoading.set(false)
      });
    });
  }
}
```

**When to use effects:**
- When you need to perform side effects reactively
- Simpler than observable chains for straightforward scenarios
- Be cautious: effects run eagerly and can't be composed like observables

## Loading State Patterns

### Pattern 1: Simple Signal

```typescript
export class DataComponent {
  isLoading = signal(false);
  data = signal<Item[]>([]);

  loadData() {
    this.isLoading.set(true);
    this.dataService.getData().subscribe({
      next: data => {
        this.data.set(data);
        this.isLoading.set(false);
      },
      error: () => this.isLoading.set(false)
    });
  }
}
```

### Pattern 2: Resource Status (with rxResource)

```typescript
export class DataComponent {
  dataResource = rxResource({
    request: this.refreshTrigger,
    loader: () => this.dataService.getData()
  });

  // Built-in status signals:
  // dataResource.isLoading() → boolean
  // dataResource.value() → T | undefined
  // dataResource.error() → unknown
  // dataResource.status() → 'idle' | 'loading' | 'error' | 'success'

  refreshTrigger = signal(0);

  refresh() {
    this.refreshTrigger.update(v => v + 1);
  }
}
```

### Pattern 3: Computed Loading States

```typescript
export class DataComponent {
  loadingUsers = signal(false);
  loadingPosts = signal(false);
  loadingComments = signal(false);

  // Derived loading state
  isAnyLoading = computed(() =>
    this.loadingUsers() || this.loadingPosts() || this.loadingComments()
  );

  isAllLoaded = computed(() =>
    !this.loadingUsers() && !this.loadingPosts() && !this.loadingComments()
  );
}
```

## Service Layer Patterns

### Pattern 1: Service Returns Observables (Recommended)

```typescript
@Injectable({ providedIn: 'root' })
export class DataService {
  private http = inject(HttpClient);

  // Services return Observables
  search(query: string): Observable<Item[]> {
    return this.http.get<Item[]>(`/api/search?q=${query}`);
  }

  getData(params: SearchParams): Observable<Item[]> {
    return this.http.get<Item[]>('/api/items', { params: params as any });
  }
}

// Component converts to signals
export class MyComponent {
  searchResults = toSignal(
    this.dataService.search('angular'),
    { initialValue: [] }
  );
}
```

**Why:**
- ✅ Services stay framework-agnostic
- ✅ Easier to test
- ✅ Components decide how to consume (signal, observable, promise)
- ✅ Better composability with RxJS operators

### Pattern 2: Service with Signal Cache (Advanced)

```typescript
@Injectable({ providedIn: 'root' })
export class UserService {
  private http = inject(HttpClient);
  private cache = signal<Map<number, User>>(new Map());

  // Expose read-only signal
  users = this.cache.asReadonly();

  getUser(id: number): Observable<User> {
    const cached = this.cache().get(id);
    if (cached) return of(cached);

    return this.http.get<User>(`/api/users/${id}`).pipe(
      tap(user => {
        this.cache.update(map => new Map(map).set(id, user));
      })
    );
  }
}
```

## Common Pitfalls to Avoid

### ❌ DON'T: Debounce signals directly

```typescript
// WRONG - signals are not streams
const debouncedSignal = debounce(mySignal, 300); // Doesn't exist!
```

### ✅ DO: Use RxJS for time-based operations

```typescript
// CORRECT
const debounced = toSignal(
  toObservable(mySignal).pipe(debounceTime(300)),
  { initialValue: '' }
);
```

### ❌ DON'T: Subscribe in templates

```typescript
// WRONG - causes memory leaks
template: `{{ dataService.getData() | async }}`
```

### ✅ DO: Convert to signals in component

```typescript
// CORRECT
data = toSignal(this.dataService.getData(), { initialValue: [] });
template: `{{ data() }}`
```

### ❌ DON'T: Mutate signal values

```typescript
// WRONG
const items = signal([1, 2, 3]);
items().push(4); // Mutates, doesn't trigger updates!
```

### ✅ DO: Use update() or set() with new references

```typescript
// CORRECT
items.update(current => [...current, 4]);
// OR
items.set([...items(), 4]);
```

## Testing Patterns

### Testing Components with Signals

```typescript
describe('SearchComponent', () => {
  it('should only search with 3+ characters', fakeAsync(() => {
    const component = new SearchComponent(mockService);

    component.searchControl.setValue('ab');
    tick(300);

    expect(mockService.search).not.toHaveBeenCalled();

    component.searchControl.setValue('abc');
    tick(300);

    expect(mockService.search).toHaveBeenCalledWith('abc');
  }));

  it('should track loading state', fakeAsync(() => {
    const component = new SearchComponent(mockService);

    expect(component.isLoading()).toBe(false);

    component.searchControl.setValue('test');
    tick(300);

    expect(component.isLoading()).toBe(true);

    tick(); // Complete observable
    expect(component.isLoading()).toBe(false);
  }));
});
```

## Quick Decision Guide

### Type-Ahead Search in a Single Control
→ Use `FormControl` + `valueChanges` + `filter(length >= 3)` + `debounceTime()` + `toSignal()`

### Page-Level Grid Search
→ Use query parameters + `toSignal(route.queryParamMap)` + router navigation

### Simple Data Fetch
→ Use `toSignal(http.get(...), { initialValue: [] })`

### Complex Data with Status Tracking
→ Use `rxResource()` (experimental) or manual signal + observable pattern

### Service Layer
→ Return `Observable<T>`, let components convert to signals

## Performance Tips

1. **Use `switchMap` for user-triggered searches** (cancels previous requests)
2. **Use `exhaustMap` for button clicks** (ignores new clicks while loading)
3. **Use `distinctUntilChanged()` to prevent duplicate API calls**
4. **Debounce at 300ms for search, 150ms for filters**
5. **Set `initialValue` in `toSignal()` to avoid undefined checks**
6. **Use `computed()` for derived state instead of creating new observables**

## See Also

- [Signal and Observable Interop Patterns](references/signal-observable-interop.md)
- [Query Parameter Routing Examples](references/query-param-routing.md)
- [RxJS Operators Quick Reference](references/rxjs-operators.md)
