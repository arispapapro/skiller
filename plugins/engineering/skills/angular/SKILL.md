---
name: angular
description: Write, refactor or review Angular code using modern Angular practices (standalone components, signals, new control flow, inject(), OnPush) and a core / modules / shared project structure. Use when the user works on an Angular project, asks to create or change an Angular component, service, directive, pipe, route, form, style or test, asks about design tokens / CSS variables, or asks how to structure or organise an Angular app.
---

# Angular

Use this skill to write Angular code that follows modern Angular conventions and matches the project you are working in.

## 1. Check the project before writing code

1. Read `package.json` to find the `@angular/core` version. Use only APIs that version supports (see the **Since** column below).
2. Read `angular.json` to find the component prefix, style language (`scss`, `css`), test runner and `schematics` defaults.
3. Check whether the app is zoneless: no `zone.js` in `polyfills` in `angular.json`, and `provideZonelessChangeDetection()` (v20+) or `provideExperimentalZonelessChangeDetection()` (v18–v19) in `app.config.ts`. This changes how tests trigger rendering.
4. Look at two or three existing components and services. **If the project already has its own conventions, follow them over the defaults below.**
5. Before writing code that handles errors, find how the project shows and logs them (notifications, inline states, logging service). Follow it. If there is no approach yet, ask the user instead of choosing one. See [references/error-handling.md](references/error-handling.md).
6. Find the project's tokens file (the `--variables` for colors, spacing, typography and so on) and use its variables in component styles. If there is none, propose one as described in [references/styles.md](references/styles.md).
7. Look at how `src/app` is organised. Put new files where the project already puts similar files. For a new project or module, or when the user asks how to organise the code, propose the `core` / `modules` / `shared` structure in [references/project-structure.md](references/project-structure.md).

## 2. Defaults for new code

