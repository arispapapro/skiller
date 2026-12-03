# Component patterns

## Pages and presentational components

- **Pages** (`pages/`) are routed. Their data is loaded by their resolver into the module's store before they open (see [page-data-flow.md](page-data-flow.md)). A page injects the store, reads its signals, passes data down to presentational components, and turns their events into store calls. A page doesn't fetch data itself.
- **Presentational components** (`components/`) receive data through `input()` and report events through `output()`. They don't inject services and don't hold feature state such as filters. They are easy to test and reuse.

## Presentational component

`modules/users/components/user-list/`:

```ts
// user-list.ts
import { ChangeDetectionStrategy, Component, input, output } from '@angular/core';
import { User } from '../../interfaces/user.interface';

@Component({
  selector: 'app-user-list',
  changeDetection: ChangeDetectionStrategy.OnPush,
  templateUrl: './user-list.html',
  styleUrl: './user-list.scss',
  host: { class: 'user-list' },
})
export class UserList {
  readonly users = input.required<User[]>();
  readonly search = input('');
  readonly searchChange = output<string>();
  readonly selected = output<User>();

  protected onSearchInput(event: Event): void {
    const field = event.target as HTMLInputElement;
    this.searchChange.emit(field.value);
  }
}
```

```html
<!-- user-list.html -->
<label for="user-search">Search</label>
<input id="user-search" type="search" [value]="search()" (input)="onSearchInput($event)" />

@if (users().length) {
  <ul>
    @for (user of users(); track user.id) {
      <li [class.inactive]="!user.active">
        <button type="button" (click)="selected.emit(user)">{{ user.name }}</button>
      </li>
    }
  </ul>
} @else {
  <p>No users found.</p>
}
```

## Page

`modules/users/pages/user-list-page/`. The route's `userListResolver` has already loaded the users into `UserStore`:

```ts
// user-list-page.ts
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import { Router } from '@angular/router';
import { UserList } from '../../components/user-list/user-list';
import { User } from '../../interfaces/user.interface';
import { UserStore } from '../../services/user-store';

@Component({
  selector: 'app-user-list-page',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [UserList],
  templateUrl: './user-list-page.html',
  styleUrl: './user-list-page.scss',
})
export class UserListPage {
  protected readonly store = inject(UserStore);
  private readonly router = inject(Router);

  protected open(user: User): void {
    this.router.navigate(['/users', user.id]);
  }
}
```

This example shows errors inline. If the project shows them as notifications instead, follow that (see [error-handling.md](error-handling.md)).

```html
<!-- user-list-page.html -->
@if (store.usersError()) {
  <p role="alert">{{ store.usersError() }}</p>
  <button type="button" [disabled]="store.usersLoading()" (click)="store.reloadUsers()">Try again</button>
} @else {
  <app-user-list
    [users]="store.visibleUsers()"
    [search]="store.search()"
    (searchChange)="store.setSearch($event)"
    (selected)="open($event)"
  />
  @if (store.usersLoading()) {
    <p>Refreshing…</p>
  }
}
```

- The page reads only the signals of its own load (`usersLoading`, `usersError`). While the user's click on a user loads the detail page, `userLoading` changes, and the list page ignores it.
- `usersLoading()` is only true during a reload from this page: on first entry, the resolver finishes loading before the page opens.

## Two-way binding

Use `model()` when a parent needs to bind with `[(value)]`:

```ts
readonly value = model(0);
increment() { this.value.update((v) => v + 1); }
```

## Deferred loading

Wrap heavy, below-the-fold content in `@defer`:

```html
@defer (on viewport) {
  <app-heavy-chart [data]="data()" />
} @placeholder {
  <div class="chart-placeholder"></div>
}
```

## Template queries

Prefer the signal-based queries `viewChild()`, `viewChildren()`, `contentChild()` and `contentChildren()` over the `@ViewChild` decorators.
