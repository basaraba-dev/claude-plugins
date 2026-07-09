# Commit Message Convention

This project follows the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) specification to ensure consistency, traceability, and automated changelog/version management.

## Allowed Formats

Each commit message **must** start with one of the following types:

1. **Standard Conventional Commit Types**:
   - Format: `type(scope): message`
   - Examples:
     ```
     feat(M-2970): add start screen with transitions
     fix(M-3201): prevent crash on login timeout
     docs(readme): update contributing guide
     chore(release): 0.1.0
     ```

2. **Ticket reference (mandatory for `feat` and `fix`)**:
   - Format: `type(M-1234): message`
   - Example:
     ```
     feat(M-2970): add start screen for minigames
     fix(M-3201): fix UI glitch on login screen
     ```
   - The scope (`M-1234`) will be post-processed into a Jira link.

3. **Merge commits** *(generated automatically by Git)*:
   - Format starts with: `Merge ...`
   - Example:
     ```
     Merge branch 'feature/xyz' into main
     Merge pull request #42 from feature/refactor
     ```

## Standard Commit Types & Sections in Changelog

| Type      | Purpose                                       | Changelog Section      |
|-----------|-----------------------------------------------|------------------------|
| `feat`    | New feature or functionality                  | Features               |
| `fix`     | Bug fix                                       | Bug Fixes              |
| `docs`    | Documentation-only changes                    | Documentation          |
| `style`   | Non-functional changes (formatting, etc)      | Styles                 |
| `refactor`| Code restructuring (not feature or fix)       | Refactoring            |
| `test`    | Adding or fixing tests                        | Tests                  |
| `chore`   | Maintenance tasks (build, deps, release...)   | Maintenance            |
| `perf`    | Performance improvements                      | Performance            |

> For `feat` commits, the use of a ticket reference (e.g. `M-1234`) is **mandatory**.
> For `fix` commits we prefer to use a ticket reference too.
> For all other types, it is **optional**.

## Not Allowed

- Messages without a valid prefix/type:
  ```
  Fixed bug in timer
  Update CI
  ```
- Missing colon separator:
  ```
  feat Add login modal
  M-1234 Fixed game start
  ```
- `feat` commits without a ticket reference:
  ```
  feat: add login screen
  ```

## Example Commits

```
feat(M-3201): add dynamic prize component
fix(M-3288): reset game state on reload
docs(readme): add installation instructions
refactor: extract Modal UI component
chore(release): 0.2.0
Merge pull request #12 from refactor/buttons
```
