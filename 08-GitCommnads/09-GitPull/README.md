# Git Pull

## Definition

`git pull` fetches changes from a remote repository and immediately integrates them into your current local branch. Under the hood, `git pull` is a combination of `git fetch` followed by either `git merge` (default) or `git rebase`.

---

## Syntax

```bash
git pull [options] [<remote> [<branch>]]
```

---

## Common Commands

```bash
# Pull changes from the configured upstream branch
git pull

# Pull changes from a specific remote and branch
git pull origin main

# Pull using rebase instead of merge (keeps linear history)
git pull --rebase origin main

# Pull only if it can be fast-forwarded (prevents unexpected merge commits)
git pull --ff-only

# Set pull to use rebase by default globally
git config --global pull.rebase true
```

---

## `git fetch` vs `git pull`

| Command      | What It Does                                          |
| ------------ | ----------------------------------------------------- |
| `git fetch`  | Downloads remote changes without modifying local files |
| `git pull`   | Downloads remote changes and merges/rebases them now  |
