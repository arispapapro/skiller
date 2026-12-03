# Project structure

Use this structure when creating a new Angular project or module, or when the user asks how to organise one.

In an existing project, **put new files where the project already puts them**, and name them the way the project already names them. Suggest moving to this structure only if the user asks, and never move or rename files without their approval.

## Recommended layout

`src/app/` has exactly three top-level folders: `core`, `modules` and `shared`.

```
src/
├── app/
│   ├── core/                        # App-wide infrastructure, not tied to a business area
│   │   ├── auth/                    # Auth service, token storage
│   │   ├── guards/                  # Functional route guards: auth.guard.ts
│   │   ├── interceptors/            # Functional HTTP interceptors: http-error.interceptor.ts
│   │   ├── layout/                  # Shell: header, sidebar, footer
│   │   └── error-handling/          # Global ErrorHandler, error pages
│   │
│   ├── modules/                     # One folder per business area
│   │   ├── users/
│   │   │   ├── pages/               # Routed (smart) components
│   │   │   │   ├── user-list-page/
│   │   │   │   │   ├── user-list-page.ts
│   │   │   │   │   ├── user-list-page.html
│   │   │   │   │   ├── user-list-page.scss
│   │   │   │   │   └── user-list-page.spec.ts
│   │   │   │   └── user-detail-page/
│   │   │   ├── components/          # Presentational components for this module only
│   │   │   │   └── user-card/
│   │   │   ├── enums/               # Enums for this module
│   │   │   │   └── user-role.enum.ts
│   │   │   ├── interfaces/          # Shapes of domain objects and API responses
│   │   │   │   └── user.interface.ts
│   │   │   ├── payloads/            # Request bodies sent to the API
│   │   │   │   ├── create-user.payload.ts
│   │   │   │   └── update-user.payload.ts
│   │   │   ├── resolvers/           # One resolver per page: loads its data into the store
│   │   │   │   ├── user-list.resolver.ts
│   │   │   │   └── user-detail.resolver.ts
│   │   │   ├── services/            # API service and signal store, scoped to this module
│   │   │   │   ├── user-api.ts
│   │   │   │   └── user-store.ts
│   │   │   ├── types/               # Type aliases, unions and utility types
│   │   │   │   └── user-filter.type.ts
│   │   │   ├── utils/               # Pure helper functions for this module
│   │   │   │   └── user-display-name.util.ts
│   │   │   ├── users-shell/         # Optional: <router-outlet /> that resets the store on leave
│   │   │   │   └── users-shell.ts
│   │   │   └── users.routes.ts      # Lazy-loaded routes and the module's providers
│   │   └── shared-module/           # Optional: business code shared by several modules
│   │       ├── components/
│   │       ├── enums/
│   │       ├── interfaces/
│   │       ├── payloads/
│   │       ├── services/            # providedIn: 'root'
│   │       ├── types/
│   │       └── utils/               # Same subfolders as a module, but no pages/ or routes
│   │
│   ├── shared/                      # Reusable, stateless building blocks
│   │   ├── ui/                      # Presentational components (button, modal, table)
│   │   ├── directives/
│   │   ├── pipes/
│   │   ├── enums/                   # Enums used by several modules
│   │   ├── interfaces/              # Interfaces used by several modules
│   │   ├── types/                   # Types used by several modules
│   │   └── utils/                   # Pure helper functions
│   │
│   ├── app.config.ts                # Providers: router, HttpClient, interceptors
│   ├── app.routes.ts                # Top-level routes, lazy-loads each module
│   └── app.ts                       # Root component
│
├── environments/
│   ├── environment.ts
│   └── environment.development.ts
├── assets/                          # Or public/ in newer CLI projects
├── styles/
│   ├── _tokens.scss                 # All design tokens as --variables (see styles.md)
│   ├── _reset.scss                  # Optional: reset / base element styles
│   └── _mixins.scss                 # Optional: SCSS mixins, e.g. breakpoints
└── styles.scss                      # Global entry point: loads tokens once
```

> **Note:** Here `modules/` means business areas, not Angular `NgModule`s. Each module is a folder of standalone components with its own lazy-loaded `*.routes.ts`. Don't add `NgModule` classes to it.

## What goes where

| Folder | Put here | Don't put here |
|---|---|---|
| `core` | App-wide infrastructure that isn't tied to a business area: auth, guards, interceptors, layout shell, global error handling, app-wide config | Business logic for one area, reusable UI components |
| `modules` | Everything for one business area: its pages, components, enums, interfaces, payloads, resolvers, services, types and utils. Optionally a `shared-module/` for business code that several modules use | Generic, domain-free UI and helpers (those go in `shared`) |
| `shared` | Stateless, reusable pieces: UI components, directives, pipes, shared enums, interfaces and types, pure helper functions | Services that hold state or call APIs, anything tied to one business area |

## Inside a module

