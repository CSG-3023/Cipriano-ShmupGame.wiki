# Version Control Workflow

This project uses **Git and GitHub** to manage version control and collaboration.

The standard workflow is:

```text
Update → Develop → Commit → Push → Review → Merge
```

## Development Workflow

### 1. Start the Session

Begin each development session by updating your local project with the latest changes from `main`.

```bash
git checkout main
git pull origin main
git checkout your-branch
git merge main
```

Then continue development on your current branch.

#

### 2. Develop & Commit

Work on your current branch and commit changes regularly.

As a general guideline, **commit at least once per hour** or whenever a meaningful change is completed.

Use the [Commit Naming Convention](#commit-naming-convention) for commit messages.

#

### 3. End the Session

Before ending the session, push your current branch to GitHub.

```bash
git push origin your-branch
```

> [!IMPORTANT]
> Always push to your **current development branch**. Do not push directly to `main`.

#

### 4. Create a Pull Request

When the body of work is complete, create a **Pull Request** from your development branch into `main`.

The Pull Request should be:

1. **Reviewed**
2. **Updated** if changes are requested
3. **Approved**
4. **Merged** into `main`

Once merged, the completed work becomes part of the main project.

---

## Branch Guidelines

Branches organize larger **bodies of work**. Use a branch type followed by a short, descriptive name.

| Type | Purpose | Example |
|---|---|---|
| `feat/` | New feature or system | `feat/player-controller` |
| `fix/` | Significant fix requiring its own branch | `fix/puzzle-reset` |
| `refactor/` | Significant restructuring | `refactor/project-structure` |
| `test/` | Experimental or isolated testing | `test/new-input-system` |
| `release/` | Release or milestone preparation | `release/prototype-rapid` |

Small fixes or changes that are part of an existing body of work should remain on that branch rather than creating a new branch.

## Commit Naming Convention

Commits document **individual changes** within a branch.

Each commit message should follow this format: `type: description.`

| Type | Purpose | Example |
|---|---|---|
| `feat:` | Add a feature or capability | `feat: add player movement` |
| `fix:` | Correct a bug or behavior | `fix: correct jump input` |
| `refactor:` | Restructure code without changing behavior | `refactor: simplify movement calculation` |
| `docs:` | Add or update documentation | `docs: add asset list` |
| `test:` | Add or modify tests | `test: add movement tests` |
| `chore:` | Project maintenance or configuration | `chore: update Unity package` |
