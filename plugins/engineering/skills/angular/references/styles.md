# Styles and design tokens

Every project has **one tokens file** that holds all design values as CSS custom properties (`--variables`): colors, spacing, typography, radii, shadows, z-indexes and durations. Components use these variables and never hardcode those values.

In an existing project, look for its tokens file first (`_tokens.scss`, `tokens.css`, `variables.scss`, a theme file) and add to it. If the project keeps its values somewhere else, such as SCSS variables or a UI library theme, follow that and ask the user before introducing a new tokens file.

## Where it lives

```
src/
├── styles/
│   ├── _tokens.scss        # All --variables, on :root (and theme overrides)
│   ├── _reset.scss         # Optional: reset / base element styles
│   └── _mixins.scss        # Optional: SCSS mixins, e.g. breakpoints
└── styles.scss             # Global entry point, listed in angular.json "styles"
```

- Use `_tokens.scss` in SCSS projects and `tokens.css` in CSS projects (check `angular.json` for the style language).
- **Load the tokens once, globally**, from `styles.scss`:
  ```scss
  // src/styles.scss
  @use 'styles/tokens';
  @use 'styles/reset';
  ```
- **Never `@use` or `@import` the tokens file in a component's `.scss`.** Custom properties defined on `:root` are already available in every component, and importing the file into components would copy all the variables into each component's CSS.

## The tokens file

```scss
// src/styles/_tokens.scss
:root {
  /* Colors */
  --color-primary: #2563eb;
  --color-primary-contrast: #ffffff;
  --color-text: #1f2937;
  --color-text-muted: #6b7280;
  --color-surface: #ffffff;
  --color-border: #e5e7eb;
  --color-danger: #dc2626;
  --color-success: #16a34a;

  /* Spacing (4px scale) */
  --space-1: 0.25rem;
  --space-2: 0.5rem;
  --space-3: 0.75rem;
  --space-4: 1rem;
  --space-6: 1.5rem;
  --space-8: 2rem;

  /* Typography */
  --font-family-base: system-ui, sans-serif;
  --font-size-sm: 0.875rem;
  --font-size-md: 1rem;
  --font-size-lg: 1.25rem;
  --font-weight-regular: 400;
  --font-weight-bold: 600;
  --line-height-base: 1.5;

  /* Shape and depth */
  --radius-sm: 4px;
  --radius-md: 8px;
  --shadow-sm: 0 1px 2px rgb(0 0 0 / 0.08);
  --shadow-md: 0 4px 12px rgb(0 0 0 / 0.12);

  /* Layers and motion */
  --z-dropdown: 1000;
  --z-modal: 1100;
  --z-toast: 1200;
  --duration-fast: 150ms;
  --duration-normal: 250ms;
}

/* Dark theme: override only the values that change. */
[data-theme='dark'] {
  --color-text: #f3f4f6;
  --color-text-muted: #9ca3af;
  --color-surface: #111827;
  --color-border: #374151;
}
```

The values above are placeholders: use the project's design values.

## Rules

- **Name tokens by role, not by value:** `--color-danger`, not `--color-red`; `--space-4`, not `--space-16px`. Pattern: `--<category>-<name>`, in kebab-case.
- **Components use `var(--…)` for every color, spacing, font size, radius, shadow, z-index and duration.** No hex codes, `px` spacing values or magic z-indexes in component styles.
  ```scss
  // user-card.scss
  :host {
    display: block;
    padding: var(--space-4);
    border: 1px solid var(--color-border);
    border-radius: var(--radius-md);
    color: var(--color-text);
  }
  ```
- **A value that's missing goes into the tokens file first**, then the component uses it. Don't define new global tokens inside a component.
- **Component-level variables are fine for a component's own options**, as long as their defaults come from tokens:
  ```scss
  :host {
    --user-card-padding: var(--space-4);
    padding: var(--user-card-padding);
  }
  ```
- **Themes** (dark mode, brands) override token values under a selector such as `[data-theme='dark']`. Components don't change: they keep using the same variables.
- **Breakpoints can't be CSS custom properties**, because `var()` doesn't work inside media queries. Keep them as SCSS variables or mixins in `styles/_mixins.scss`, next to the tokens, and document them there.
- **UI libraries** (Angular Material, PrimeNG, …): map the library's theme variables to your tokens where the library allows it, so there is still one source of truth.
