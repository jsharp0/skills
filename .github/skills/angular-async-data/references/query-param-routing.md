# Query Parameter Routing Examples

Complete patterns for handling query parameters with Angular signals and reactive routing.

## Why Use Query Parameters for Search/Filtering?

**Benefits:**
- ✅ Shareable URLs (users can bookmark or share filtered views)
- ✅ Browser back/forward navigation works correctly
- ✅ Preserves state across page reloads
- ✅ Deep linking support
- ✅ Better UX for multi-filter scenarios

**When to use:**
- Page-level search and filtering
- Pagination
- Sorting
- Tab selection that should persist
- Any UI state that benefits from being in the URL

**When NOT to use:**
- Temporary UI state (dropdown open/closed, modal visibility)
- Sensitive data (passwords, tokens)
- Frequently changing values (typing in progress)
- Component-local state

## Basic Pattern: Reading Query Params

### Using toSignal (Recommended)

```typescript
import { Component, inject } from '@angular/core';
import { ActivatedRoute } from '@angular/router';
import { toSignal } from '@angular/core/rxjs-interop';
import { map } from 'rxjs/operators';

@Component({
  selector: 'app-products'
})
export class ProductsComponent {
  private route = inject(ActivatedRoute);

  // Convert queryParamMap to signal
  queryParams = toSignal(
    this.route.queryParamMap.pipe(
      map(params => ({
        search: params.get('search') || '',
        category: params.get('category') || 'all',
        minPrice: Number(params.get('minPrice')) || 0,
        maxPrice: Number(params.get('maxPrice')) || 1000,
        page: Number(params.get('page')) || 1,
        sort: params.get('sort') || 'name'
      }))
    ),
    { initialValue: {
      search: '',
      category: 'all',
      minPrice: 0,
      maxPrice: 1000,
      page: 1,
      sort: 'name'
    }}
  );

  // Extract individual params as computed signals
  searchTerm = computed(() => this.queryParams().search);
  category = computed(() => this.queryParams().category);
  page = computed(() => this.queryParams().page);
}
```

### Type-Safe Query Params

```typescript
interface ProductFilters {
  search: string;
  category: string;
  minPrice: number;
  maxPrice: number;
  page: number;
  sort: 'name' | 'price' | 'date';
}

export class ProductsComponent {
  private route = inject(ActivatedRoute);

  private defaultFilters: ProductFilters = {
    search: '',
    category: 'all',
    minPrice: 0,
    maxPrice: 1000,
    page: 1,
    sort: 'name'
  };

  queryParams = toSignal(
    this.route.queryParamMap.pipe(
      map(params => this.parseFilters(params))
    ),
    { initialValue: this.defaultFilters }
  );

  private parseFilters(params: ParamMap): ProductFilters {
    return {
      search: params.get('search') || this.defaultFilters.search,
      category: params.get('category') || this.defaultFilters.category,
      minPrice: Number(params.get('minPrice')) || this.defaultFilters.minPrice,
      maxPrice: Number(params.get('maxPrice')) || this.defaultFilters.maxPrice,
      page: Number(params.get('page')) || this.defaultFilters.page,
      sort: (params.get('sort') as ProductFilters['sort']) || this.defaultFilters.sort
    };
  }
}
```

## Updating Query Parameters

### Pattern 1: Merge with Existing Params

```typescript
import { Router } from '@angular/router';

export class ProductsComponent {
  private router = inject(Router);

  updateSearch(search: string) {
    this.router.navigate([], {
      queryParams: { search, page: 1 }, // Reset page on new search
      queryParamsHandling: 'merge' // Preserve other params
    });
  }

  updateCategory(category: string) {
    this.router.navigate([], {
      queryParams: { category, page: 1 },
      queryParamsHandling: 'merge'
    });
  }

  nextPage() {
    const currentPage = this.queryParams().page;
    this.router.navigate([], {
      queryParams: { page: currentPage + 1 },
      queryParamsHandling: 'merge'
    });
  }
}
```

### Pattern 2: Replace All Params

```typescript
export class ProductsComponent {
  resetFilters() {
    this.router.navigate([], {
      queryParams: {}, // Clear all
      queryParamsHandling: '' // Don't merge
    });
  }

  applyFilters(filters: ProductFilters) {
    this.router.navigate([], {
      queryParams: filters,
      queryParamsHandling: '' // Replace all params
    });
  }
}
```

