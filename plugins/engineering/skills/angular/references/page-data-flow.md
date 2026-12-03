# Page data flow: resolver → store → page

This is the architecture for every page that shows server data:

```
route ──► resolver ──► store.loadX() ──► API service ──► HTTP
                          │
                          ▼
                   signals in the store
                          │
                          ▼
             page reads the store's signals
```

1. **Every page that shows server data has a resolver.** The resolver doesn't return the data to the page. It calls a `load…()` method on the module's store and returns that method's `Observable<void>`, so the router waits until the data is in the store. Pages that need the same data may share a resolver (the detail and edit pages below both use `userDetailResolver`).
2. **The store** calls the API service, puts the result in its signals, and records the state of each load in its own `loading` and `error` signals.
3. **The page opens after the resolver completes** and reads everything from the store's signals. It doesn't call the API service, doesn't read `ActivatedRoute.data`, and doesn't fetch data in its constructor.
4. **Writes go through the store too.** The page calls a store method (`create()`, `update()`, `remove()`), which calls the API and updates the signals.

A page with no server data to load (for example an empty create form) doesn't need a resolver.

## Store

```ts
// modules/users/services/user-store.ts
import { Injectable, WritableSignal, computed, inject, signal } from '@angular/core';
import { Observable, catchError, defer, finalize, map, of, tap } from 'rxjs';
import { User } from '../interfaces/user.interface';
import { CreateUserPayload } from '../payloads/create-user.payload';
import { UpdateUserPayload } from '../payloads/update-user.payload';
import { UserFilter } from '../types/user-filter.type';
import { UserApi } from './user-api';

@Injectable()
export class UserStore {
  private readonly api = inject(UserApi);

  // Data
  private readonly _users = signal<User[]>([]);
  private readonly _selectedUser = signal<User | null>(null);

  // One loading/error pair per load method
  private readonly _usersLoading = signal(false);
  private readonly _usersError = signal<string | null>(null);
  private readonly _userLoading = signal(false);
  private readonly _userError = signal<string | null>(null);

  // UI state
  private readonly _status = signal<UserFilter>('all');
  private readonly _search = signal('');

  readonly selectedUser = this._selectedUser.asReadonly();
  readonly usersLoading = this._usersLoading.asReadonly();
  readonly usersError = this._usersError.asReadonly();
  readonly userLoading = this._userLoading.asReadonly();
  readonly userError = this._userError.asReadonly();
  readonly status = this._status.asReadonly();
  readonly search = this._search.asReadonly();

  readonly visibleUsers = computed(() => {
    const status = this._status();
    const term = this._search().trim().toLowerCase();
    return this._users()
      .filter((u) => status === 'all' || (status === 'active') === u.active)
      .filter((u) => !term || u.name.toLowerCase().includes(term));
  });

  /** Called by userListResolver. Completes once the users are in the store. */
  loadUsers(): Observable<void> {
    return this.track(
      this.api.getAll(),
      (users) => this._users.set(users),
      this._usersLoading,
      this._usersError,
      "Couldn't load users.",
    );
  }

  /**
   * Called by userDetailResolver. Keeps the previous user until the new one arrives,
   * so the page doesn't go blank when the user moves from /users/1 to /users/2.
   * If the load fails, the previous user is still there: pages must check userError() first.
   */
  loadUser(id: string): Observable<void> {
    return this.track(
      this.api.getById(id),
      (user) => this._selectedUser.set(user),
      this._userLoading,
      this._userError,
      "Couldn't load the user.",
    );
  }

  /** For a "Try again" button on the list page. */
  reloadUsers(): void {
    this.loadUsers().subscribe();
  }

  create(payload: CreateUserPayload): Observable<User> {
    return this.api.create(payload).pipe(tap((user) => this._users.update((users) => [...users, user])));
  }

  update(id: string, payload: UpdateUserPayload): Observable<User> {
    return this.api.update(id, payload).pipe(
      tap((updated) => {
        this._users.update((users) => users.map((u) => (u.id === updated.id ? updated : u)));
        if (this._selectedUser()?.id === updated.id) {
          this._selectedUser.set(updated);
        }
      }),
    );
  }

  remove(id: string): Observable<void> {
    return this.api.remove(id).pipe(
      tap(() => {
        this._users.update((users) => users.filter((u) => u.id !== id));
        if (this._selectedUser()?.id === id) {
          this._selectedUser.set(null);
        }
      }),
    );
  }

  setStatus(status: UserFilter): void {
    this._status.set(status);
  }

  setSearch(search: string): void {
    this._search.set(search);
  }

  reset(): void {
    this._users.set([]);
    this._selectedUser.set(null);
    this._usersLoading.set(false);
    this._usersError.set(null);
    this._userLoading.set(false);
    this._userError.set(null);
    this._status.set('all');
    this._search.set('');
  }

  /**
   * Runs a request with its own loading and error tracking, and stores the result.
   * defer() makes the state changes happen when the request is subscribed, not when the method is called.
   */
  private track<T>(
    request: Observable<T>,
    store: (value: T) => void,
    loading: WritableSignal<boolean>,
    error: WritableSignal<string | null>,
    message: string,
  ): Observable<void> {
    return defer(() => {
      loading.set(true);
      error.set(null);
      return request.pipe(
        tap(store),
        map(() => undefined),
        catchError(() => {
          error.set(message);
          return of(undefined);
        }),
        finalize(() => loading.set(false)),
      );
    });
  }
}
```

