# Forms

Use **typed reactive forms** by default. Use template-driven forms only for very small forms (one or two fields) or when the project already uses them.

Angular v21 added experimental Signal Forms (`@angular/forms/signals`). Use them only if the project already does or the user asks.

## Typed form with `nonNullable`

```ts
// modules/users/pages/user-create-page/user-create-page.ts
import { ChangeDetectionStrategy, Component, inject, signal } from '@angular/core';
import { FormBuilder, ReactiveFormsModule, Validators } from '@angular/forms';
import { Router } from '@angular/router';
import { UserRole } from '../../enums/user-role.enum';
import { CreateUserPayload } from '../../payloads/create-user.payload';
import { UserStore } from '../../services/user-store';

@Component({
  selector: 'app-user-create-page',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [ReactiveFormsModule],
  templateUrl: './user-create-page.html',
})
export class UserCreatePage {
  private readonly fb = inject(FormBuilder).nonNullable;
  private readonly store = inject(UserStore);
  private readonly router = inject(Router);

  protected readonly saving = signal(false);
  protected readonly roles = Object.values(UserRole);

  protected readonly form = this.fb.group({
    name: ['', [Validators.required, Validators.maxLength(100)]],
    email: ['', [Validators.required, Validators.email]],
    role: [UserRole.Member],
  });

  protected submit(): void {
    if (this.form.invalid) {
      this.form.markAllAsTouched();
      return;
    }

    this.saving.set(true);
    this.store.create(this.toPayload()).subscribe({
      next: (user) => this.router.navigate(['/users', user.id]),
      error: () => {
        this.saving.set(false);
        // Show the error the way the project does (inline message, notification or both).
        // See error-handling.md. For validation errors, see "Server-side validation errors" below.
      },
    });
  }

  private toPayload(): CreateUserPayload {
    const { name, email, role } = this.form.getRawValue();
    return { name: name.trim(), email: email.trim().toLowerCase(), role };
  }
}
```

```html
<form [formGroup]="form" (ngSubmit)="submit()" novalidate>
  <label for="name">Name</label>
  <input id="name" formControlName="name" [attr.aria-invalid]="form.controls.name.invalid && form.controls.name.touched" aria-describedby="name-error" />
  @if (form.controls.name.touched && form.controls.name.hasError('required')) {
    <p id="name-error" role="alert">Name is required.</p>
  }

  <label for="email">Email</label>
  <input id="email" type="email" formControlName="email" [attr.aria-invalid]="form.controls.email.invalid && form.controls.email.touched" aria-describedby="email-error" />
  @if (form.controls.email.touched && form.controls.email.invalid) {
    <p id="email-error" role="alert">Enter a valid email address.</p>
  }

  <label for="role">Role</label>
  <select id="role" formControlName="role">
    @for (role of roles; track role) {
      <option [value]="role">{{ role }}</option>
    }
  </select>

  <button type="submit" [disabled]="saving()">Create</button>
</form>
```

## Rules

- **Use `FormBuilder.nonNullable`** so `reset()` returns to the initial values instead of `null`, and types don't include `null`.
- **Map the form value to a payload** in one private method (`toPayload()`). Don't send `form.value` straight to the API. The form shape and the API shape will drift apart.
- **Use `getRawValue()`** in the mapping. `value` leaves out disabled controls.
- **Writes go through the store** (`store.create()`, `store.update()`), not the API service, so the store's signals stay up to date. See [page-data-flow.md](page-data-flow.md).
- **Edit pages get their data like any other page:** the route's resolver loads the item into the store, and the page fills the form from the store's signal with `effect()` (see "Edit pages" below). A create page with nothing to load needs no resolver.
- **Show errors after the user touches a field**, and call `markAllAsTouched()` on submit so all errors appear.
- **Prevent double submits** with a `saving` signal.
- **Make every field accessible:** a `<label>` linked by `for`/`id`, `aria-invalid` when the field is invalid and touched, `aria-describedby` pointing at the error, and `role="alert"` on error messages.

## Edit pages

