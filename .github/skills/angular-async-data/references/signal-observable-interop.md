# Signal and Observable Interop Patterns

Complete guide for converting between signals and observables in Angular 18+.

## toSignal() - Observable to Signal

Converts an Observable to a Signal that updates when the observable emits.

### Basic Usage

```typescript
import { toSignal } from '@angular/core/rxjs-interop';

const count$ = interval(1000);
const count = toSignal(count$, { initialValue: 0 });

// In template: {{ count() }}
```

### With initialValue (Recommended)

```typescript
// Returns Signal<T> (never undefined)
const users = toSignal(http.get<User[]>('/api/users'), {
  initialValue: []
});

// Template: no undefined checks needed
@for (user of users(); track user.id) {
  <div>{{ user.name }}</div>
}
```

### Without initialValue

```typescript
// Returns Signal<T | undefined>
const user = toSignal(http.get<User>('/api/user/1'));

// Template: must handle undefined
@if (user(); as u) {
  <div>{{ u.name }}</div>
}
```

### With requireSync

```typescript
// Throws error if observable doesn't emit synchronously
const config = toSignal(configService.config$, {
  requireSync: true
});
```

### Custom Equality Function (Angular 19+)

```typescript
// Only update signal when meaningful changes occur
const data = toSignal(data$, {
  initialValue: [],
  equal: (a, b) => JSON.stringify(a) === JSON.stringify(b)
});

// Or use deep equality library
import { isEqual } from 'lodash-es';

const user = toSignal(user$, {
  initialValue: null,
  equal: isEqual
});
```

### Handling Errors

**Best Practice:** Handle errors in services, not in components.

```typescript
// ❌ DON'T: Handle errors in component
const data = toSignal(
  http.get('/api/data').pipe(
    catchError(error => {
      console.error('Failed to load data:', error);
      return of([]);
    })
  ),
  { initialValue: [] }
);

// ✅ DO: Let service handle errors
@Injectable({ providedIn: 'root' })
export class DataService {
  getData(): Observable<Data[]> {
    return this.http.get<Data[]>('/api/data').pipe(
      catchError(error => {
        console.error('Failed to load data:', error);
        return of([]);
      })
    );
  }
}

// Component stays clean
const data = toSignal(this.dataService.getData(), { initialValue: [] });
```

### Managing Subscriptions

```typescript
// toSignal automatically unsubscribes when component is destroyed
export class MyComponent {
  // No manual cleanup needed!
  data = toSignal(this.dataService.getData(), { initialValue: [] });
}

// Manual cleanup with DestroyRef (if needed)
export class MyComponent {
  private destroyRef = inject(DestroyRef);

  data = toSignal(this.dataService.getData(), {
    initialValue: [],
    injector: this.destroyRef.injector
  });
}
```

## toObservable() - Signal to Observable

Converts a Signal to an Observable that emits when the signal changes.

### Basic Usage

```typescript
import { toObservable } from '@angular/core/rxjs-interop';

const count = signal(0);
const count$ = toObservable(count);

count$.subscribe(value => console.log('Count:', value));

count.set(1); // Logs: "Count: 1"
```

### Common Pattern: Signal → RxJS Pipeline → Signal

```typescript
export class SearchComponent {
  searchQuery = signal('');

  // Convert signal to observable, apply RxJS operators, back to signal
  debouncedResults = toSignal(
    toObservable(this.searchQuery).pipe(
      debounceTime(300),
      distinctUntilChanged(),
      switchMap(query => this.searchService.search(query))
    ),
    { initialValue: [] }
  );
}
```

### With Injection Context

```typescript
// toObservable requires injection context
export class MyComponent {
  count = signal(0);

  constructor() {
    // Works in constructor (injection context available)
    const count$ = toObservable(this.count);
  }

  // Outside constructor, pass injector explicitly
  private injector = inject(Injector);

  setupObservable() {
    const count$ = toObservable(this.count, {
      injector: this.injector
    });
  }
}
```

### Combining Multiple Signals

