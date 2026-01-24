---
name: Angular Async Data with Signals
description: Handle asynchronous data retrieval in modern Angular (18+) using signals and RxJS. Use when implementing type-ahead search with debouncing and minimum character validation, loading state tracking, page-level search with query parameters, or converting observables to signals. Prioritizes readable code with low cognitive complexity and proper error handling in services.
---

# Angular Async Data with Signals

Modern Angular async data patterns using signals and RxJS interop for readable, maintainable code with minimal complexity.

## Core Philosophy (2025+)

**Use Signals for:** Local state, UI reactivity, derived values
**Use RxJS for:** Async operations, time-based operators (debounce, throttle), event streams
**Bridge with:** `toSignal()`, `toObservable()`
**Error Handling:** Handle errors in services, not components (services return safe fallback values)

> **Key Principle:** Convert observables to signals at the component boundary. Keep signals pure—never apply time-based operators directly to signals.

## Type-Ahead Search with Minimum Characters

### Pattern: Input Signal → RxJS Pipeline → Signal Result

```typescript
import { Component, signal, inject } from '@angular/core';
import { FormControl, ReactiveFormsModule } from '@angular/forms';
import { toSignal } from '@angular/core/rxjs-interop';
import { debounceTime, distinctUntilChanged, filter, switchMap, finalize } from 'rxjs/operators';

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
        @empty {
          <li>No results found</li>
        }
      </ul>
    }
  `
})
export class SearchComponent {
  private searchService = inject(SearchService);

  searchControl = new FormControl('');
  isLoading = signal(false);

  // Convert observable to signal with minimum 3 characters
  results = toSignal(
    this.searchControl.valueChanges.pipe(
      debounceTime(300),
      distinctUntilChanged(),
      filter(value => (value?.length ?? 0) >= 3), // Only search with 3+ chars
      tap(() => this.isLoading.set(true)),
      switchMap(query => this.searchService.search(query)), // Service handles errors
      finalize(() => this.isLoading.set(false))
    ),
    { initialValue: [] }
  );
}

// Service with error handling
@Injectable({ providedIn: 'root' })
export class SearchService {
  private http = inject(HttpClient);

  search(query: string): Observable<Item[]> {
    return this.http.get<Item[]>(`/api/search?q=${query}`).pipe(
      catchError(error => {
        console.error('Search failed:', error);
        return of([]); // Return empty array on error
      })
    );
  }
}
```

**Why this works:**
- ✅ RxJS handles debouncing (time-based operation)
- ✅ `filter()` enforces minimum 3 characters before search
- ✅ `switchMap()` cancels previous requests automatically
- ✅ Signal tracks loading state separately
- ✅ `toSignal()` bridges RxJS → Signal at component boundary
- ✅ Service handles errors and returns empty array on failure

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
      tap(() => this.isLoading.set(true)),
      switchMap(params => this.dataService.getData(params)), // Service handles errors
      finalize(() => this.isLoading.set(false))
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
      this.dataService.getData(params).subscribe(data => {
        this.data.set(data);
        this.isLoading.set(false);
      });
      // No error handling needed - service handles it
    });
  }
}
```

**When to use effects:**
- When you need to perform side effects reactively
- Simpler than observable chains for straightforward scenarios
- Be cautious: effects run eagerly and can't be composed like observables

## Loading State Patterns

### Pattern 1: Simple Signal with Reactive Data

```typescript
export class DataComponent {
  private dataService = inject(DataService);

  isLoading = signal(false);

  // Service handles errors and returns fallback values
  data = toSignal(
    this.trigger$.pipe(
      tap(() => this.isLoading.set(true)),
      switchMap(() => this.dataService.getData()),
      finalize(() => this.isLoading.set(false))
    ),
    { initialValue: [] }
  );
}
```

### Pattern 2: Manual Load with Signal State

```typescript
export class DataComponent {
  isLoading = signal(false);
  data = signal<Item[]>([]);

  loadData() {
    this.isLoading.set(true);
    this.dataService.getData().subscribe(data => {
      this.data.set(data);
      this.isLoading.set(false);
    });
    // No error handling needed - service handles it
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

### Pattern: Service Returns Observables with Error Handling (Recommended)

```typescript
@Injectable({ providedIn: 'root' })
export class DataService {
  private http = inject(HttpClient);

  // Service handles errors and returns safe fallback values
  search(query: string): Observable<Item[]> {
    return this.http.get<Item[]>(`/api/search?q=${query}`).pipe(
      catchError(error => {
        console.error('Search failed:', error);
        return of([]); // Return empty array on error
      })
    );
  }

  getData(params: SearchParams): Observable<Item[]> {
    return this.http.get<Item[]>('/api/items', { params: params as any }).pipe(
      retry(2), // Retry failed requests twice
      catchError(error => {
        console.error('Failed to load data:', error);
        return of([]); // Return empty array on error
      })
    );
  }

  // For operations that need error notification, return error state
  saveData(item: Item): Observable<{ success: boolean; error?: string }> {
    return this.http.post<Item>('/api/items', item).pipe(
      map(() => ({ success: true })),
      catchError(error => of({ success: false, error: error.message }))
    );
  }
}

// Component stays simple - no error handling needed
export class MyComponent {
  searchResults = toSignal(
    this.dataService.search('angular'),
    { initialValue: [] }
  );
}
```

**Why handle errors in services:**
- ✅ Components stay simple and focused on presentation
- ✅ Consistent error handling across the application
- ✅ Services can provide sensible fallback values
- ✅ Easier to test (one place to test error scenarios)
- ✅ No need for error state in every component
- ✅ Services stay framework-agnostic and reusable

### Advanced: Service with Signal Cache and Error Handling

```typescript
@Injectable({ providedIn: 'root' })
export class UserService {
  private http = inject(HttpClient);
  private cache = signal<Map<number, User>>(new Map());

  // Expose read-only signal
  users = this.cache.asReadonly();

  getUser(id: number): Observable<User | null> {
    const cached = this.cache().get(id);
    if (cached) return of(cached);

    return this.http.get<User>(`/api/users/${id}`).pipe(
      tap(user => {
        this.cache.update(map => new Map(map).set(id, user));
      }),
      catchError(error => {
        console.error(`Failed to load user ${id}:`, error);
        return of(null); // Return null on error
      })
    );
  }

  clearCache() {
    this.cache.set(new Map());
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

### ❌ DON'T: Handle errors in components

```typescript
// WRONG - error handling in component
results = toSignal(
  this.searchControl.valueChanges.pipe(
    switchMap(query =>
      this.searchService.search(query).pipe(
        catchError(() => of([])) // Don't do this in component!
      )
    )
  ),
  { initialValue: [] }
);
```

### ✅ DO: Handle errors in services

```typescript
// CORRECT - service handles errors
@Injectable({ providedIn: 'root' })
export class SearchService {
  search(query: string): Observable<Item[]> {
    return this.http.get<Item[]>(`/api/search?q=${query}`).pipe(
      catchError(error => {
        console.error('Search failed:', error);
        return of([]);
      })
    );
  }
}

// Component stays clean
results = toSignal(
  this.searchControl.valueChanges.pipe(
    switchMap(query => this.searchService.search(query))
  ),
  { initialValue: [] }
);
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
→ Use `toSignal(service.getData(), { initialValue: [] })`

### Loading State Tracking
→ Use `signal(false)` + `tap()` to set true + `finalize()` to set false

### Service Layer
→ Return `Observable<T>` with error handling (`catchError` + fallback values)

### Error Handling
→ Handle in services with `catchError()`, return safe fallback values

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
