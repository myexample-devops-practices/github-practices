# Git Merge

## Definition

`git merge` integrates changes from one branch into the current branch. Depending on the branch history, Git performs either a **Fast-Forward Merge** (moving the pointer forward) or a **3-Way Merge** (creating a new merge commit).

---

## Syntax

```bash
git merge [options] <branch-name>
```

---

## Common Commands

```bash
# Merge a feature branch into the current branch (e.g., main)
git switch main
git merge feature/login

# Force a merge commit even if fast-forward is possible
git merge --no-ff feature/login

# Allow only fast-forward merges (fails if branches have diverged)
git merge --ff-only feature/login

# Squash all commits from the feature branch into staged changes (requires manual commit)
git merge --squash feature/login
git commit -m "Add login feature"

# Abort an in-progress merge with conflicts
git merge --abort

# Continue merge after resolving conflicts and staging files
git add .
git merge --continue
```
