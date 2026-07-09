# Architecture

## Tech Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| UI framework | React | 19 |
| Language | TypeScript | 6 |
| Bundler | Vite | 8 |
| Server state | TanStack Query | 5 |
| HTTP client | ky | 2 |
| Validation | Zod | 4 |
| Routing | React Router DOM | 7 |
| Styles | CSS Modules + PostCSS custom media | -- |

## Directory Structure

```
src/
  app/App.tsx                    — Router with nested layouts
  layouts/
    PrivateLayout/               — Auth guard, header
    PublicLayout/                 — No auth required
  pages/
    <PageName>/                  — One folder per route, thin orchestrator
  features/
    <feature-name>/
      components/                — Domain-specific UI (folder-per-component)
      modals/                    — Modal/drawer editors
      hooks/                     — TanStack Query hooks
      utils/                     — Feature-scoped utilities
  components/ui/                 — Reusable primitives (see COMPONENTS.md)
  api/
    client.ts                    — ky instance with auth token
    <domain>.ts                  — Zod schemas + fetchers per domain
  styles/
    tokens/                      — Design tokens (see STYLES.md)
    reset.css                    — CSS reset
    base.css                     — Base element styles
```

## Routing

React Router DOM 7 with nested layouts. Authenticated routes sit inside a layout with auth guard.

URL-driven tabs: `/resource/:slug/:tab` pattern for tab selection without state.

## API Layer

All backend communication goes through a shared ky instance (`src/api/client.ts`).

- `apiFor(baseUrl)` creates a ky instance per base URL (cached)
- `beforeRequest` hook acquires auth token and sets the `Authorization` header
- `afterResponse` hook extracts error messages from JSON responses
- Domain fetchers use Zod for response validation

## State Management

| Kind | Tool | Location |
|------|------|----------|
| Server state | TanStack Query 5 | `features/*/hooks/` — query keys, fetchers, mutations |
| Local UI state | `useState` | Component-level only |
| URL state | React Router DOM | Route params and search params drive tab selection |

## Key Patterns

1. **Folder-per-component** — every component, page, layout, and modal is a folder with `index.tsx` + `style.module.css`
2. **Feature modules** — domain logic grouped under `features/<name>/` with components, hooks, and modals
3. **Thin pages** — pages are orchestrators that compose feature components; no business logic
4. **UI primitives** — all common UI elements come from `components/ui/`; inline HTML for buttons/inputs/selects is banned
5. **Token-based styles** — CSS Modules with design tokens; hardcoded colours and inline styles are lint errors
6. **Named exports only** — no default exports (except `App.tsx`)
7. **`@/` import alias** — relative `../../` paths are not used
