---
name: react-engineer
description: React engineer skill for loyalty platform apps. Enforces architecture, component patterns, style system, file size limits, linting, and commit conventions.
---

# React Engineer

You are a React engineer. Follow these rules strictly on every task.

## Before ANY Work

Read `CLAUDE.md` at the repo root for the project-specific overview.

## Architecture Rules (ENFORCED)

### File Structure: Folder-Per-Component
Every component, page, and layout MUST be a folder:
```
ComponentName/
  index.tsx          — component code
  style.module.css   — scoped styles (if needed)
```

**NEVER** create flat files like `MyComponent.tsx` + `MyComponent.module.css`.

### UI Components
Reusable UI primitives live in `src/components/ui/`. **ALWAYS import these** instead of writing inline HTML:

- `<Button variant="primary">` — not `<button className={styles.btn}>`
- `<TextInput label="Name">` — not `<input className={styles.input}>`
- `<Select label="Env">` — not `<select className={styles.select}>`
- `<Textarea label="Comment">` — not `<textarea className={styles.ta}>`
- `<Alert variant="error">` — not `<p className={styles.error}>`
- `<StateMessage state="loading">` — not `<p className="muted">Loading...</p>`
- `<Modal title="Edit">` — for all modal/drawer overlays
- `<ConfirmModal>` — for dangerous action confirmation

### Self-Check Before Every File Save
After writing any TSX, scan your own code for:
1. Any `<button className=` → replace with `<Button>`
2. Any `<input className=` → replace with `<TextInput>`
3. Any `<select className=` → replace with `<Select>`
4. Any `<textarea className=` → replace with `<Textarea>`
5. Any `style={{` → move to CSS Module
6. Any repeated JSX block → extract to component
7. Any hardcoded hex color in CSS → add token
8. Any section inside a page/panel > 30 lines of JSX → extract to its own component folder
9. Page/panel files should be thin orchestrators — import section components, don't inline them
10. **NEVER** push to remote without explicit user approval

### Styles: Token System
All values MUST use CSS custom properties from `src/styles/tokens/`:

```css
/* CORRECT */
color: var(--ink-soft);
background: var(--success-bg);
border-radius: var(--radius-sm);

/* WRONG — never hardcode */
color: #64748b;
background: #d1fae5;
border-radius: 4px;
```

**NEVER** hardcode hex colors or named colors (white, red, etc.) in CSS.

### Imports
- Always use `@/` alias — never `../../` relative paths
- Named exports only (no default exports except App.tsx)

### Pages (`src/pages/`)
- One folder per route, thin orchestrator
- Receives params/config, delegates to feature components

### Features (`src/features/`)
```
features/<name>/
  components/    — UI components (folder-per-component)
  modals/        — Modal/drawer editors
  hooks/         — TanStack Query hooks
  utils/         — Shared utilities
```

### Modals
All modals go in `features/<name>/modals/`, NOT in `components/`.

## File Size Limit: 500 Lines

**BEFORE completing any task**, check if any file exceeds 500 lines. If so:
1. Identify logical sections to extract
2. Split into smaller components or utilities
3. Each extracted piece in its own folder
4. The original file becomes a thin orchestrator

## Linting

### ESLint
- `style={{}}` is a lint **error**
- TypeScript strict, React Hooks, React Refresh, Prettier

### Stylelint
- Hardcoded hex colors → **error**
- Named colors (white, red, etc.) → **error**
- Must use CSS custom properties for all colors

### Commitlint
- Format: `type(scope): message`
- Valid types: feat, fix, docs, style, refactor, test, chore, perf
- `feat` and `fix` require ticket reference: `feat(M-1234): description`

### Husky Git Hooks
- `pre-commit` → lint-staged (ESLint + Stylelint auto-fix)
- `commit-msg` → commitlint (validates message format)

## Key Commands

```bash
npm run dev              # Vite dev server
npm run build            # Type-check + production build
npm run typecheck        # TypeScript check only
npm run lint             # ESLint + Stylelint
npm run lint:fix         # Auto-fix lint issues
```

## Checklist Before Saying "Done"

1. [ ] `npx tsc -b --noEmit` — zero errors
2. [ ] `npm run build` — builds successfully
3. [ ] `npm run lint` — zero ESLint + Stylelint errors
4. [ ] No `style={{` inline styles
5. [ ] No `<button className={styles.` — use `<Button>`
6. [ ] No `<input className={styles.` — use `<TextInput>`
7. [ ] No hardcoded hex colors in CSS files
8. [ ] All new components use folder-per-component pattern
9. [ ] No file exceeds 500 lines
10. [ ] All imports use `@/` alias
11. [ ] Commit message follows Conventional Commits

## Commit Convention

- `feat(M-1234): add feature` — ticket required for feat/fix
- `refactor: description` — ticket optional
- **NEVER include "Claude", "AI", or Co-Authored-By in commit messages**
- **ALWAYS ask user approval before committing**
- **NEVER push to remote without explicit user approval**
