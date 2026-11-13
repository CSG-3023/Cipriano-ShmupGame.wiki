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

Branches organize related development work into separate workspaces, keeping changes grouped by feature, bug, experiment, or project milestone. Think of a branch as a folder that contains the work associated with a particular part of the project.

Use a branch type prefix followed by a short, descriptive **noun or noun phrase** identifying the specific subject of the work.

| Type | Purpose | Example |
|---|---|---|
| `feature/` | Develop a gameplay system, mechanic, capability, or other game feature | `feature/player-controller` |
| `level/` | Create or develop a game level, environment, or playable area | `level/forest-village` |
| `ui/` | Develop menus, HUDs, interfaces, or other player-facing UI | `ui/inventory-menu` |
| `audio/` | Create or integrate sound effects, music, or audio systems | `audio/footstep-system` |
| `bug/` | Address a specific bug or unexpected behavior | `bug/puzzle-reset` |
| `setup/` | Establish or configure project foundations, repositories, and development environments | `setup/unity-project` |

Small fixes or changes that are part of an existing body of work should remain on that branch rather than creating a new branch.

### Reserved and Protected Branches
The following branch names are reserved and protected. Do not make changes directly on these branches or push commits to them. All changes must be made on a separate working branch and merged into these branches through a **Pull Request**.

| Branch | Reserved For | 
|---|---|
| `main` or `master` | Stable, approved project version |
| `release` | Prepared project releases and milestones | 


## Commit Naming Convention

Commits record individual changes made to the project. Think of each commit as a saved checkpoint in the development process that documents what was changed and preserves a history of the project's progress.

Use a **past-tense action verb** followed by a short description of the change. Commit messages should clearly communicate what was added, changed, fixed, or removed.

Use the format: `verb: description`

| Verb | Purpose | Example |
|---|---|---|
| `added:` | Introduced new functionality or content | `added: player movement` |
| `fixed:` | Corrected a bug or unexpected behavior | `fixed: incorrect jump input` |
| `updated:` | Modified or improved existing functionality | `updated: player movement speed` |
| `removed:` | Deleted functionality, content, or files | `removed: unused movement script` |
| `refactored:` | Restructured code without changing behavior | `refactored: movement calculations` |
| `documented:` | Added or updated documentation | `documented: player controller settings` |
| `tested:` | Added or modified tests | `tested: ground detection` |
| `configured:` | Modified project settings or configuration | `configured: input system package` |

