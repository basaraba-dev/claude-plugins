# Components

## UI Primitives (`src/components/ui/`)

Reusable components imported via `@/components/ui/<Name>`. Always use these instead of inline HTML.

| Component | Import | Purpose |
|-----------|--------|---------|
| `Button` | `@/components/ui/Button` | All clickable actions |
| `TextInput` | `@/components/ui/TextInput` | Text/number/email inputs with label |
| `Textarea` | `@/components/ui/Textarea` | Multi-line text input with label |
| `Select` | `@/components/ui/Select` | Dropdown select with label |
| `Checkbox` | `@/components/ui/Checkbox` | Labelled checkbox |
| `Alert` | `@/components/ui/Alert` | Inline feedback messages |
| `StateMessage` | `@/components/ui/StateMessage` | Loading/error/empty text |
| `Modal` | `@/components/ui/Modal` | Centred modal or right-side drawer |
| `ConfirmModal` | `@/components/ui/ConfirmModal` | Confirmation dialog with confirm/cancel |
| `Tabs` | `@/components/ui/Tabs` | Tab bar with content panels |
| `DataSection` | `@/components/ui/DataSection` | Collapsible section with title + item count |
| `Skeleton` | `@/components/ui/Skeleton` | Loading shimmer placeholder |
| `Header` | `@/components/ui/Header` | Top navigation bar with back link |
| `TagList` | `@/components/ui/TagList` | Editable tag list with add/remove |
| `Badge` | `@/components/ui/Badge` | Small status label |
| `Toast` | `@/components/ui/Toast` | Temporary notification |

### Props Reference

#### Button
```ts
variant?: 'primary' | 'ghost' | 'link' | 'danger'  // default: 'primary'
loading?: boolean
loadingText?: string
children: ReactNode
// ...extends ButtonHTMLAttributes
```

#### TextInput
```ts
label: string          // visible label (renders without wrapper if empty)
hint?: string          // helper text beside label
// ...extends InputHTMLAttributes
```

#### Textarea
```ts
label: string
hint?: string
// ...extends TextareaHTMLAttributes
```

#### Select
```ts
label?: string
children: ReactNode    // <option> elements
// ...extends SelectHTMLAttributes
```

#### Checkbox
```ts
label: string
// ...extends InputHTMLAttributes (minus type)
```

#### Alert
```ts
variant?: 'error' | 'success' | 'info'  // default: 'error'
children: ReactNode
```

#### StateMessage
```ts
state: 'loading' | 'error' | 'empty'
message: string
```

#### Modal
```ts
title: string
variant?: 'modal' | 'drawer'  // default: 'modal'
onClose: () => void
children: ReactNode
footer?: ReactNode
```

#### ConfirmModal
```ts
title: string
message: string
confirmLabel?: string   // default: 'Confirm'
cancelLabel?: string    // default: 'Cancel'
variant?: 'danger' | 'default'
onConfirm: () => void
onCancel: () => void
```

#### Tabs
```ts
tabs: { id: string; label: string; content: ReactNode }[]
defaultTab?: string
activeTab?: string          // controlled mode
onTabChange?: (tabId: string) => void
rightSlot?: ReactNode       // content to the right of tabs
```

#### DataSection
```ts
title: string
count?: number
items?: Record<string, unknown>[]
children?: ReactNode        // custom content (overrides JSON display)
defaultOpen?: boolean
```

#### Skeleton
```ts
width?: string    // default: '100%'
height?: string   // default: '1rem'
borderRadius?: string
```
Also exports `SkeletonCard` (no props).

#### Header
```ts
title?: string        // default: 'Loyalty Admin'
backLabel?: string    // e.g. 'Clients'
backTo?: string       // route path
children?: ReactNode  // right-side actions (avatar, sign-out)
```

#### TagList
```ts
label: string
items: string[]
onChange: (items: string[]) => void
placeholder?: string
required?: boolean
```

## Feature Components (`src/features/<name>/components/`)

Domain-specific components grouped by feature. Each follows the folder-per-component pattern.

```
features/<name>/
  components/    — UI components (folder-per-component)
  modals/        — Modal/drawer editors
  hooks/         — TanStack Query hooks
  utils/         — Shared utilities
```

Feature components are project-specific — see the project's own `docs/COMPONENTS.md` for the full list.

## Modals (`src/features/<name>/modals/`)

Modals live alongside their feature, not in `components/ui/`. They use the `Modal` or `ConfirmModal` primitive.

```
features/<name>/modals/
  MyEditor/
    index.tsx          — uses <Modal> or <ConfirmModal>
    style.module.css
```

## Adding a New Component

1. Create a folder: `src/components/ui/MyComponent/`
2. Add `index.tsx` (named export) and `style.module.css`
3. Use design tokens in CSS — never hardcode colours or pixel values
4. Export from the folder (named export, no default)
5. Update the project's `docs/COMPONENTS.md` with the new component
