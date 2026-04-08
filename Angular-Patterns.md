# Angular Patterns

Codified patterns for eagle-public (Angular 21, standalone components, signals).

## Constructor-First API Calls

Make API calls in the **constructor**, not `ngOnInit`. The constructor runs one change-detection cycle earlier, which eliminates the blank-state flash before data arrives.

```typescript
// ✅ Correct — fetch in constructor
export class MyComponent implements OnDestroy {
  private service = inject(MyService);
  private destroy$ = new Subject<void>();

  public data = signal<Item[] | null>(null);

  constructor() {
    this.service.getAll()
      .pipe(takeUntil(this.destroy$))
      .subscribe({
        next: items => this.data.set(items),
        error: () => this.data.set([])
      });
  }

  ngOnDestroy() { this.destroy$.next(); this.destroy$.complete(); }
}

// ❌ Avoid — fetching in ngOnInit is one lifecycle tick later
export class MyComponent implements OnInit {
  ngOnInit() {
    this.service.getAll().subscribe(...);
  }
}
```

**Reserve `ngOnInit`** for DOM-dependent setup (e.g., `L.DomEvent.disable*` on Leaflet nodes) that genuinely requires the view to be rendered first.

## Null-Sentinel Loading Pattern

Use `signal<T | null>(null)` to distinguish "not yet loaded" from "loaded but empty".
An initial `[]` causes a flash of "no results found" before data arrives.

```typescript
// null = loading, [] = loaded + empty, T[] = loaded with data
public projects = signal<Project[] | null>(null);

// Propagate null through computed chains
public filtered = computed(() => {
  const items = this.projects();
  return items === null ? null : this.filterService.filter(items);
});
```

In templates:

```html
@if (projects() === null) {
  <app-loading-spinner />
} @else if (projects()!.length === 0) {
  <p>No results found.</p>
} @else {
  @for (p of projects(); track p._id) { ... }
}
```

## Loading State — Services Own It, Components Read It

`LoadingStateService` is the single source of truth. Only services call `startLoading` /
`stopLoading`. Components observe state but never write it.

```typescript
// ✅ Service — owns loading lifecycle
@Injectable({ providedIn: 'root' })
export class ProjectService {
  private loadingState = inject(LoadingStateService);

  getAllFull(): Observable<Project[]> {
    const id = 'projects-full-page-1';
    this.loadingState.startLoading(id);
    return this.api.getProjects().pipe(
      tap(() => this.loadingState.stopLoading(id)),
      catchError(err => { this.loadingState.stopLoading(id); throw err; })
    );
  }
}

// ✅ Component — reads only
export class MapComponent {
  private loadingState = inject(LoadingStateService);
  public loading = this.loadingState.getOperationState('projects-full-page-1');
}

// ❌ Never call startLoading / stopLoading from a component
```

Loading operation IDs follow the pattern `<noun>-<qualifier>`, e.g.:
- `projects-full-page-1`
- `project-<id>`
- `commentperiods-<projectId>`
- `table-amendments`

## Reused Component Instances — switchMap + debounceTime

When a component is **created once and reused** (e.g., a Leaflet popup created with
`viewContainerRef.createComponent()` and updated via `setInput()`), `ngOnDestroy` never
fires between uses. A `takeUntil(destroy$)` guard inside an `effect()` therefore accumulates
live subscriptions — one per reuse — eventually freezing the tab.

**Fix**: One `Subject` driven by an `effect()`, piped through `debounceTime(0)` and
`switchMap`, set up once in the constructor.

```typescript
export class ReusedPopupComponent implements OnDestroy {
  item = input.required<Item>();

  private destroy$ = new Subject<void>();
  private itemId$ = new Subject<string>();

  constructor() {
    // switchMap cancels previous in-flight request when item changes.
    // debounceTime(0) collapses synchronous burst emissions to one per tick.
    this.itemId$.pipe(
      debounceTime(0),
      switchMap(id => this.service.getById(id)),
      takeUntil(this.destroy$)
    ).subscribe({
      next: data => this.data.set(data),
      error: err => console.error(err)
    });

    // effect() only drives the Subject — never subscribes itself
    effect(() => {
      const id = this.item()._id;
      if (id) this.itemId$.next(id);
    });
  }

  ngOnDestroy() { this.destroy$.next(); this.destroy$.complete(); }
}
```

**Why `debounceTime(0)`**: Angular's reactive graph can emit a signal value multiple times
within a single change-detection pass (especially when a parent is updating a large
collection of reactive state). Without debounce, each intermediate emission starts an HTTP
request that is immediately cancelled by `switchMap`, flooding the network log.

## Signal Batching — Avoid O(n) Signal Sets

Every call to `signal.set()` synchronously notifies all consumers. Calling it inside a loop
creates O(n) reactive updates and intermediate states that may trigger effects prematurely.

```typescript
// ✅ Build the new value first, set the signal once
updateVisibilities(updates: Map<string, boolean>): void {
  const current = new Map(this.items());
  let changed = false;
  updates.forEach((visible, id) => {
    const state = current.get(id);
    if (state && state.visible !== visible) {
      current.set(id, { ...state, visible });
      changed = true;
    }
  });
  if (changed) this.items.set(current); // ← one notification
}

// ❌ N notifications, N intermediate states
items.forEach(item => {
  const current = new Map(this.items());
  current.set(item.id, { ...item, visible: true });
  this.items.set(current); // fires effects on every iteration
});
```

## Input Signals for @Input Replacement

Prefer `input()` / `input.required()` over `@Input()` for components that need to react
to new values. Combine with `effect()` + `untracked()` for side effects:

```typescript
export class DetailComponent {
  // Replaces @Input() project: Project
  project = input.required<Project>();

  constructor() {
    effect(() => {
      const p = this.project();           // tracked — re-runs when project changes
      untracked(() => this.loadExtra(p)); // untracked — side effect, no new dependency
    });
  }
}
```

Drive it from the parent with `componentRef.setInput('project', value)` rather than
direct property assignment, which bypasses Angular's change detection.
