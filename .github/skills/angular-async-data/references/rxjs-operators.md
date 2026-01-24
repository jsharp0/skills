# RxJS Operators Quick Reference

Essential RxJS operators for Angular async data handling, optimized for use with signals.

## Transformation Operators

### map - Transform Each Value

```typescript
// Transform emitted values
const userIds$ = users$.pipe(
  map(users => users.map(u => u.id))
);

// Extract property
const names$ = users$.pipe(
  map(users => users.map(u => u.name))
);

// With signals
const userNames = toSignal(
  this.userService.getUsers().pipe(
    map(users => users.map(u => u.name))
  ),
  { initialValue: [] }
);
```

### switchMap - Cancel Previous, Switch to New

**Use for:** Search requests, route param changes, user-triggered operations

```typescript
// Type-ahead search
const results = toSignal(
  this.searchControl.valueChanges.pipe(
    debounceTime(300),
    switchMap(query => this.searchService.search(query))
    // Previous search cancelled when query changes
  ),
  { initialValue: [] }
);

// Route param navigation
const user = toSignal(
  this.route.paramMap.pipe(
    map(params => params.get('id')),
    switchMap(id => this.userService.getUser(id))
    // Cancels previous user request when ID changes
  ),
  { initialValue: null }
);
```

### concatMap - Wait for Previous to Complete

**Use for:** Sequential operations, preserving order

```typescript
// Process items one at a time, in order
const results = toSignal(
  this.items$.pipe(
    concatMap(item => this.processItem(item))
    // Waits for each item to complete before starting next
  ),
  { initialValue: [] }
);

// Sequential file uploads
uploadFiles(files: File[]) {
  from(files).pipe(
    concatMap(file => this.uploadService.upload(file))
  ).subscribe();
}
```

### mergeMap - Run in Parallel

**Use for:** Parallel operations, don't care about order

```typescript
// Fetch multiple users in parallel
const users = toSignal(
  this.userIds$.pipe(
    mergeMap(ids => from(ids).pipe(
      mergeMap(id => this.userService.getUser(id))
    ))
  ),
  { initialValue: [] }
);

// Limit concurrency with second parameter
const controlled = source$.pipe(
  mergeMap(item => this.process(item), 3) // Max 3 concurrent
);
```

### exhaustMap - Ignore New While Busy

**Use for:** Button clicks, form submissions (prevent double-submit)

```typescript
// Prevent double-click on submit button
this.submitButton$.pipe(
  exhaustMap(() => this.formService.submit(this.form.value))
  // Ignores new clicks while request is in progress
).subscribe();

// Login button
login$ = new Subject<void>();

loginResult = toSignal(
  this.login$.pipe(
    exhaustMap(() => this.authService.login(this.credentials))
    // Ignores rapid clicks
  ),
  { initialValue: null }
);
```

## Filtering Operators

### filter - Only Emit Matching Values

```typescript
// Only search with 3+ characters
const results = toSignal(
  this.searchControl.valueChanges.pipe(
    filter(value => (value?.length ?? 0) >= 3),
    debounceTime(300),
    switchMap(query => this.searchService.search(query))
  ),
  { initialValue: [] }
);

// Only truthy values
const validUsers = toSignal(
  this.user$.pipe(
    filter(user => user !== null && user !== undefined)
  ),
  { initialValue: null }
);

// Type guard
const activeUsers = toSignal(
  this.users$.pipe(
    filter((users): users is User[] => users.length > 0)
  ),
  { initialValue: [] }
);
```

### distinctUntilChanged - Skip Duplicate Values

```typescript
// Prevent duplicate API calls
const data = toSignal(
  this.filters$.pipe(
    distinctUntilChanged(),
    switchMap(filters => this.api.getData(filters))
  ),
  { initialValue: [] }
);

// Custom comparison
const users = toSignal(
  this.userFilters$.pipe(
    distinctUntilChanged(
      (prev, curr) => JSON.stringify(prev) === JSON.stringify(curr)
    ),
    switchMap(filters => this.userService.getUsers(filters))
  ),
  { initialValue: [] }
);

// Compare by property
const byId = source$.pipe(
  distinctUntilChanged((a, b) => a.id === b.id)
);
```

