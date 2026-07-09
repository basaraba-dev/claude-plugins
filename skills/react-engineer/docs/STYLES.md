# CSS & Styles Guide

## CSS Architecture

### Layer Order

Layer order must be declared once and imported before any other styles:

```css
@layer reset, base, typography, utilities, components, layout, pages, overrides;
```

Layers declared later have higher priority. Import order must not be relied upon to resolve conflicts.

### Layer Responsibilities

| Layer | Purpose | Rules |
|-------|---------|-------|
| `reset` | Normalize browser inconsistencies | Only element selectors, no classes |
| `base` | Design tokens, `@font-face`, global HTML styles | No component classes, no page logic |
| `typography` | Typography utility classes (`.t-h1`, `.t-body`) | Only classes, context-independent |
| `utilities` | Atomic helpers (`.u-hidden`, `.u-flex`, `.u-mt-lg`) | One class = one responsibility, no nesting |
| `components` | UI component styling + variants | No page selectors inside components |
| `layout` | App shell, header/footer, grid systems | Stronger than components, weaker than pages |
| `pages` | Page-level composition + context overrides | Configure components via CSS vars, don't redefine |
| `overrides` | Temporary fixes, third-party integrations | Strongest layer, use consciously |

## Token System

All design values use CSS custom properties. **Never hardcode colors, spacing, or typography.**

### Colors
```css
var(--primary)              /* primary action */
var(--primary-bg)           /* primary tint background */
var(--success-bg)           /* success background */
var(--success-text)         /* success text */
var(--warning-bg)           /* warning background */
var(--warning-text)         /* warning text */
var(--danger)               /* error/danger */
var(--ink)                  /* primary text */
var(--ink-soft)             /* secondary text */
var(--ink-faint)            /* muted text */
var(--surface)              /* card/panel background */
var(--bg)                   /* page background */
var(--border)               /* borders */
```

### Spacing
```css
var(--spacing-xs)           /* 4px */
var(--spacing-sm)           /* 8px */
var(--spacing-md)           /* 16px */
var(--spacing-lg)           /* 24px */
var(--spacing-xl)           /* 32px */
var(--spacing-2xl)          /* 48px */
```

### Typography
```css
var(--font-xs)              /* extra small */
var(--font-sm)              /* small text */
var(--font-base)            /* body text */
var(--font-lg)              /* large text */
var(--font-xl)              /* heading */
var(--font-2xl)             /* large heading */
var(--font-mono)            /* monospace */
```

### Shape
```css
var(--radius-sm)            /* small radius */
var(--radius-md)            /* medium radius */
var(--radius-lg)            /* large radius */
var(--radius-pill)          /* pill shape */
var(--shadow-sm)            /* subtle shadow */
var(--shadow-md)            /* card shadow */
var(--shadow-lg)            /* modal shadow */
var(--focus-ring)           /* focus outline */
```

## CSS Modules

All component styles use CSS Modules (`style.module.css`). Global styles are only in `src/styles/`.

```css
/* CORRECT — in style.module.css */
.card { background: var(--surface); }

/* WRONG — never in component files */
background: #ffffff;
color: white;
border-radius: 4px;
```

## Naming Convention (BEM-like for global CSS)

For global CSS (non-modules), follow BEM-like naming:

- `.button` — root component (block)
- `.button--primary` — modifier
- `.button__text` — internal element

For CSS Modules, use camelCase class names:
- `.cardHeader`, `.envBadge`, `.sortable`

## Component Theming Strategy

Shared UI components:
- Must not contain brand-specific colors
- Must rely entirely on CSS variables
- Must be theme-configurable from the project level

```css
/* Component — theme-agnostic */
.button { background: var(--button-bg); color: var(--button-text); }

/* Project-level theme */
:root { --button-bg: var(--primary); --button-text: var(--surface); }
```

Pages configure components via CSS variables — they do not redefine styles.

## Component States

States can be expressed via:
- Modifier classes: `.button--disabled`
- `data-*` attributes: `.button[data-state="loading"]`
- ARIA attributes: `.button[aria-disabled="true"]`

Guideline:
- Visual variants → modifiers
- UI logic states → `data-*` or ARIA attributes

## Logical Properties

Prefer modern logical properties over physical properties:

```css
/* Prefer */
inline-size: 100%;
padding-block-start: 16px;
margin-inline-end: 8px;

/* Avoid when possible */
width: 100%;
padding-top: 16px;
margin-right: 8px;
```

Logical properties are writing-mode aware and improve internationalization (LTR/RTL).

## Specificity Policy

- Minimize specificity always
- Use `:where()` for zero-specificity grouping
- Use `:is()` for selector grouping (mindful of specificity)
- Use `:has()` only when justified

## Forbidden Practices

- No `!important` (except rare third-party fixes in `@layer overrides`)
- No specificity escalation to fix cascade conflicts
- No deep nesting
- No DOM-dependent selectors inside components
- No hardcoded hex colors or named colors in CSS
- No inline `style={{}}` in JSX — use CSS module classes
- No `<style>` tags in HTML

## Core Principles

1. Layers control priority — not import order
2. Variants preferred over page overrides
3. Pages configure components; they do not redefine them
4. No specificity wars
5. No DOM-coupled styling
6. Predictability over cleverness
7. All values from tokens — never hardcode