The route `:id/edit` uses `userDetailResolver`, which loads the item into the store before the page opens (see [page-data-flow.md](page-data-flow.md#routes)).

```ts
// modules/users/pages/user-edit-page/user-edit-page.ts
import { ChangeDetectionStrategy, Component, effect, inject, signal } from '@angular/core';
import { FormBuilder, ReactiveFormsModule, Validators } from '@angular/forms';
import { Router, RouterLink } from '@angular/router';
import { UserRole } from '../../enums/user-role.enum';
import { UpdateUserPayload } from '../../payloads/update-user.payload';
import { UserStore } from '../../services/user-store';

@Component({
  selector: 'app-user-edit-page',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [ReactiveFormsModule, RouterLink],
  templateUrl: './user-edit-page.html',
})
export class UserEditPage {
  private readonly fb = inject(FormBuilder).nonNullable;
  protected readonly store = inject(UserStore);
  private readonly router = inject(Router);

  protected readonly saving = signal(false);
  protected readonly roles = Object.values(UserRole);

  protected readonly form = this.fb.group({
    name: ['', [Validators.required, Validators.maxLength(100)]],
    email: ['', [Validators.required, Validators.email]],
    role: [UserRole.Member],
  });

  constructor() {
    // Writing to a form is a side effect outside the signal graph, so effect() is the right tool.
    effect(() => {
      const user = this.store.selectedUser();
      if (user) {
        this.form.reset({ name: user.name, email: user.email, role: user.role });
      }
    });
  }

  protected submit(): void {
    // The id comes from the item the store loaded, never from the URL.
    const user = this.store.selectedUser();
    if (!user || this.store.userError()) {
      return;
    }
    if (this.form.invalid) {
      this.form.markAllAsTouched();
      return;
    }

    this.saving.set(true);
    this.store.update(user.id, this.toPayload()).subscribe({
      next: () => this.router.navigate(['/users', user.id]),
      error: () => {
        this.saving.set(false);
        // Show the error the way the project does. For validation errors, see "Server-side validation errors".
      },
    });
  }

  private toPayload(): UpdateUserPayload {
    const { name, email, role } = this.form.getRawValue();
    return { name: name.trim(), email: email.trim().toLowerCase(), role };
  }
}
```

```html
<!-- user-edit-page.html -->
@if (store.userError()) {
  <!-- The load failed: the store may still hold the previous user, so don't show the form. -->
  <p role="alert">{{ store.userError() }}</p>
  <a routerLink="/users">Back to users</a>
} @else {
  <form [formGroup]="form" (ngSubmit)="submit()" novalidate>
    <!-- Same fields as the create form above. -->
    <button type="submit" [disabled]="saving()">Save</button>
  </form>
}
```

- **Fill the form with `effect()`, not once in the constructor.** When the user goes from `/users/1/edit` to `/users/2/edit`, Angular reuses the page component, so the constructor doesn't run again and the form would keep user 1's values.
- **Show the error instead of the form when the load failed.** The store keeps the previous item until a new one arrives, so after a failed load for user 2 it still holds user 1.
- **Save with the id of the store's item, never the id from the URL**, so the form's values and the saved record always belong together.
- Use `form.reset(value)` rather than `patchValue()`, so the touched and dirty flags from the previous item are cleared too.
- Map the item into the form's shape if they differ, and the form back into an `UpdateUserPayload` in `toPayload()`.
- If the item can change while the user is editing (for example after a background reload), the `effect()` overwrites their edits. In that case, only reset the form when the item's `id` changes.

## Custom validators

Write validators as pure functions (no `inject()`, no side effects). Put them in the module's `utils/`, or in `shared/utils/` if several modules use them:

```ts
// shared/utils/no-whitespace.util.ts
import { AbstractControl, ValidationErrors, ValidatorFn } from '@angular/forms';

export const noWhitespace: ValidatorFn = (control: AbstractControl<string>): ValidationErrors | null =>
  control.value && control.value.trim().length === 0 ? { whitespace: true } : null;
```

For validation that needs the server (for example "email already taken"), use an async validator that calls a method on the module's API service. This is component-local data, so it doesn't go through the store, but the URL still lives in the API service. Debounce it, and run it with `updateOn: 'blur'` if it's expensive.

## Server-side validation errors

When the API rejects a payload with field errors, show them on the matching controls. Check the error's shape with a type guard instead of casting it:

```ts
// shared/types/field-errors.type.ts
export type FieldErrors = Record<string, string>;
```

```ts
// shared/utils/field-errors.util.ts
import { FieldErrors } from '../types/field-errors.type';

export function isFieldErrors(value: unknown): value is FieldErrors {
  return (
    typeof value === 'object' &&
    value !== null &&
    Object.values(value).every((message) => typeof message === 'string')
  );
}
```

```ts
// In the page's submit():
error: (err: HttpErrorResponse) => {
  this.saving.set(false);
  const errors: unknown = err.status === 422 ? err.error?.errors : undefined;
  if (isFieldErrors(errors)) {
    for (const [field, message] of Object.entries(errors)) {
      this.form.get(field)?.setErrors({ server: message });
    }
  }
}
```

Match the status code and error format to what the backend actually returns.