### Pattern 3: Helper Method for Updates

```typescript
export class ProductsComponent {
  private updateParams(params: Partial<ProductFilters>) {
    this.router.navigate([], {
      queryParams: params,
      queryParamsHandling: 'merge',
      replaceUrl: true // Don't add to browser history
    });
  }

  updateSearch(search: string) {
    this.updateParams({ search, page: 1 });
  }

  updateSort(sort: string) {
    this.updateParams({ sort, page: 1 });
  }

  clearFilters() {
    this.updateParams({
      search: '',
      category: 'all',
      minPrice: 0,
      maxPrice: 1000,
      page: 1
    });
  }
}
```

## Reactive Data Loading from Query Params

### Pattern 1: Using toSignal Chain

```typescript
export class ProductsComponent {
  private route = inject(ActivatedRoute);
  private productService = inject(ProductService);

  queryParams = toSignal(
    this.route.queryParamMap.pipe(
      map(params => this.parseFilters(params))
    ),
    { initialValue: this.defaultFilters }
  );

  isLoading = signal(false);

  // Automatically reload when query params change
  products = toSignal(
    toObservable(this.queryParams).pipe(
      debounceTime(300), // Debounce rapid param changes
      tap(() => this.isLoading.set(true)),
      switchMap(params =>
        this.productService.getProducts(params).pipe(
          finalize(() => this.isLoading.set(false))
        )
      )
    ),
    { initialValue: [] }
  );
}
```

### Pattern 2: Using rxResource (Experimental)

```typescript
export class ProductsComponent {
  private route = inject(ActivatedRoute);

  queryParams = toSignal(
    this.route.queryParamMap.pipe(
      map(params => this.parseFilters(params))
    ),
    { initialValue: this.defaultFilters }
  );

  products = rxResource({
    request: this.queryParams,
    loader: ({ request: params }) =>
      this.productService.getProducts(params)
  });

  // Built-in signals:
  // products.value() → Product[]
  // products.isLoading() → boolean
  // products.error() → unknown
}
```

### Pattern 3: Using Effect for Side Effects

```typescript
export class ProductsComponent {
  private route = inject(ActivatedRoute);
  private productService = inject(ProductService);

  queryParams = toSignal(
    this.route.queryParamMap.pipe(
      map(params => this.parseFilters(params))
    ),
    { initialValue: this.defaultFilters }
  );

  isLoading = signal(false);
  products = signal<Product[]>([]);
  error = signal<string | null>(null);

  constructor() {
    effect(() => {
      const params = this.queryParams();

      this.isLoading.set(true);
      this.error.set(null);

      this.productService.getProducts(params).subscribe({
        next: products => {
          this.products.set(products);
          this.isLoading.set(false);
        },
        error: err => {
          this.error.set(err.message);
          this.isLoading.set(false);
        }
      });
    });
  }
}
```

## Complete Example: Searchable Product Grid

