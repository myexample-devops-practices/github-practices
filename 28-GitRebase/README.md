# Git Rebase

## Definition

`git rebase` moves or reapplies a sequence of commits from one base commit onto another. Unlike `git merge`, which creates a merge commit, rebasing rewrites commit history to produce a clean, linear sequence of commits.

---

## Syntax

```bash
git rebase [options] <upstream-branch>
```

---

## Common Commands

```bash
# Reapply current feature branch commits on top of the latest main branch
git switch feature/login
git rebase main

# Interactive rebase to edit, squash, reorder, or drop the last N commits
git rebase -i HEAD~4

# Continue rebasing after resolving merge conflicts
git add .
git rebase --continue

# Skip the current conflicting commit during a rebase
git rebase --skip

# Cancel an in-progress rebase and return to the original state
git rebase --abort

# Pull remote changes using rebase instead of merge
git pull --rebase origin main
```

---

## Golden Rule of Rebasing

Never rebase commits that have already been pushed to a shared/public branch (`main`, `develop`) where other teammates are working, as rebasing rewrites commit hashes.
