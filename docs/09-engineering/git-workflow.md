# LifeOS — Git Workflow & Commit Conventions

## 1. Branching Strategy

LifeOS uses a structured trunk-based branching workflow. The `main` branch is the single source of truth and protected production branch.

```
                    feature/US-001-registration
                   /                           \
main ------------*-------------------------------*-------------> (Protected)
                  \                             /
                   bugfix/login-validation ----*
```

### Branch Naming Standards:
- **Feature Branches**: `feature/<US-ID>-<short-description>`
  - Example: `feature/US-001-registration`
  - Example: `feature/US-006-create-bill`
- **Bug Fix Branches**: `bugfix/<issue-id-or-short-description>`
  - Example: `bugfix/login-validation`
  - Example: `bugfix/expense-date-timezone`
- **Chores / Infrastructure**: `chore/<short-description>`
  - Example: `chore/github-actions`
  - Example: `chore/alembic-setup`
- **Documentation**: `docs/<short-description>`
  - Example: `docs/data-architecture-update`

---

## 2. Conventional Commits

All commit messages in LifeOS must adhere strictly to the **Conventional Commits** specification.

### Format:
```text
<type>(<optional scope>): <description>

[optional body]

[optional footer(s)]
```

### Types:
- **`feat`**: A new user-facing feature or API endpoint.
- **`fix`**: A bug fix.
- **`docs`**: Documentation changes only.
- **`test`**: Adding missing tests or correcting existing tests.
- **`refactor`**: Code changes that neither fix a bug nor add a feature.
- **`chore`**: Changes to build process, dependencies, or auxiliary tools.

### Approved Examples:
```text
feat: add bill creation API
fix: correct expense calculation rounding
docs: document database architecture
test: add bill service unit tests
chore: configure github actions CI pipeline
refactor(auth): extract token verification middleware
```

---

## 3. Pull Request Guidelines

1. Never commit directly to `main`.
2. All changes must be delivered via Pull Requests targeting `main`.
3. PRs must reference the related GitHub issue / User Story ID.
4. All CI checks (linting, typechecks, automated tests) must pass.
5. At least one approving code review is required prior to merge.
6. Use **Squash and Merge** or **Rebase and Merge** to maintain a linear, clean commit history.
