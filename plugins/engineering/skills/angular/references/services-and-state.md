# Services, HTTP and state

A module has two kinds of service in `services/`:
- **API service** (`user-api.ts` → `UserApi`): one method per endpoint, no state.
- **Store** (`user-store.ts` → `UserStore`): the module's state in signals. Resolvers load data into it, pages read from it, and writes go through it. See [page-data-flow.md](page-data-flow.md) for the full store example and how it fits with resolvers and pages.

## Where services are provided

| Where the service lives | Decorator | Provided in | Who can inject it |
|---|---|---|---|
| `modules/<x>/services/` | `@Injectable()` | The module route's `providers` | Only code inside that module's routes |
| `modules/shared-module/services/` | `@Injectable({ providedIn: 'root' })` | The root injector | The whole app |
| `core/` | `@Injectable({ providedIn: 'root' })` | The root injector | The whole app |

What module scoping means in practice:
- **Only code inside the module's routes can inject the service**, including the module's resolvers. The header, the layout and other modules can't. If they need it, move the service to `shared-module`.
- **Dialogs and overlays** opened from a module page don't automatically get the module's providers. Pass the page's `Injector` when you open them (for example the `injector` option of `MatDialog.open()` or the CDK `Dialog`).
- **Tests** must provide module services explicitly (see [testing.md](testing.md)).

## Service lifetime and resetting state

By default, **Angular never destroys a route's injector**. A module service is created the first time the user enters the module and then lives for the rest of the session, like a root service. Its state is still there when the user comes back.

Because every page's resolver loads fresh data into the store before the page opens, the data the page shows is always current. What persists between visits is UI state such as filters and search text.

To make module state reset when the user leaves the module:

1. **Angular v21.1 and later: turn on the router's auto-cleanup** in `app.config.ts`, so route injectors are destroyed when their routes are no longer active:
   ```ts
   provideRouter(routes, withExperimentalAutoCleanupInjectors())
   ```
   - Newer versions have a stable `withAutoCleanupInjectors()`. Use whichever name the project's `@angular/router` version exports.
   - Cleanup depends on the app's `RouteReuseStrategy`. If the project has a custom strategy, check the Angular docs for that version before relying on cleanup.
   - Propose this change to the user. Don't change `app.config.ts` without asking.
