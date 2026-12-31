# Git Checkout

## Definition

`git checkout` is a versatile command used to switch between branches, create new branches, or restore working tree files from a specific commit or branch. (In modern Git 2.23+, `git switch` is preferred for branches and `git restore` for files.)

---

## Syntax

```bash
git checkout [options] <branch-or-commit>
git checkout [options] -- <file>
```

---

## Common Commands

```bash
# Switch to an existing branch
git checkout <branch-name>

# Create a new branch and switch to it immediately
git checkout -b <new-branch-name>

# Create a branch from a specific commit or remote branch
git checkout -b <new-branch-name> origin/main

# Switch back to the previously checked-out branch
git checkout -

# Inspect a specific commit in detached HEAD state
git checkout <commit-hash>

# Discard unstaged changes in a specific file
git checkout -- <file-name>
```

---

## Note on Detached HEAD

Checking out a commit hash directly puts the repository in a **detached HEAD** state. If you make new commits there and want to keep them, create a branch:

```bash
git checkout -b <save-branch-name>
```