| Topic | Do | Since | Older versions / avoid |
|---|---|---|---|
| Components | Standalone (leave out `standalone: true` from v19, where it's the default) | v15 | Avoid new `NgModule`s |
| Change detection | `ChangeDetectionStrategy.OnPush` | all | Avoid default change detection |
| Inputs | `input()`, `input.required()` | v17.1 | `@Input()` |
| Two-way binding | `model()` | v17.2 | `@Input()` + `@Output() xChange` |
| Outputs | `output()` | v17.3 | `@Output()` + `EventEmitter` |
| Queries | `viewChild()`, `viewChildren()`, `contentChild()`, `contentChildren()` | v17.2 | `@ViewChild()` and friends |
| Local state | `signal()`, `computed()` | v16 | Avoid plain mutable fields for state the template reads |
| Derived writable state | `linkedSignal()` | v19 | `signal()` + reset it where the source changes |
| Dependency injection | `inject()` | v14 | Avoid constructor parameter injection |
| Templates | `@if`, `@for` (with `track`), `@switch`, `@defer` | v17 | `*ngIf`, `*ngFor`, `ngSwitch` |
| Class/style bindings | `[class.active]`, `[style.width.px]` | all | Avoid `ngClass`, `ngStyle` |
| Host bindings | The `host: {}` field in the decorator | all | Avoid `@HostBinding`, `@HostListener` |
| Page data | Resolver → store → page (see section 3) | v15 | Avoid fetching in the page's constructor or `ngOnInit` |
| Component-local data | The module's API service + `toSignal()` (or `resource()` / `httpResource()` with a URL from the API service), for small data that isn't page data | v16 / v19 / v19.2 | Avoid manual `subscribe()` without cleanup, and URLs outside the API service |
| Subscriptions | `takeUntilDestroyed()` when you must subscribe | v16 | Avoid `ngOnDestroy` + `Subject` |
| Routing | Lazy `loadComponent` / `loadChildren`, functional guards and resolvers | v15 | Avoid class-based guards and resolvers |
| Service scope | Module services: `@Injectable()` + the module route's `providers`. `shared-module` and `core` services: `providedIn: 'root'` | v14 | See [services-and-state.md](references/services-and-state.md) |
| Module state reset | Router auto-cleanup (`withExperimentalAutoCleanupInjectors()`, later `withAutoCleanupInjectors()`), proposed to the user | v21.1 | A module shell component that calls `store.reset()` when it's destroyed |
| Forms | Typed reactive forms (`FormBuilder.nonNullable`) | v14 | Avoid untyped forms, and template-driven forms for complex cases |
| Styles | All design values as `--variables` in one tokens file (`src/styles/_tokens.scss`), loaded once from `styles.scss`; components use `var(--…)` | all | Avoid hardcoded colors, spacing, font sizes, radii, shadows and z-indexes in components |

`resource()` and `httpResource()` were experimental when they shipped. Before using them, check that their status in the project's version suits the user.

## 3. Page data flow: resolver → store → page

Every page that shows server data follows this flow (details in [references/page-data-flow.md](references/page-data-flow.md)):

1. **The page's route has a resolver.** Every page with server data has one; pages that need the same data (detail and edit) may share it.
2. **The resolver calls a `load…()` method on the module's store** and returns its `Observable<void>`. It doesn't return the data itself.
3. **The store** calls the API service and puts the result in its signals, with one `loading` and one `error` signal per load method.
4. **The page reads the store's signals.** It doesn't call the API, doesn't read `ActivatedRoute.data`, and doesn't fetch data in its constructor.
5. **Writes also go through the store** (`create()`, `update()`, `remove()`).

In an existing project that loads page data differently, follow the project, and mention this pattern only if the user asks.

Because the page opens only after its data is loaded, check how the project shows that a navigation is in progress (a progress bar, a spinner, or nothing). Follow it, or ask the user if there is nothing yet. See "Navigation feedback" in [page-data-flow.md](references/page-data-flow.md#navigation-feedback).

## 4. Workflow

1. **Generate with the CLI when possible.** Run `ng generate component|service|pipe|directive|resolver|enum|interface <path>`, then edit the result.
   - **Check the generated file names** against the naming rules in [project-structure.md](references/project-structure.md#naming). Rename them if they don't match.
   - **In a new project**, propose adding the `schematics` defaults from that section to `angular.json` once, so the CLI generates the right names from then on. Ask before changing `angular.json`.
   - **Payloads, types and utils** have no generator. Create them by hand.
2. **Keep components small.** Move data access and business logic into services, and keep components focused on presentation.
3. **Type everything.** Avoid `any`, non-null assertions (`!`) and unsafe casts. Use interfaces for data you receive and payloads for data you send.
4. **Check accessibility.** Use semantic HTML, label every form control and make sure everything works with the keyboard.
5. **Verify your work.** Run the build (`ng build`) and the tests for the files you touched before calling the task done.

## 5. Reference

Read these only when the task needs them:

- [references/page-data-flow.md](references/page-data-flow.md): the resolver → store → page pattern with full store, resolver, route and page examples
- [references/project-structure.md](references/project-structure.md): folder layout, naming, module and service scope, dependency rules
- [references/components.md](references/components.md): component patterns and a full example
- [references/services-and-state.md](references/services-and-state.md): services, HTTP, signal-based stores, their scope and lifetime
- [references/styles.md](references/styles.md): the design tokens file (`--variables`), where it lives, how components use it, themes and breakpoints
- [references/forms.md](references/forms.md): typed reactive forms, validation, mapping form values to payloads
- [references/error-handling.md](references/error-handling.md): how to find and follow the project's error-handling approach (or ask the user), rules for every project, interceptor and error-handler building blocks
- [references/testing.md](references/testing.md): unit-testing components and services, zone.js vs zoneless

## 6. Code review checklist

When reviewing Angular code, look for the following.

**Correctness**
- [ ] Missing `track` in `@for`, or `track` on an unstable value
- [ ] Subscriptions that are never cleaned up
- [ ] Signals that get set inside `effect()` (prefer `computed()` or `linkedSignal()`)
- [ ] Use of `any`, non-null assertions (`!`) or unsafe casts
- [ ] Requests without an error path, or loading flags not reset on error
- [ ] Errors reported twice (for example by an interceptor and again by the component), or not at all
- [ ] Error handling that differs from the rest of the project (a toast where the project shows errors inline, or the reverse)
- [ ] APIs newer than the project's Angular version

**Design**
- [ ] Components missing `OnPush`
- [ ] Logic in templates that belongs in `computed()`
- [ ] Direct DOM access instead of bindings or the `Renderer2`
- [ ] Large components that should be split up
- [ ] Hardcoded colors, spacing, font sizes, radii, shadows or z-indexes in component styles instead of `var(--…)` tokens
- [ ] New global tokens defined outside the tokens file, or the tokens file imported into a component's `.scss`

**Structure and naming**
- [ ] A module that imports from another module (only `core`, `shared` and `modules/shared-module` may be imported)
- [ ] Code in `app/shared` that holds state, calls an API or knows about the business domain
- [ ] A module service with `providedIn: 'root'`, or a `shared-module` service without it
- [ ] Module state that should reset but doesn't (no router auto-cleanup and no module shell calling `store.reset()`)
- [ ] `core` importing from `modules/`, including `shared-module`
- [ ] Presentational components that hold feature state, such as filters, that belongs in the store
- [ ] A page that shows server data without its own resolver, or that fetches data itself
- [ ] A resolver that returns data to the page instead of loading it into the store, or a page that reads `ActivatedRoute.data`
- [ ] Pages or resolvers that call the API service directly instead of going through the store
- [ ] URLs built anywhere other than the API service
- [ ] Store `load…()` methods that change state before they're subscribed (missing `defer()`)
- [ ] One `loading` / `error` pair shared by several loads in a store, or a page reading another load's signals
- [ ] Pages that show a store item without checking that load's error first (the store keeps the previous item after a failed load)
- [ ] Edit pages that save with the id from the URL instead of the store's loaded item
- [ ] Page code that copies store data once in the constructor (for example filling an edit form) instead of reacting with `effect()`, which breaks when the page is reused for another item
- [ ] Pages with filters in the query string whose route lacks `runGuardsAndResolvers: 'paramsOrQueryParamsChange'`
- [ ] Files in the wrong subfolder (for example a request body in `interfaces/` instead of `payloads/`)
- [ ] File or class names that don't follow the naming rules
- [ ] A module that isn't lazy-loaded from `app.routes.ts`

**Security**
- [ ] `[innerHTML]` bound to data from users or the API without a clear reason
- [ ] Any use of `bypassSecurityTrust*`
- [ ] Secrets, API keys or tokens in code or `environment*.ts` files (they ship to the browser)
- [ ] Tokens stored in `localStorage` without the team having agreed to it

**Performance**
- [ ] Heavy, below-the-fold content not wrapped in `@defer`
- [ ] Methods called in templates that do real work (use `computed()` or a pure pipe)
- [ ] Large libraries imported whole when only a small part is used
- [ ] Large lists without `track`, or without pagination or virtual scrolling