**One `loading` and one `error` per load method**, never one pair for the whole store. When the user clicks a user in the list, the detail page's resolver runs `loadUser()` while the list page is still on screen. With a shared `loading`, the list would show "Refreshing…" for a load that has nothing to do with it.

**On errors**, this store catches the error, sets that load's `error`, and completes, so the page still opens and shows its error state. Whether that's right depends on the project (see [error-handling.md](error-handling.md)):
- If the project prefers that a failed load blocks navigation or goes to an error page, rethrow in `catchError` or return a `RedirectCommand` from the resolver.
- If the project shows errors as notifications, report through the project's notification service instead of, or as well as, setting the error signal.

**Write methods** (`create()`, `update()`, `remove()`) don't use `track()`: the page that calls them owns their pending and error state (for example a `saving` signal on a form, see [forms.md](forms.md)). They update both the list and the selected item, so every page reading the store stays consistent.

## Resolvers

Every page with server data has a resolver, in the module's `resolvers/` folder:

```ts
// modules/users/resolvers/user-list.resolver.ts
import { inject } from '@angular/core';
import { ResolveFn } from '@angular/router';
import { UserStore } from '../services/user-store';

export const userListResolver: ResolveFn<void> = () => inject(UserStore).loadUsers();
```

```ts
// modules/users/resolvers/user-detail.resolver.ts
import { inject } from '@angular/core';
import { RedirectCommand, ResolveFn, Router } from '@angular/router';
import { UserStore } from '../services/user-store';

export const userDetailResolver: ResolveFn<void> = (route) => {
  const id = route.paramMap.get('id');
  if (!id) {
    return new RedirectCommand(inject(Router).parseUrl('/users'));
  }
  return inject(UserStore).loadUser(id);
};
```

