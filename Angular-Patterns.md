# Angular Patterns

Patterns shared by eagle-public (Angular 21) and eagle-admin (Angular 22). Both use standalone
components and signals. Where a pattern belongs to one app only, it says so.

## Fetch in the constructor, not ngOnInit

The constructor runs one change-detection cycle earlier than `ngOnInit`, which removes the
blank-state flash before data arrives. Pair it with `takeUntilDestroyed`, so there is no
`ngOnDestroy` and no manual `Subject` to tear down.

```typescript
import { DestroyRef, inject, signal } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';

export class MyComponent {
  private service = inject(MyService);
  private destroyRef = inject(DestroyRef);

  public data = signal<Item[] | null>(null);

  constructor() {
    this.service.getAll()
      .pipe(takeUntilDestroyed(this.destroyRef))
      .subscribe({
        next: items => this.data.set(items),
        error: () => this.data.set([])
      });
  }
}
```

Reserve `ngOnInit` for setup that genuinely needs the view rendered, such as
`L.DomEvent.disable*` on Leaflet nodes.

## Input-driven fetches — toObservable + switchMap

When a component fetches from a required input, convert the input signal with `toObservable` and
pipe through `switchMap`. This replaces `ngOnInit` plus scattered `if (!url) return;` guards, and
re-fetches automatically when the input changes.

```typescript
export class EngageBannerComponent {
  private service = inject(EngageApiService);
  private destroyRef = inject(DestroyRef);

  engagementUrl = input.required<string>();

  engagement = signal<EngageEngagement | null>(null);
  loading = signal(true);

  constructor() {
    toObservable(this.engagementUrl).pipe(
      filter(url => !!url),
      switchMap(url => this.service.getEngagementByUrl(url)),
      takeUntilDestroyed(this.destroyRef),
    ).subscribe({
      next: data => { this.engagement.set(data); this.loading.set(false); },
      error: ()   => this.loading.set(false),
    });
  }
}
```

A parent updating the input cancels the in-flight request. If the service caches with
`shareReplay(1)`, `switchMap` joins the shared observable instead of issuing a second request.
Reference implementation: `eagle-public/src/app/project/engage-banner/`.

## Null-sentinel loading

Use `signal<T | null>(null)` to separate "not loaded yet" from "loaded and empty". An initial `[]`
shows "no results found" before the data arrives.

```typescript
public projects = signal<Project[] | null>(null);

public filtered = computed(() => {
  const items = this.projects();
  return items === null ? null : this.filterService.filter(items);
});
```

```html
@if (projects() === null) {
  <app-loading-spinner />
} @else if (projects()!.length === 0) {
  <p>No results found.</p>
} @else {
  @for (p of projects(); track p._id) { … }
}
```

## Read signals with parentheses in templates

Signals are functions. `@if (loading)` tests whether the function exists, which is always true, so
a spinner never clears. Write `@if (loading())`. The same applies to `signal()`, `computed()`, and
`toSignal()`, and to interpolation: `{{ count() }}`.

This is the single most common cause of a spinner that never goes away.

## Loading state — services own it, components read it

`LoadingStateService` is the single source of truth in both apps. Components call
`getOperationState(id)` and never write.

In eagle-admin, services set the state through the `withLoading` operator in
`src/app/shared/utils/rxjs-operators.ts`, never by calling `startLoading` and `stopLoading` by hand.

```typescript
import { withLoading } from 'app/shared/utils/rxjs-operators';

@Injectable({ providedIn: 'root' })
export class ProjectService {
  private loadingState = inject(LoadingStateService);

  getAllFull(): Observable<Project[]> {
    return this.api.getProjects().pipe(
      withLoading(this.loadingState, 'projects-full-page-1'),
      map(res => res.data),
      catchError(err => this.api.handleError(err))
    );
  }
}
```

`withLoading` wraps the source in `defer()`, so `startLoading` fires on subscription rather than on
observable construction. Without that, building an observable you never subscribe to leaves a
spinner running.

eagle-public has no `withLoading` operator; its services call `LoadingStateService` directly.

Operation IDs follow `<noun>-<qualifier>`: `projects-full-page-1`, `project-<id>`,
`commentperiods-<projectId>`, `table-amendments`.

## Reused component instances — switchMap plus debounceTime(0)

A component created once and updated through `setInput()` — a Leaflet popup built with
`viewContainerRef.createComponent()`, for example — never runs `ngOnDestroy` between uses. A
`takeUntil(destroy$)` guard inside an `effect()` therefore accumulates one live subscription per
reuse, and eventually freezes the tab.

Drive one `Subject` from the `effect()` and set the pipeline up once in the constructor. The
`effect()` must never subscribe itself.