```typescript
export class FilterComponent {
  searchTerm = signal('');
  category = signal('all');
  sortBy = signal('name');

  // Combine multiple signals into one observable
  filters$ = toObservable(
    computed(() => ({
      search: this.searchTerm(),
      category: this.category(),
      sort: this.sortBy()
    }))
  );

  results = toSignal(
    this.filters$.pipe(
      debounceTime(300),
      switchMap(filters => this.api.getItems(filters))
    ),
    { initialValue: [] }
  );
}
```

## outputFromObservable() - Observable to Output

Convert observables to component outputs (for events).

```typescript
import { outputFromObservable } from '@angular/core';

@Component({
  selector: 'app-timer'
})
export class TimerComponent {
  private tick$ = interval(1000);

  // Expose as output event
  tick = outputFromObservable(this.tick$);
}

// Parent component
<app-timer (tick)="onTick($event)" />
```

## Error Handling Best Practices

**Important:** Handle errors in services, not components. Services should return safe fallback values using `catchError()`.

### Service-Level Error Handling (Recommended)

```typescript
@Injectable({ providedIn: 'root' })
export class UserService {
  private http = inject(HttpClient);

  // Service handles errors and returns null on failure
  getUser(id: number): Observable<User | null> {
    return this.http.get<User>(`/api/users/${id}`).pipe(
      retry(2), // Retry twice before failing
      catchError(error => {
        console.error(`Failed to load user ${id}:`, error);
        return of(null); // Return null on error
      })
    );
  }

  // Service returns empty array on error
  getUsers(): Observable<User[]> {
    return this.http.get<User[]>('/api/users').pipe(
      catchError(error => {
        console.error('Failed to load users:', error);
        return of([]); // Return empty array on error
      })
    );
  }
}

// Component stays simple - no error handling needed
export class UserComponent {
  userId = input.required<number>();

  user = toSignal(
    toObservable(this.userId).pipe(
      switchMap(id => this.userService.getUser(id))
    ),
    { initialValue: null }
  );
}
```

### Manual Reload Pattern

```typescript
export class DataComponent {
  private dataService = inject(DataService);

  refreshTrigger = signal(0);
  isLoading = signal(false);

  data = toSignal(
    toObservable(this.refreshTrigger).pipe(
      tap(() => this.isLoading.set(true)),
      switchMap(() => this.dataService.getData()), // Service handles errors
      finalize(() => this.isLoading.set(false))
    ),
    { initialValue: [] }
  );

  refresh() {
    this.refreshTrigger.update(v => v + 1);
  }
}
```

## Common Interop Patterns

### Pattern 1: Form Control to Signal

```typescript
export class FormComponent {
  emailControl = new FormControl('');

  email = toSignal(
    this.emailControl.valueChanges,
    { initialValue: '' }
  );

  // Use in computed
  isValidEmail = computed(() => {
    const email = this.email();
    return email.includes('@') && email.length > 5;
  });
}
```

### Pattern 2: Router Params to Signal

```typescript
export class DetailComponent {
  private route = inject(ActivatedRoute);

  id = toSignal(
    this.route.paramMap.pipe(map(params => params.get('id'))),
    { initialValue: null }
  );

  item = toSignal(
    toObservable(this.id).pipe(
      filter(id => id !== null),
      switchMap(id => this.itemService.getItem(id!))
    ),
    { initialValue: null }
  );
}
```

### Pattern 3: WebSocket to Signal

```typescript
export class LiveDataComponent {
  private ws = inject(WebSocketService);

  liveData = toSignal(
    this.ws.connect('wss://api.example.com/live').pipe(
      retry({ delay: 1000 }),
      catchError(() => of(null))
    ),
    { initialValue: null }
  );

  isConnected = computed(() => this.liveData() !== null);
}
```

### Pattern 4: Polling with Signals

```typescript
export class DashboardComponent {
  pollingEnabled = signal(true);

  data = toSignal(
    toObservable(this.pollingEnabled).pipe(
      switchMap(enabled =>
        enabled
          ? timer(0, 5000).pipe(
              switchMap(() => this.dashboardService.getData())
            )
          : of(null)
      )
    ),
    { initialValue: null }
  );

  togglePolling() {
    this.pollingEnabled.update(v => !v);
  }
}
```