```typescript
import { Component, computed, inject, signal } from '@angular/core';
import { ActivatedRoute, Router } from '@angular/router';
import { toSignal, toObservable } from '@angular/core/rxjs-interop';
import { debounceTime, switchMap, finalize } from 'rxjs/operators';

interface ProductFilters {
  search: string;
  category: string;
  sort: 'name' | 'price' | 'date';
  page: number;
  pageSize: number;
}

@Component({
  selector: 'app-products',
  standalone: true,
  template: `
    <div class="filters">
      <input
        type="search"
        [value]="filters().search"
        (input)="updateSearch($any($event.target).value)"
        placeholder="Search products..."
      />

      <select
        [value]="filters().category"
        (change)="updateCategory($any($event.target).value)"
      >
        <option value="all">All Categories</option>
        <option value="electronics">Electronics</option>
        <option value="clothing">Clothing</option>
        <option value="books">Books</option>
      </select>

      <select
        [value]="filters().sort"
        (change)="updateSort($any($event.target).value)"
      >
        <option value="name">Name</option>
        <option value="price">Price</option>
        <option value="date">Date</option>
      </select>

      <button (click)="clearFilters()">Clear Filters</button>
    </div>

    @if (isLoading()) {
      <div class="loading">Loading products...</div>
    }

    @if (error()) {
      <div class="error">{{ error() }}</div>
    }

    <div class="products">
      @for (product of products(); track product.id) {
        <div class="product-card">
          <h3>{{ product.name }}</h3>
          <p>{{ product.price | currency }}</p>
        </div>
      }
      @empty {
        <p>No products found</p>
      }
    </div>

    <div class="pagination">
      <button
        (click)="previousPage()"
        [disabled]="filters().page === 1"
      >
        Previous
      </button>
      <span>Page {{ filters().page }}</span>
      <button (click)="nextPage()">Next</button>
    </div>
  `
})
export class ProductsComponent {
  private route = inject(ActivatedRoute);
  private router = inject(Router);
  private productService = inject(ProductService);

  private defaultFilters: ProductFilters = {
    search: '',
    category: 'all',
    sort: 'name',
    page: 1,
    pageSize: 20
  };

  // Parse query params into signal
  filters = toSignal(
    this.route.queryParamMap.pipe(
      map(params => ({
        search: params.get('search') || this.defaultFilters.search,
        category: params.get('category') || this.defaultFilters.category,
        sort: (params.get('sort') as any) || this.defaultFilters.sort,
        page: Number(params.get('page')) || this.defaultFilters.page,
        pageSize: this.defaultFilters.pageSize
      }))
    ),
    { initialValue: this.defaultFilters }
  );

  isLoading = signal(false);
  error = signal<string | null>(null);

  // Load products reactively based on filters
  products = toSignal(
    toObservable(this.filters).pipe(
      debounceTime(300),
      tap(() => {
        this.isLoading.set(true);
        this.error.set(null);
      }),
      switchMap(filters =>
        this.productService.getProducts(filters).pipe(
          catchError(err => {
            this.error.set(err.message);
            return of([]);
          }),
          finalize(() => this.isLoading.set(false))
        )
      )
    ),
    { initialValue: [] }
  );

  // Helper to update query params
  private updateParams(params: Partial<ProductFilters>) {
    this.router.navigate([], {
      queryParams: params,
      queryParamsHandling: 'merge'
    });
  }

  updateSearch(search: string) {
    this.updateParams({ search, page: 1 });
  }

  updateCategory(category: string) {
    this.updateParams({ category, page: 1 });
  }

  updateSort(sort: string) {
    this.updateParams({ sort, page: 1 });
  }

  nextPage() {
    this.updateParams({ page: this.filters().page + 1 });
  }

  previousPage() {
    if (this.filters().page > 1) {
      this.updateParams({ page: this.filters().page - 1 });
    }
  }

  clearFilters() {
    this.router.navigate([], {
      queryParams: {}
    });
  }
}
```

## Advanced Patterns

### Pattern: Validating Query Params

```typescript
export class ProductsComponent {
  private parseFilters(params: ParamMap): ProductFilters {
    const page = Number(params.get('page')) || 1;
    const minPrice = Number(params.get('minPrice')) || 0;
    const maxPrice = Number(params.get('maxPrice')) || 1000;

    return {
      search: this.sanitizeSearch(params.get('search') || ''),
      category: this.validateCategory(params.get('category')),
      minPrice: Math.max(0, minPrice),
      maxPrice: Math.min(10000, Math.max(minPrice, maxPrice)),
      page: Math.max(1, page),
      sort: this.validateSort(params.get('sort'))
    };
  }

  private sanitizeSearch(value: string): string {
    return value.trim().slice(0, 100); // Max 100 chars
  }

  private validateCategory(value: string | null): string {
    const valid = ['all', 'electronics', 'clothing', 'books'];
    return valid.includes(value || '') ? value! : 'all';
  }

  private validateSort(value: string | null): 'name' | 'price' | 'date' {
    const valid: Array<'name' | 'price' | 'date'> = ['name', 'price', 'date'];
    return valid.includes(value as any) ? (value as any) : 'name';
  }
}
```

### Pattern: Syncing Form with Query Params