Create a subfolder only when the module needs it. A small module might have only `pages/`, `services/` and `interfaces/`.

| Subfolder | Contains | File → class | Example |
|---|---|---|---|
| `pages/` | Routed components that read their data from the module's store | `user-list-page.ts` → `UserListPage` | `user-list-page/` |
| `components/` | Presentational components used only in this module | `user-card.ts` → `UserCard` | `user-card/` |
| `enums/` | Fixed sets of named values | `user-role.enum.ts` → `UserRole` | `export enum UserRole { Admin = 'ADMIN', Member = 'MEMBER' }` |
| `interfaces/` | Shapes of domain objects and API responses | `user.interface.ts` → `User` | `export interface User { id: string; name: string; email: string; role: UserRole; active: boolean }` |
| `payloads/` | Request bodies sent to the API (create, update, search) | `create-user.payload.ts` → `CreateUserPayload` | `export interface CreateUserPayload { name: string; email: string; role: UserRole }` |
| `resolvers/` | One functional resolver per page, which loads the page's data into the store | `user-list.resolver.ts` → `userListResolver` | See [page-data-flow.md](page-data-flow.md#resolvers) |
| `services/` | The API service (endpoints, no state) and the signal store (the module's state) | `user-api.ts` → `UserApi`, `user-store.ts` → `UserStore` | See [services-and-state.md](services-and-state.md) |
| `types/` | Type aliases, unions and utility types that aren't object shapes | `user-filter.type.ts` → `UserFilter` | `export type UserFilter = 'all' \| 'active' \| 'inactive';` |
| `utils/` | Pure functions: no `inject()`, no side effects (Angular types and helpers such as `ValidatorFn` are fine) | `user-display-name.util.ts` → `userDisplayName` | `export function userDisplayName(user: User): string { ... }` |

Guidelines:
- **Interfaces vs payloads:** an interface describes data you *receive* or work with. A payload describes data you *send*. Keep them separate even when they look alike, so API changes on one side don't break the other.
- **Interfaces vs types:** use `interface` for object shapes and `type` for unions, mapped types and aliases.
- **Enums:** prefer string enums so values stay readable in API calls and logs.
- **Utils:** keep them pure (no `inject()`, no side effects) so they are easy to unit test. They may import Angular types and helpers, for example a form validator typed as `ValidatorFn`. Anything that needs injection belongs in `services/`.
- **Promote shared code:** when a second module needs something, move it out of the first module. See the `shared-module` section for where it goes.

## Module routes and service scope

Each module's services are scoped to that module: `users.routes.ts` lists them in the `providers` of the module's parent route, and each child route has its page's resolver. See the full example in [page-data-flow.md](page-data-flow.md#routes).

`app.routes.ts` lazy-loads each module:

```ts
// app.routes.ts
export const routes: Routes = [
  { path: 'users', loadChildren: () => import('./modules/users/users.routes').then((m) => m.USERS_ROUTES) },
  { path: '', pathMatch: 'full', redirectTo: 'users' },
];
```

| Where the service lives | How to provide it |
|---|---|
| `modules/<x>/services/` | `@Injectable()` with no `providedIn`, listed in the module route's `providers` |
| `modules/shared-module/services/` | `@Injectable({ providedIn: 'root' })` |
| `core/` | `@Injectable({ providedIn: 'root' })`, or in `app.config.ts` |
| `shared/` | No stateful or API services (see "What goes where") |

**Module services are not destroyed when the user leaves the module** unless the router's auto-cleanup is turned on. Scoping them to the module route controls *who can inject them*, not how long they live. See [services-and-state.md](services-and-state.md#service-lifetime-and-resetting-state) for how to reset module state.

## The optional `modules/shared-module/`

Many projects have a `shared-module/` folder inside `modules/`. It is **optional**: create it only when two or more modules need the same business code. Don't create an empty one in a new project.

It uses the same subfolders as a regular module (`components/`, `enums/`, `interfaces/`, `payloads/`, `services/`, `types/`, `utils/`), but it has no `pages/` and no routes, because it is never navigated to. Its services use `providedIn: 'root'`, because it has no route to provide them on.

**`shared-module` vs `app/shared`:**

| | `modules/shared-module/` | `app/shared/` |
|---|---|---|
| Knows about the business domain | Yes (for example an `Address` interface, a `Currency` enum, a `customer-picker` component) | No, it's generic (button, modal, date pipe) |
| Can call APIs or hold state | Yes | No |
| Could be copied to another project unchanged | Usually not | Yes |

**Where shared code goes**, when a second module needs it:
1. Generic and stateless, with no business meaning → `app/shared/`.
2. Business-specific, or needs to call an API or hold state → `modules/shared-module/`.
3. App-wide infrastructure (auth, guards, interceptors, layout) → `app/core/`.

## Dependency rules

| Folder | Can import from | Must not import from |
|---|---|---|
| `modules/<x>` | `core`, `shared`, `modules/shared-module`, its own folder | Other modules |
| `modules/shared-module` | `core`, `shared` | Any other module |
| `shared` | Other `shared` code | `core`, `modules` |
| `core` | `shared` | `modules` |

Modules never import from each other directly. Move the code they both need into `modules/shared-module/`, `shared/` or `core/`, using the list above.

`core` stays independent of `modules/`, including `shared-module`. Anything `core` needs, such as the current user shown in the header, lives in `core` itself (for example in `core/auth/`).

### Enforcing the rules with ESLint

In a new project, propose an ESLint rule that enforces the table above, so violations show up in the editor and in CI. Ask before adding the dependency or changing the ESLint config.

[eslint-plugin-boundaries](https://github.com/javierbrea/eslint-plugin-boundaries) fits this structure. A starting point for `eslint.config.js`; check the option names against the docs for the installed plugin version, because they change between major versions:

```js
import boundaries from 'eslint-plugin-boundaries';

export default [
  {
    files: ['src/**/*.ts'],
    plugins: { boundaries },
    settings: {
      // Order matters: shared-module must come before the generic module pattern.
      'boundaries/elements': [
        { type: 'core', pattern: 'src/app/core' },
        { type: 'shared', pattern: 'src/app/shared' },
        { type: 'shared-module', pattern: 'src/app/modules/shared-module' },
        { type: 'module', pattern: 'src/app/modules/*', capture: ['moduleName'] },
      ],
    },
    rules: {
      'boundaries/element-types': ['error', {
        default: 'disallow',
        rules: [
          { from: 'core', allow: ['core', 'shared'] },
          { from: 'shared', allow: ['shared'] },
          { from: 'shared-module', allow: ['shared-module', 'core', 'shared'] },
          { from: 'module', allow: ['core', 'shared', 'shared-module', ['module', { moduleName: '${from.moduleName}' }]] },
        ],
      }],
    },
  },
];
```

After adding it, run the linter once and check that it flags a deliberate cross-module import, so you know the patterns match the project's paths.

## Naming

- **Everything in kebab-case.** One folder per component, holding its `.ts`, `.html`, `.scss` and `.spec.ts` files.
- **Components, directives, pipes and services have no type suffix**, in the file or the class: `user-card.ts` → `UserCard`, `user-api.ts` → `UserApi`. The folder (`components/`, `services/`) already says what they are. This is the Angular CLI default from v20.
- **Pages end in `-page`**: `user-list-page.ts` → `UserListPage`.
- **Everything else keeps a dot suffix in the file name**: `.enum.ts`, `.interface.ts`, `.payload.ts`, `.resolver.ts`, `.guard.ts`, `.interceptor.ts`, `.type.ts`, `.util.ts`. Guards, interceptors and resolvers are functions named in camelCase: `auth.guard.ts` → `authGuard`, `http-error.interceptor.ts` → `httpErrorInterceptor`. Class and type names don't repeat the suffix (`User`, not `UserInterface`), except payloads (`CreateUserPayload`).
- **Existing projects:** if the project already uses suffixes such as `user-api.service.ts`, keep using them. Don't mix the two styles in one project.

### CLI defaults in `angular.json`

The CLI's own defaults already match the rules above for components and services in v20 and later. From v20, the CLI names guards, interceptors and resolvers with a dash (`auth-guard.ts`). Add these `schematics` defaults so enums, interfaces, guards, interceptors and resolvers match the rules:

```json
"schematics": {
  "@schematics/angular:enum": { "type": "enum" },
  "@schematics/angular:interface": { "type": "interface" },
  "@schematics/angular:guard": { "typeSeparator": "." },
  "@schematics/angular:interceptor": { "typeSeparator": "." },
  "@schematics/angular:resolver": { "typeSeparator": "." }
}
```

- The enum generator's `type` option appends the given type to the file name, so `"type": "enum"` gives `user-role.enum.ts`. Older CLI versions may not have this option.
- Check the generated file names the first time you use these settings, and adjust them if the CLI version behaves differently.
- Before v20, the CLI adds suffixes to components and services (`user-api.service.ts`). In those projects, follow the project's existing style.
- `ng generate interface create-user payload` creates `create-user.payload.ts`. Types and utils have no generator: create them by hand.

## Conventions

- **Lazy-load every module** from `app.routes.ts` (see the example above).
- **Add path aliases** in `tsconfig.json` so imports stay short and the folder boundaries are clear:
  ```json
  "paths": {
    "@core/*": ["src/app/core/*"],
    "@modules/*": ["src/app/modules/*"],
    "@shared/*": ["src/app/shared/*"],
    "@env/*": ["src/environments/*"]
  }
  ```
- **Avoid barrel files (`index.ts`) inside `app/`** unless the project already uses them. They hide circular imports and can slow down builds.
- **Keep folders shallow.** If a module grows large, split it into smaller modules rather than nesting many levels deep.
