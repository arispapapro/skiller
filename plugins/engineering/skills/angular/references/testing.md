# Testing

Check `angular.json` and `package.json` first to see which test runner the project uses (Vitest, Jest or Karma/Jasmine), and match the existing spec files.

## Zone.js or zoneless?

How a test triggers rendering depends on whether the app uses zone.js:

| App type | How to tell | How to render in a test |
|---|---|---|
| zone.js | `zone.js` is listed in `polyfills` in `angular.json` | `fixture.detectChanges()`, then `await fixture.whenStable()` if there is async work |
| Zoneless | No `zone.js` in `polyfills`, and `app.config.ts` calls `provideZonelessChangeDetection()` (v20+) or `provideExperimentalZonelessChangeDetection()` (v18–v19) | `await fixture.whenStable()` |

Newer Angular versions create zoneless projects by default; check the project rather than assuming.

In a zone.js project, `whenStable()` alone does not render the component, so the DOM stays empty and the test fails or passes for the wrong reason. If you are unsure, call `fixture.detectChanges()` first: it works in both.

## What to test at each layer

The resolver → store → page flow (see [page-data-flow.md](page-data-flow.md)) gives each layer one job, so test each on its own:

| Layer | Test | Mock |
|---|---|---|
| Store | Signals after `load…()`, filters, write methods, the error path, and that each load's `loading` / `error` stay separate | The API service |
| Resolver | It calls the right store method with the right parameters, and redirects when a parameter is missing | The store |
| Page | It renders the store's signals and calls the store on user actions | The store |
| Presentational component | Inputs render, outputs emit | Nothing |
| API service | URLs, methods and bodies | `HttpTestingController` |

Shared test data, typed with the real interfaces so tests stop compiling when an interface changes:

```ts
import { UserRole } from '../enums/user-role.enum';
import { User } from '../interfaces/user.interface';

const ada: User = { id: '1', name: 'Ada', email: 'ada@example.com', role: UserRole.Member, active: true };
```

## Store test

```ts
import { TestBed } from '@angular/core/testing';
import { firstValueFrom, of, throwError } from 'rxjs';
import { UserApi } from './user-api';
import { UserStore } from './user-store';

describe('UserStore', () => {
  function setup(api: Partial<UserApi>): UserStore {
    TestBed.configureTestingModule({
      providers: [UserStore, { provide: UserApi, useValue: api }],
    });
    return TestBed.inject(UserStore);
  }

  it('stores the loaded users', async () => {
    const store = setup({ getAll: () => of([ada]) });
    await firstValueFrom(store.loadUsers());
    expect(store.visibleUsers()).toEqual([ada]);
    expect(store.usersError()).toBeNull();
  });

  it('changes no state until the load is subscribed', () => {
    const store = setup({ getAll: () => of([ada]) });
    store.loadUsers(); // Not subscribed.
    expect(store.usersLoading()).toBe(false);
  });

  it('records an error and still completes', async () => {
    const store = setup({ getAll: () => throwError(() => new Error('500')) });
    await firstValueFrom(store.loadUsers());
    expect(store.usersError()).not.toBeNull();
    expect(store.usersLoading()).toBe(false);
  });

  it('keeps each load state separate', async () => {
    const store = setup({ getAll: () => of([ada]), getById: () => throwError(() => new Error('404')) });
    await firstValueFrom(store.loadUsers());
    await firstValueFrom(store.loadUser('2'));
    expect(store.userError()).not.toBeNull();
    expect(store.usersError()).toBeNull();
  });
});
```

## Resolver test