```typescript
export class FilterFormComponent {
  private route = inject(ActivatedRoute);
  private router = inject(Router);

  filterForm = new FormGroup({
    search: new FormControl(''),
    category: new FormControl('all'),
    minPrice: new FormControl(0),
    maxPrice: new FormControl(1000)
  });

  constructor() {
    // Initialize form from query params
    this.route.queryParamMap.pipe(
      take(1)
    ).subscribe(params => {
      this.filterForm.patchValue({
        search: params.get('search') || '',
        category: params.get('category') || 'all',
        minPrice: Number(params.get('minPrice')) || 0,
        maxPrice: Number(params.get('maxPrice')) || 1000
      });
    });

    // Update query params when form changes
    this.filterForm.valueChanges.pipe(
      debounceTime(300),
      distinctUntilChanged((a, b) => JSON.stringify(a) === JSON.stringify(b))
    ).subscribe(values => {
      this.router.navigate([], {
        queryParams: { ...values, page: 1 },
        queryParamsHandling: 'merge'
      });
    });
  }
}
```

### Pattern: Multiple Route Segments + Query Params

```typescript
// Route: /products/:category?search=...&sort=...
export class CategoryProductsComponent {
  private route = inject(ActivatedRoute);

  // Combine route params and query params
  routeState = toSignal(
    combineLatest([
      this.route.paramMap,
      this.route.queryParamMap
    ]).pipe(
      map(([params, queryParams]) => ({
        category: params.get('category') || 'all',
        search: queryParams.get('search') || '',
        sort: queryParams.get('sort') || 'name',
        page: Number(queryParams.get('page')) || 1
      }))
    ),
    { initialValue: {
      category: 'all',
      search: '',
      sort: 'name',
      page: 1
    }}
  );

  products = toSignal(
    toObservable(this.routeState).pipe(
      debounceTime(300),
      switchMap(state => this.productService.getProducts(state))
    ),
    { initialValue: [] }
  );

  updateSearch(search: string) {
    // Navigate keeps category param, updates query param
    this.router.navigate([], {
      queryParams: { search, page: 1 },
      queryParamsHandling: 'merge'
    });
  }
}
```

## Performance Tips

1. **Use `replaceUrl: true`** for rapid filter changes to avoid cluttering browser history:
   ```typescript
   this.router.navigate([], {
     queryParams: { search },
     queryParamsHandling: 'merge',
     replaceUrl: true // Don't create history entry
   });
   ```

2. **Debounce query param updates** for search inputs:
   ```typescript
   searchControl.valueChanges.pipe(
     debounceTime(300),
     tap(search => this.updateParams({ search }))
   ).subscribe();
   ```

3. **Use `distinctUntilChanged`** to prevent duplicate API calls:
   ```typescript
   toObservable(this.queryParams).pipe(
     distinctUntilChanged((a, b) => JSON.stringify(a) === JSON.stringify(b)),
     switchMap(params => this.api.get(params))
   )
   ```

4. **Reset page to 1** when changing search/filters:
   ```typescript
   updateSearch(search: string) {
     this.updateParams({ search, page: 1 }); // Always reset page
   }
   ```

## Common Mistakes

### ❌ Not Resetting Page on Filter Change

```typescript
// BAD - page might not have results with new filter
updateCategory(category: string) {
  this.updateParams({ category }); // Page stays same!
}

// GOOD
updateCategory(category: string) {
  this.updateParams({ category, page: 1 });
}
```

### ❌ Not Debouncing Rapid Changes

```typescript
// BAD - API call on every keystroke
searchControl.valueChanges.subscribe(search => {
  this.updateParams({ search });
});

// GOOD
searchControl.valueChanges.pipe(
  debounceTime(300)
).subscribe(search => {
  this.updateParams({ search });
});
```

### ❌ Subscribing to Route Params Without Cleanup

```typescript
// BAD
ngOnInit() {
  this.route.queryParams.subscribe(params => {
    // Memory leak! Subscription never cleaned up
  });
}

// GOOD - use toSignal (auto cleanup)
queryParams = toSignal(
  this.route.queryParamMap.pipe(map(params => ...)),
  { initialValue: {} }
);

// ALSO GOOD - use takeUntilDestroyed
ngOnInit() {
  this.route.queryParams.pipe(
    takeUntilDestroyed(this.destroyRef)
  ).subscribe(params => {
    // Cleaned up automatically
  });
}
```