- Resolvers stay thin: read route parameters, call the store, return its `Observable<void>`. No `subscribe()`, no data mapping.
- `RedirectCommand` needs Angular v18 or later. In older versions, call `router.navigate(['/users'])` and return `EMPTY`.
- By default, a resolver runs again when the route's path parameters change (`/users/1` → `/users/2`), but **not when query parameters change**. If a page keeps its filters or pagination in the URL (`/users?status=active&page=2`) and its resolver reads them, set `runGuardsAndResolvers: 'paramsOrQueryParamsChange'` on that route.
- When the parameters change, Angular reuses the same page component: its constructor doesn't run again. The page must react to the store's signals, which it does if it only reads them in the template or in `computed()`. Code that copies store data once in the constructor, such as filling a form, must use `effect()` instead (see [forms.md](forms.md#edit-pages)).

## Routes

```ts
// modules/users/users.routes.ts
import { Routes } from '@angular/router';
import { userDetailResolver } from './resolvers/user-detail.resolver';
import { userListResolver } from './resolvers/user-list.resolver';
import { UserApi } from './services/user-api';
import { UserStore } from './services/user-store';

export const USERS_ROUTES: Routes = [
  {
    path: '',
    providers: [UserApi, UserStore],
    // Optional: resets the store when the user leaves the module (see services-and-state.md).
    loadComponent: () => import('./users-shell/users-shell').then((m) => m.UsersShell),
    children: [
      {
        path: '',
        resolve: { users: userListResolver },
        loadComponent: () => import('./pages/user-list-page/user-list-page').then((m) => m.UserListPage),
      },
      {
        path: 'new',
        loadComponent: () => import('./pages/user-create-page/user-create-page').then((m) => m.UserCreatePage),
      },
      {
        path: ':id/edit',
        resolve: { user: userDetailResolver },
        loadComponent: () => import('./pages/user-edit-page/user-edit-page').then((m) => m.UserEditPage),
      },
      {
        path: ':id',
        resolve: { user: userDetailResolver },
        loadComponent: () => import('./pages/user-detail-page/user-detail-page').then((m) => m.UserDetailPage),
      },
    ],
  },
];
```

The `resolve` keys (`users`, `user`) are required by the router, but pages don't read them: they read the store.

## Page

```ts
// modules/users/pages/user-detail-page/user-detail-page.ts
@Component({
  selector: 'app-user-detail-page',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [UserCard],
  templateUrl: './user-detail-page.html',
})
export class UserDetailPage {
  protected readonly store = inject(UserStore);
}
```

Check the error before the data: when a load fails, the store still holds the previous item.

```html
<!-- user-detail-page.html -->
@if (store.userError()) {
  <p role="alert">{{ store.userError() }}</p>
} @else {
  @if (store.selectedUser(); as user) {
    <app-user-card [user]="user" />
  }
}
```

See [components.md](components.md) for a full list page and [forms.md](forms.md#edit-pages) for the edit page.

## Navigation feedback

Because the resolver loads the data before the page opens, the new page doesn't appear until its data is there, and on a slow API the user sees nothing happen after clicking. How to show that a page is loading **differs from project to project**, like error handling:

1. **Find what the project does:** a progress bar or spinner in `core/layout`, a loading interceptor, or a component that listens to router events.
2. **Follow it.** Don't add a second indicator.
3. **If there is none, ask the user** whether they want one, and what kind (a thin bar at the top, a spinner, or nothing).

A building block for a top progress bar driven by the router, for `core/layout/`:

```ts
// core/layout/navigation-progress/navigation-progress.ts
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { NavigationCancel, NavigationEnd, NavigationError, NavigationStart, Router } from '@angular/router';
import { filter, map } from 'rxjs';

@Component({
  selector: 'app-navigation-progress',
  changeDetection: ChangeDetectionStrategy.OnPush,
  templateUrl: './navigation-progress.html', // @if (navigating()) { <div class="bar" role="progressbar" aria-label="Loading page"></div> }
  styleUrl: './navigation-progress.scss',
})
export class NavigationProgress {
  private readonly router = inject(Router);

  protected readonly navigating = toSignal(
    this.router.events.pipe(
      filter(
        (e) =>
          e instanceof NavigationStart ||
          e instanceof NavigationEnd ||
          e instanceof NavigationCancel ||
          e instanceof NavigationError,
      ),
      map((e) => e instanceof NavigationStart),
    ),
    { initialValue: false },
  );
}
```

Show it only after a short delay (for example 150 ms, with a CSS `animation-delay`) so fast navigations don't flash it.

## Data that isn't page data

Page data always goes resolver → store → page. For small data that belongs to one component rather than to a page (the options of a dropdown inside a dialog, a type-ahead search, an async validator), the component may call the module's API service directly. See [services-and-state.md](services-and-state.md#component-local-data).
