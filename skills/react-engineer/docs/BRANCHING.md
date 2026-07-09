# Branching & Workflow

## Branch Naming

```
feature/M-<ticket>-<short-description>
fix/M-<ticket>-<short-description>
chore/<description>
refactor/<description>
```

Examples:
```
feature/M-4500-bonus-product-editor
fix/M-4600-brand-delete-error
chore/update-msal
refactor/split-campaign-app
```

## Commit Convention

Follow [Conventional Commits](https://www.conventionalcommits.org/):

- `feat(M-1234): add bonus product editor` — ticket required for `feat`/`fix`
- `fix(M-1234): handle empty brand list` — ticket required
- `chore: update dependencies` — ticket optional
- `refactor: split campaign-app into modules` — ticket optional
- `docs: add architecture guide` — ticket optional

## Workflow

1. Create branch from `main`: `git checkout -b feature/M-1234-my-feature`
2. Make changes
3. Verify: `npm run validate && npm run build`
4. Commit following the convention
5. Push and create PR

## Verification

```bash
npm run validate    # HTML/CSS/JS syntax check
npm run build       # Production build to dist/
```