2. **Older versions, or when auto-cleanup isn't enabled:** add a **module shell** component on the module's parent route. It only renders `<router-outlet />`, stays alive while the user moves between the module's pages, and is destroyed when the user leaves the module. At that moment it calls `store.reset()`:
   ```ts
   // modules/users/users-shell/users-shell.ts
   import { ChangeDetectionStrategy, Component, DestroyRef, inject } from '@angular/core';
   import { RouterOutlet } from '@angular/router';
   import { UserStore } from '../services/user-store';

   @Component({
     selector: 'app-users-shell',
     changeDetection: ChangeDetectionStrategy.OnPush,
     imports: [RouterOutlet],
     template: '<router-outlet />',
   })
   export class UsersShell {
     constructor() {
       const store = inject(UserStore);
       inject(DestroyRef).onDestroy(() => store.reset());
     }
   }
   ```
   Register it with `loadComponent` on the parent route that has the `providers` (see the routes in [page-data-flow.md](page-data-flow.md#routes)). The store stays provided on the route, so resolvers can still inject it.
   - The shell is the one component allowed an inline template, because it's only a `<router-outlet />`.
   - Add a shell only when the module has state worth resetting, such as filters or search text. With auto-cleanup on, no shell is needed.

State that should survive navigation is app-wide state: put it in `shared-module` or `core`, not in a module store.

## API service

```ts
// modules/users/services/user-api.ts
import { HttpClient } from '@angular/common/http';
import { Injectable, inject } from '@angular/core';
import { Observable } from 'rxjs';
import { User } from '../interfaces/user.interface';
import { CreateUserPayload } from '../payloads/create-user.payload';
import { UpdateUserPayload } from '../payloads/update-user.payload';

@Injectable()
export class UserApi {
  private readonly http = inject(HttpClient);

  getAll(): Observable<User[]> {
    return this.http.get<User[]>('/api/users');
  }

  getById(id: string): Observable<User> {
    return this.http.get<User>(`/api/users/${id}`);
  }

  create(payload: CreateUserPayload): Observable<User> {
    return this.http.post<User>('/api/users', payload);
  }

  update(id: string, payload: UpdateUserPayload): Observable<User> {
    return this.http.put<User>(`/api/users/${id}`, payload);
  }

  remove(id: string): Observable<void> {
    return this.http.delete<void>(`/api/users/${id}`);
  }

  /** Component-local data: used directly by a type-ahead, not through the store. */
  suggest(query: string): Observable<string[]> {
    return this.http.get<string[]>('/api/users/suggest', { params: { q: query } });
  }
}
```

- Methods take **payloads** and return **interfaces**.
- **URLs live only in the API service.** No component, store or resolver builds a URL itself.
- **Page data and writes go through the store.** Pages and resolvers call the store, never the API service.
- **Component-local data may call the API service directly**: dropdown options in a dialog, a type-ahead search, an async validator. See "Component-local data" below.
- Put cross-cutting concerns (auth headers, error logging) in functional HTTP interceptors registered with `provideHttpClient(withInterceptors([...]))`. See [error-handling.md](error-handling.md).

## Store rules

- Keep writable signals private and expose them read-only (`asReadonly()`), or as `computed()` values.
- `load…()` methods return `Observable<void>` for the resolver to return. They don't `subscribe()` themselves.
- **Wrap `load…()` bodies in `defer()`**, so `loading` and `error` change when the request is subscribed, not when the method is called. Otherwise a call that's never subscribed (a cancelled navigation, a test) leaves `loading` stuck at `true`.
- **Don't clear the current item when loading the next one.** Replace it when the new data arrives, so a reused page doesn't go blank between items. Because a failed load leaves the previous item in place, pages check the load's error signal before showing the item.
- **One `loading` and one `error` signal per load method** (`usersLoading` / `usersError` for `loadUsers()`, `userLoading` / `userError` for `loadUser()`), never one pair for the whole store. The previous page stays on screen while the next page's resolver runs, so a shared `loading` would show on the wrong page. Clear the error when a new request starts, and reset `loading` on error too.
- Write methods (`create()`, `update()`, `remove()`) call the API, update both the list and the selected item, and return the `Observable` so the page can react (navigate, show a message). The calling page owns their pending and error state (for example a `saving` signal).
- Update state immutably (create new arrays and objects).
- The store owns all feature state, including filters and search text. Presentational components only display it and emit events.
- A store in `modules/shared-module/services/` follows the same rules, but with `@Injectable({ providedIn: 'root' })`.
- If the project already uses NgRx (Store or SignalStore), use that instead, with the same resolver → store → page flow and the same scoping rules.

## Component-local data

Page data always goes resolver → store → page. Small data that belongs to one component rather than to a page (dropdown options inside a dialog, a type-ahead search, an async validator) doesn't need the store: the component calls the module's API service directly. The URL still lives in the API service.

- **RxJS + `toSignal()`** (v16+), the default, because it works with the API service's Observables and with operators such as `debounceTime` and `switchMap`:
  ```ts
  private readonly api = inject(UserApi);
  protected readonly query = signal('');
  protected readonly suggestions = toSignal(
    toObservable(this.query).pipe(
      debounceTime(300),
      switchMap((query) => (query.length < 2 ? of([]) : this.api.suggest(query))),
    ),
    { initialValue: [] },
  );
  ```
- **`resource()`** (v19+) for an async loader that depends on signals and calls an API service method.
- **`httpResource()`** (v19.2+) takes a URL, so use it only when the API service exposes the URL (for example a `suggestUrl(query)` method). Never write the URL in the component.

For long-lived streams (WebSockets, `interval`, router events), use `takeUntilDestroyed()` or `toSignal()` so they are cleaned up.

## Effects

Use `effect()` only for side effects that leave the signal graph, such as logging, `localStorage` or third-party DOM libraries. Don't use it to copy one signal into another: use `computed()` or `linkedSignal()` for that.
