# Error handling

How errors are shown and reported **differs from project to project**: some show toast notifications, some show errors inline on the page, some do both, and logging may go to the console or to a service such as Sentry. Don't impose one approach. Find what the project does and follow it.

## 1. Find the project's approach

Before writing code that handles errors, look for:

| What | Where to look |
|---|---|
| HTTP interceptors that handle errors | `core/interceptors/`, `provideHttpClient(withInterceptors([...]))` in `app.config.ts` |
| A custom global `ErrorHandler` | `{ provide: ErrorHandler, ... }` in `app.config.ts` |
| A notification service | `MatSnackBar`, `ToastrService`, PrimeNG `MessageService`, or the project's own toast/notifier service |
| A logging or monitoring service | Sentry, Application Insights, Datadog, or the project's own logger |
| How existing pages show errors | Inline error states, toasts, error pages, or a mix |
| Who handles 401 and 403 | Usually an auth interceptor or guard in `core/` |

Then **follow what you find**: show errors the same way existing pages do, report them through the same service, and add to the existing interceptors instead of creating new ones.

## 2. If the project has no approach yet

Don't pick one yourself. Ask the user, for example:

- Should errors be shown as **notifications (toasts)**, **inline on the page**, or **both**?
- Should errors be **logged to a service** (which one), or only to the console?
- How should **401** and **403** be handled (login redirect, token refresh, a "forbidden" page, an inline message)?

Once the user decides, suggest writing the decision down (for example in the project's `CLAUDE.md` or README) so the next task follows it too.

## 3. Rules for every project

These hold whatever approach the project uses:

- **Never swallow errors silently.** No empty `catchError(() => EMPTY)` and no `subscribe()` on a request without an error path. Every error is either shown to the user, logged, or both.
- **Report each error once.** If an interceptor already notifies or logs, the component and the global handler must not do it again. If the global handler skips some errors, make sure something else logs them.
- **Interceptors always rethrow** after handling (`return throwError(() => error)`), so the caller can still react and reset its loading state.
- **Reset loading flags on error** as well as on success.
- **Every async view handles its error state**, in whatever form the project uses (inline message, toast, or both).
- **Don't show technical details** (status codes, stack traces, raw server messages) to the user. Show what they can do next.
- **Retry only safe requests.** `retry({ count: 2, delay: 500 })` is fine on GET requests that can fail briefly. Never retry POST, PUT or DELETE automatically.
- **Leave validation errors (400, 409, 422) to the form** that sent the request, so they appear next to the fields (see [forms.md](forms.md)).

## 4. Angular building blocks

Use these when adding to the project's approach. Adapt what they do with the error to what the project decided.

**Interceptor skeleton:**

```ts
// core/interceptors/http-error.interceptor.ts
import { HttpErrorResponse, HttpInterceptorFn } from '@angular/common/http';
import { catchError, throwError } from 'rxjs';

export const httpErrorInterceptor: HttpInterceptorFn = (req, next) =>
  next(req).pipe(
    catchError((error: unknown) => {
      if (error instanceof HttpErrorResponse) {
        // Log, notify or redirect here, following the project's approach.
      }
      return throwError(() => error);
    }),
  );
```

**Global error handler skeleton:**

```ts
// core/error-handling/global-error-handler.ts
import { ErrorHandler, Injectable } from '@angular/core';

@Injectable()
export class GlobalErrorHandler implements ErrorHandler {
  handleError(error: unknown): void {
    // Report through the project's logging service, or console.error if it has none.
    // Skip only errors that you know were already reported elsewhere.
    console.error(error);
  }
}
```

Register it in `app.config.ts` with `{ provide: ErrorHandler, useClass: GlobalErrorHandler }`.

**Error state with `httpResource()` / `resource()`.** Check `error()` before reading `value()`: in newer versions, reading `value()` while the resource is in an error state throws.

```html
@if (user.isLoading()) {
  <p>Loading…</p>
} @else if (user.error()) {
  <p role="alert">Couldn't load the user.</p>
  <button type="button" (click)="user.reload()">Try again</button>
} @else {
  @if (user.value(); as u) {
    <app-user-card [user]="u" />
  }
}
```

**In stores**, keep one `loading` and one `error` signal per load method, clear the error when a new request starts, and reset `loading` in the error path. See the store in [page-data-flow.md](page-data-flow.md#store). How the page shows `error()` (inline or as a notification) follows the project's approach.