### Pattern 5: Batch Loading with Signals

```typescript
export class BatchComponent {
  ids = signal<number[]>([]);

  items = toSignal(
    toObservable(this.ids).pipe(
      filter(ids => ids.length > 0),
      debounceTime(100), // Batch requests
      switchMap(ids => this.itemService.getBatch(ids))
    ),
    { initialValue: [] }
  );

  addId(id: number) {
    this.ids.update(current => [...current, id]);
  }
}
```

## Performance Considerations

### Avoid Creating Observables in Computed Signals

```typescript
// ❌ BAD - creates new observable on every access
const badData = computed(() =>
  toSignal(http.get('/api/data'), { initialValue: [] })
);

// ✅ GOOD - create observable once
const data$ = http.get('/api/data');
const goodData = toSignal(data$, { initialValue: [] });
```

### Use distinctUntilChanged for Expensive Operations

```typescript
const results = toSignal(
  toObservable(this.complexFilter).pipe(
    distinctUntilChanged((a, b) => JSON.stringify(a) === JSON.stringify(b)),
    debounceTime(300),
    switchMap(filter => this.api.search(filter))
  ),
  { initialValue: [] }
);
```

### Unsubscribe from Long-Lived Observables

```typescript
// toSignal handles cleanup automatically
const data = toSignal(longLivedObservable$, { initialValue: null });

// No need for:
// ngOnDestroy() { this.subscription.unsubscribe(); }
```

## Migration Strategy: BehaviorSubject → Signal

### Before (BehaviorSubject)

```typescript
export class OldComponent {
  private dataSubject = new BehaviorSubject<Item[]>([]);
  data$ = this.dataSubject.asObservable();

  loadData() {
    this.http.get<Item[]>('/api/data').subscribe(data => {
      this.dataSubject.next(data);
    });
  }
}

// Template
<div *ngIf="data$ | async as data">...</div>
```

### After (Signal)

```typescript
export class NewComponent {
  data = signal<Item[]>([]);

  loadData() {
    this.http.get<Item[]>('/api/data').subscribe(data => {
      this.data.set(data);
    });
  }

  // Or better:
  dataSignal = toSignal(
    this.http.get<Item[]>('/api/data'),
    { initialValue: [] }
  );
}

// Template
<div>{{ data() }}</div>
```

**Benefits:**
- ✅ Less boilerplate
- ✅ No `async` pipe needed
- ✅ Automatic cleanup
- ✅ Better performance (no ChangeDetectorRef)
- ✅ Type-safe (no `| async as` casting)

## Troubleshooting

### "toObservable() can only be called in injection context"

```typescript
// ❌ BAD
export class MyComponent {
  count = signal(0);
  count$ = toObservable(this.count); // Error!
}

// ✅ GOOD - call in constructor
export class MyComponent {
  count = signal(0);
  count$: Observable<number>;

  constructor() {
    this.count$ = toObservable(this.count);
  }
}

// ✅ BETTER - use injector
export class MyComponent {
  private injector = inject(Injector);
  count = signal(0);
  count$ = toObservable(this.count, { injector: this.injector });
}
```

### Signal doesn't update when observable emits

```typescript
// ❌ BAD - observable never completes
const infinite$ = interval(1000);
const count = toSignal(infinite$, { initialValue: 0 });
// Works, but be aware subscription is active until component destroys

// ✅ GOOD - use takeUntilDestroyed
const count = toSignal(
  interval(1000).pipe(takeUntilDestroyed()),
  { initialValue: 0 }
);
```

### Type errors with initialValue

```typescript
// ❌ BAD - type mismatch
const users = toSignal(
  http.get<User[]>('/api/users'),
  { initialValue: null } // Type error!
);

// ✅ GOOD - matching types
const users = toSignal(
  http.get<User[]>('/api/users'),
  { initialValue: [] as User[] }
);

// ✅ ALSO GOOD - union type
const users = toSignal(
  http.get<User[]>('/api/users'),
  { initialValue: null as User[] | null }
);
```