```typescript
export class ReusedPopupComponent implements OnDestroy {
  item = input.required<Item>();

  private destroy$ = new Subject<void>();
  private itemId$ = new Subject<string>();

  constructor() {
    this.itemId$.pipe(
      debounceTime(0),
      switchMap(id => this.service.getById(id)),
      takeUntil(this.destroy$)
    ).subscribe({ next: data => this.data.set(data) });

    effect(() => {
      const id = this.item()._id;
      if (id) this.itemId$.next(id);
    });
  }

  ngOnDestroy() { this.destroy$.next(); this.destroy$.complete(); }
}
```

`debounceTime(0)` matters because Angular's reactive graph can emit the same signal several times
within one change-detection pass, especially while a parent updates a large collection. Without it,
every intermediate emission starts an HTTP request that `switchMap` immediately cancels, flooding
the network log.

## Set a signal once, not in a loop

Every `signal.set()` notifies all consumers synchronously. Calling it inside a loop produces O(n)
reactive updates and intermediate states that can fire effects prematurely. Build the new value
first, then set once.

```typescript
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
  if (changed) this.items.set(current);
}
```

## input() over @Input()

Prefer `input()` and `input.required()` for components that react to new values. Combine with
`effect()` and `untracked()` for the side effect:

```typescript
export class DetailComponent {
  project = input.required<Project>();

  constructor() {
    effect(() => {
      const p = this.project();
      untracked(() => this.loadExtra(p));
    });
  }
}
```

Drive it from the parent with `componentRef.setInput('project', value)`. Direct property assignment
bypasses change detection.

## untracked() breaks circular signal dependencies

An `effect()` that reads a signal it also writes loops forever. Wrap the read in `untracked()` to
get the current value without registering a dependency. Writing inside an effect is fine; reading
your own output is not.

```typescript
effect(() => {
  const results = this.tableSignal();     // tracked
  if (results) {
    const current = untracked(() => this.tableData());
    this.tableData.set(buildFrom(current, results));
  }
});
```

## Two-phase loading — emit partial, then enrich

When a call returns a primary record fast but needs secondary calls to enrich it (resolving staff
names, for example), emit the primary record immediately so the page renders while enrichment runs.
Use `concat(of(partial), enrichment$)`, and call `stopLoading()` before returning the `concat` so
the spinner clears on the first emission rather than the second.

```typescript
getById(id: string): Observable<Project> {
  const loadingId = `project-${id}`;
  this.loadingState.startLoading(loadingId);

  return this.api.getProject(id).pipe(
    flatMap(project => {
      if (project.projectLeadId == null && project.responsibleEPDId == null) {
        this.loadingState.stopLoading(loadingId);
        return of(new Project(project));
      }
      const partial = new Project(project);
      this.loadingState.stopLoading(loadingId);
      return concat(of(partial), this._getExtraAppData(partial, { … }));
    })
  );
}
```

The subscriber runs twice. Guard any side effect that must run once:

```typescript
private initMap(): void {
  if (this.map) { return; }
  this.map = L.map(this.mapElement.nativeElement);
}
```

## Chain async dependencies before route params

Document-tab components need config `lists` metadata before they can respond correctly to route
`queryParamMap` changes. Subscribing to both independently double-fetches: the first fetch runs with
an empty `lists` array and the wrong query modifiers, then a second fetch runs once lists arrive,
which shows as a visible pop-in.

Chain them with `take(1)` and `switchMap` so the first fetch waits for lists:

```typescript
constructor() {
  this.configService.lists.pipe(
    take(1),
    switchMap(list => {
      this.lists = list;
      this.buildFilterArrays(list);
      this.setFilters();
      return this.route.queryParamMap;
    }),
    takeWhile(() => this.alive)
  ).subscribe(() => this.fetchDataWithCurrentParams());
}
```

Used by `CertificatesComponent`, `ApplicationComponent`, `AmendmentsComponent`, and
`DocumentsTabComponent`.

## eagle-admin service layers

eagle-admin splits services in two. Domain services own business logic, loading state, toasts, and
caching: `ProjectService`, `DocumentService`, `CommentPeriodService`, `CommentService`,
`DecisionService`, `OrgService`. A single `ApiService` handles raw HTTP and `buildValues()` for query
strings. `DemiApiService` (`src/app/services/demi-api.service.ts`) wraps it for reads: `list`, `get`
and `byIds` call DEMI's native routes under `DEMI_API_PATH`.

```
Component → DomainService → DemiApiService → ApiService → DEMI (reads)
              ↓                                    └────→ eagle-api (writes)
         LoadingStateService / ToastService
```

Components inject domain services, never `ApiService`. List screens also inject `DemiApiService` for reads.

`ToastService` (`src/app/services/toast.service.ts`) provides success and error notifications
through `ngb-toast`, with one `<app-toast-container>` in the root component.

```typescript
private toast = inject(ToastService);
this.toast.success('Document published');
this.toast.error('Upload failed');
```

## Related pages

- [[Configuration Management|Configuration-Management]] — ConfigService and runtime config
- [[Troubleshooting]] — frontend symptoms and fixes