### take - Emit First N Values Then Complete

```typescript
// Get first emission only
this.route.queryParams.pipe(
  take(1)
).subscribe(params => {
  // Initialize form once
  this.form.patchValue(params);
});

// First 5 items
const firstFive = toSignal(
  this.items$.pipe(take(5)),
  { initialValue: [] }
);
```

### takeUntil - Emit Until Another Observable Emits

```typescript
// Stop when component destroys
private destroy$ = new Subject<void>();

ngOnInit() {
  this.data$.pipe(
    takeUntil(this.destroy$)
  ).subscribe(data => this.handleData(data));
}

ngOnDestroy() {
  this.destroy$.next();
  this.destroy$.complete();
}
```

### takeUntilDestroyed - Auto-Cleanup (Angular 16+)

```typescript
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';

export class MyComponent {
  private destroyRef = inject(DestroyRef);

  constructor() {
    this.data$.pipe(
      takeUntilDestroyed(this.destroyRef)
    ).subscribe(data => this.handleData(data));
  }
}

// Or without destroyRef (in injection context)
export class MyComponent {
  constructor() {
    this.data$.pipe(
      takeUntilDestroyed() // Injects DestroyRef automatically
    ).subscribe(data => this.handleData(data));
  }
}
```

## Timing Operators

### debounceTime - Wait for Silence

**Use for:** Search inputs, resize events, rapid user input

```typescript
// Wait 300ms after user stops typing
const searchResults = toSignal(
  this.searchControl.valueChanges.pipe(
    debounceTime(300),
    switchMap(query => this.searchService.search(query))
  ),
  { initialValue: [] }
);

// Different durations for different use cases:
// - Search: 300-500ms
// - Filters: 150-300ms
// - Autocomplete: 200-400ms
// - Window resize: 150-250ms
```

### throttleTime - Emit First, Then Ignore for Duration

**Use for:** Scroll events, mouse movements, rapid clicks

```typescript
// Handle scroll, but max once per 200ms
fromEvent(window, 'scroll').pipe(
  throttleTime(200),
  map(() => window.scrollY)
).subscribe(scrollY => this.handleScroll(scrollY));

// Button click rate limiting
this.buttonClick$.pipe(
  throttleTime(1000),
  tap(() => this.performAction())
).subscribe();
```

### delay - Delay Emissions

```typescript
// Delay response by 500ms
const delayed = toSignal(
  this.api.getData().pipe(
    delay(500)
  ),
  { initialValue: null }
);
```

### timeout - Error After Duration

```typescript
// Fail if request takes more than 5 seconds
const data = toSignal(
  this.api.getData().pipe(
    timeout(5000),
    catchError(() => of(null))
  ),
  { initialValue: null }
);
```

## Combination Operators

### combineLatest - Combine Multiple Observables

```typescript
// Wait for all to emit at least once, then emit on any change
const combined = toSignal(
  combineLatest([
    this.users$,
    this.posts$,
    this.comments$
  ]).pipe(
    map(([users, posts, comments]) => ({
      users,
      posts,
      comments
    }))
  ),
  { initialValue: { users: [], posts: [], comments: [] } }
);

// Combine signals and observables
const filtered = toSignal(
  combineLatest([
    toObservable(this.searchTerm),
    toObservable(this.category),
    this.data$
  ]).pipe(
    map(([search, category, data]) =>
      this.filterData(data, search, category)
    )
  ),
  { initialValue: [] }
);
```

### forkJoin - Wait for All to Complete

**Use for:** Parallel requests, initial page load

```typescript
// Load all data in parallel, wait for all to complete
const pageData = toSignal(
  forkJoin({
    user: this.userService.getCurrentUser(),
    settings: this.settingsService.getSettings(),
    notifications: this.notificationService.getNotifications()
  }),
  { initialValue: null }
);

// Array form
const allUsers = toSignal(
  forkJoin([
    this.userService.getUser(1),
    this.userService.getUser(2),
    this.userService.getUser(3)
  ]),
  { initialValue: [] }
);
```