```ts
import { TestBed } from '@angular/core/testing';
import { ActivatedRouteSnapshot, RouterStateSnapshot, convertToParamMap, provideRouter } from '@angular/router';
import { isObservable, of } from 'rxjs';
import { UserStore } from '../services/user-store';
import { userDetailResolver } from './user-detail.resolver';

it('loads the user from the id in the route', () => {
  const loadUser = vi.fn(() => of(undefined)); // jasmine.createSpy() or jest.fn() in other runners
  TestBed.configureTestingModule({
    providers: [provideRouter([]), { provide: UserStore, useValue: { loadUser } }],
  });

  // Partial snapshots are acceptable in tests.
  const route = { paramMap: convertToParamMap({ id: '1' }) } as ActivatedRouteSnapshot;
  const result = TestBed.runInInjectionContext(() => userDetailResolver(route, {} as RouterStateSnapshot));

  expect(isObservable(result)).toBe(true);
  expect(loadUser).toHaveBeenCalledWith('1');
});
```

## Module shell test

```ts
import { TestBed } from '@angular/core/testing';
import { provideRouter } from '@angular/router';
import { UserStore } from '../services/user-store';
import { UsersShell } from './users-shell';

it('resets the store when the user leaves the module', () => {
  const reset = vi.fn(); // jasmine.createSpy() or jest.fn() in other runners
  TestBed.configureTestingModule({
    imports: [UsersShell],
    providers: [provideRouter([]), { provide: UserStore, useValue: { reset } }],
  });

  const fixture = TestBed.createComponent(UsersShell);
  expect(reset).not.toHaveBeenCalled();

  fixture.destroy(); // What the router does when the user leaves the module.
  expect(reset).toHaveBeenCalledTimes(1);
});
```

## Page test

Pages inject module-scoped services, which are not provided in the root injector. Provide the store as a mock with signals:

```ts
await TestBed.configureTestingModule({
  imports: [UserListPage],
  providers: [
    provideRouter([]),
    {
      provide: UserStore,
      useValue: {
        visibleUsers: signal([ada]),
        search: signal(''),
        usersLoading: signal(false),
        usersError: signal(null),
        reloadUsers: () => {},
        setSearch: () => {},
      },
    },
  ],
}).compileComponents();
```

## Presentational component test

```ts
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { UserList } from './user-list';

describe('UserList', () => {
  let fixture: ComponentFixture<UserList>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({ imports: [UserList] }).compileComponents();

    fixture = TestBed.createComponent(UserList);
    fixture.componentRef.setInput('users', [ada]);
    fixture.detectChanges(); // Needed for zone.js. Harmless in zoneless apps.
    await fixture.whenStable();
  });

  it('renders one item per user', () => {
    expect(fixture.nativeElement.querySelectorAll('li').length).toBe(1);
  });

  it('emits the search text', () => {
    const emitted: string[] = [];
    fixture.componentInstance.searchChange.subscribe((value) => emitted.push(value));

    const field: HTMLInputElement = fixture.nativeElement.querySelector('input');
    field.value = 'ad';
    field.dispatchEvent(new Event('input'));

    expect(emitted).toEqual(['ad']);
  });
});
```

- Set signal inputs with `fixture.componentRef.setInput()`.
- Test what the user sees in the DOM, not private fields.

## API service test

Module services have no `providedIn`, so list them in `providers`:

```ts
import { provideHttpClient } from '@angular/common/http';
import { HttpTestingController, provideHttpClientTesting } from '@angular/common/http/testing';
import { TestBed } from '@angular/core/testing';
import { UserApi } from './user-api';

describe('UserApi', () => {
  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [UserApi, provideHttpClient(), provideHttpClientTesting()],
    });
  });

  it('fetches users', () => {
    const api = TestBed.inject(UserApi);
    const http = TestBed.inject(HttpTestingController);

    api.getAll().subscribe((users) => expect(users).toEqual([]));

    http.expectOne('/api/users').flush([]);
    http.verify();
  });
});
```

Also test form validation and the mapping from form value to payload (see [forms.md](forms.md)). For edit pages, test that the form refills when `selectedUser` changes, that the form is hidden when `userError()` is set, and that saving uses the store item's id.
