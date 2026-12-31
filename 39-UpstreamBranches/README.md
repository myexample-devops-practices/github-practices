# Upstream Branches & Remotes

## Definition

In Git, **upstream** has two related meanings:
1. **Upstream Branch:** The remote branch that your local branch is linked to (e.g., `origin/main` is the upstream of local `main`).
2. **Upstream Remote:** In a **fork workflow**, `origin` points to your personal fork on GitHub, while `upstream` is the conventional remote name pointing to the original source repository you forked from.

---

## Common Commands

### 1. Upstream Branch (Tracking)

```bash
# Set upstream branch for current branch
git push -u origin <branch-name>
# or
git branch --set-upstream-to=origin/<branch-name>

# Check upstream branch
git rev-parse --abbrev-ref --symbolic-full-name @{u}
```

### 2. Upstream Remote (Fork Syncing Workflow)

```bash
# Add the original repository as 'upstream'
git remote add upstream https://github.com/original-owner/repo.git

# Verify remotes (origin + upstream)
git remote -v

# Fetch latest changes from upstream
git fetch upstream

# Merge or rebase upstream/main into your local main
git switch main
git merge upstream/main

# Push updated main to your fork (origin)
git push origin main
```