### merge - Combine Multiple Streams

```typescript
// Merge multiple event sources
const allEvents = merge(
  this.click$,
  this.keypress$,
  this.touch$
).subscribe(event => this.handleEvent(event));
```

### startWith - Provide Initial Value

```typescript
// Start with empty string, then emit form values
const search = toSignal(
  this.searchControl.valueChanges.pipe(
    startWith('')
  ),
  { initialValue: '' }
);
```

## Error Handling Operators

### catchError - Handle Errors Gracefully

**Best Practice:** Use `catchError` in services, not components.

```typescript
// ✅ CORRECT: Error handling in service
@Injectable({ providedIn: 'root' })
export class DataService {
  getData(): Observable<Item[]> {
    return this.http.get<Item[]>('/api/data').pipe(
      catchError(error => {
        console.error('Failed to load data:', error);
        return of([]); // Return empty array on error
      })
    );
  }

  // Return error state for operations that need notification
  saveItem(item: Item): Observable<{ success: boolean; error?: string }> {
    return this.http.post<Item>('/api/items', item).pipe(
      map(() => ({ success: true })),
      catchError(error => of({ success: false, error: error.message }))
    );
  }
}

// Component stays clean
export class MyComponent {
  data = toSignal(this.dataService.getData(), { initialValue: [] });
}

// ❌ WRONG: Error handling in component
const data = toSignal(
  this.http.get('/api/data').pipe(
    catchError(() => of([])) // Don't do this in component!
  ),
  { initialValue: [] }
);
```

### retry - Retry on Error

**Best Practice:** Use `retry` in services for resilient API calls.

```typescript
// ✅ CORRECT: Retry in service
@Injectable({ providedIn: 'root' })
export class DataService {
  getData(): Observable<Item[]> {
    return this.http.get<Item[]>('/api/data').pipe(
      retry(3), // Retry up to 3 times
      catchError(error => {
        console.error('Failed after 3 retries:', error);
        return of([]);
      })
    );
  }

  // Retry with delay (useful for rate limits)
  getWithDelay(): Observable<Item[]> {
    return this.http.get<Item[]>('/api/data').pipe(
      retry({
        count: 3,
        delay: 1000 // Wait 1 second between retries
      }),
      catchError(() => of([]))
    );
  }

  // Exponential backoff for critical operations
  getCriticalData(): Observable<Item[]> {
    return this.http.get<Item[]>('/api/data').pipe(
      retry({
        count: 5,
        delay: (error, retryCount) => timer(Math.pow(2, retryCount) * 1000)
      }),
      catchError(() => of([]))
    );
  }
}

// Component uses service
export class MyComponent {
  data = toSignal(this.dataService.getData(), { initialValue: [] });
}
```

## Utility Operators

### tap - Side Effects

```typescript
// Logging
const data = toSignal(
  this.api.getData().pipe(
    tap(data => console.log('Received:', data)),
    tap({
      next: data => console.log('Success:', data),
      error: err => console.error('Error:', err),
      complete: () => console.log('Complete')
    })
  ),
  { initialValue: [] }
);

// Update loading state
const data = toSignal(
  this.api.getData().pipe(
    tap(() => this.isLoading.set(true)),
    finalize(() => this.isLoading.set(false))
  ),
  { initialValue: [] }
);
```

### finalize - Cleanup After Complete/Error

```typescript
// Always runs, even on error
const data = toSignal(
  this.api.getData().pipe(
    tap(() => this.isLoading.set(true)),
    finalize(() => {
      this.isLoading.set(false);
      console.log('Request finished');
    })
  ),
  { initialValue: [] }
);
```

### share - Multicast to Multiple Subscribers

```typescript
// Without share: multiple API calls
const data$ = this.api.getData();
data$.subscribe(d => console.log('Sub 1:', d)); // API call 1
data$.subscribe(d => console.log('Sub 2:', d)); // API call 2

// With share: single API call
const shared$ = this.api.getData().pipe(share());
shared$.subscribe(d => console.log('Sub 1:', d)); // API call 1
shared$.subscribe(d => console.log('Sub 2:', d)); // Uses same call
```

### shareReplay - Cache and Replay

```typescript
// Cache results for all subscribers
@Injectable({ providedIn: 'root' })
export class ConfigService {
  private http = inject(HttpClient);

  config$ = this.http.get<Config>('/api/config').pipe(
    shareReplay(1) // Cache last value, replay to new subscribers
  );
}

// Multiple components use same cached value
export class Component1 {
  config = toSignal(this.configService.config$);
}

export class Component2 {
  config = toSignal(this.configService.config$); // No new API call
}
```

## Common Operator Combinations

### Search with Debounce and Cancel

```typescript
const results = toSignal(
  this.searchControl.valueChanges.pipe(
    debounceTime(300),           // Wait for user to stop typing
    distinctUntilChanged(),      // Skip if same value
    filter(q => q.length >= 3),  // Minimum 3 characters
    switchMap(q =>               // Cancel previous search
      this.searchService.search(q).pipe(
        catchError(() => of([]))  // Handle errors
      )
    )
  ),
  { initialValue: [] }
);
```

### Loading State Pattern

```typescript
// Service handles retry and errors
@Injectable({ providedIn: 'root' })
export class DataService {
  getData(): Observable<Item[]> {
    return this.http.get<Item[]>('/api/data').pipe(
      retry({ count: 3, delay: 1000 }),
      catchError(error => {
        console.error('Failed to load data:', error);
        return of([]);
      })
    );
  }
}

// Component tracks loading state only
export class MyComponent {
  private dataService = inject(DataService);

  isLoading = signal(false);

  data = toSignal(
    this.trigger$.pipe(
      tap(() => this.isLoading.set(true)),
      switchMap(() => this.dataService.getData()), // Service handles retry/errors
      finalize(() => this.isLoading.set(false))
    ),
    { initialValue: [] }
  );
}
```

### Polling with Start/Stop

```typescript
polling = signal(true);

data = toSignal(
  toObservable(this.polling).pipe(
    switchMap(enabled =>
      enabled
        ? timer(0, 5000).pipe(        // Poll every 5 seconds
            switchMap(() => this.api.getData())
          )
        : EMPTY                        // Stop polling
    )
  ),
  { initialValue: null }
);

togglePolling() {
  this.polling.update(v => !v);
}
```

### Form Auto-Save

```typescript
this.form.valueChanges.pipe(
  debounceTime(1000),              // Wait 1s after last change
  distinctUntilChanged(
    (a, b) => JSON.stringify(a) === JSON.stringify(b)
  ),
  filter(() => this.form.valid),   // Only save valid forms
  switchMap(value =>               // Cancel previous save
    this.saveService.save(value).pipe(
      tap(() => this.showSaved()),
      catchError(err => {
        this.showError(err);
        return EMPTY;
      })
    )
  ),
  takeUntilDestroyed()
).subscribe();
```

## Operator Selection Guide

**User Input (search, filters):**
→ `debounceTime` + `distinctUntilChanged` + `switchMap`

**Navigation (route changes):**
→ `switchMap` (cancel previous page load)

**Button Click (submit, action):**
→ `exhaustMap` (prevent double-click)

**Sequential Processing:**
→ `concatMap` (preserve order)

**Parallel Processing:**
→ `mergeMap` or `forkJoin`

**Combine Multiple Sources:**
→ `combineLatest` (react to any change) or `forkJoin` (wait for all)

**Error Recovery:**
→ `retry` + `catchError`

**Loading State:**
→ `tap` (start) + `finalize` (end)

**Cache Results:**
→ `shareReplay(1)`

**Minimum Characters:**
→ `filter(value => value.length >= 3)`

**Cleanup:**
→ `takeUntilDestroyed()` (Angular 16+) or `takeUntil(destroy$)`
