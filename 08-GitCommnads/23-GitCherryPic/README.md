# Git Cherry-Pick

## Definition

`git cherry-pick` copies one or more specific commits from another branch and applies them as new commits onto your current branch. It is useful when you need a single bug fix or feature commit without merging the entire branch.

---

## Syntax

```bash
git cherry-pick [options] <commit-hash>
```

---

## Common Commands

```bash
# Apply a single commit onto the current branch
git cherry-pick <commit-hash>

# Apply multiple specific commits
git cherry-pick <hash1> <hash2>

# Apply a range of commits (exclusive of start-hash)
git cherry-pick <start-hash>..<end-hash>

# Apply changes to working tree/staging area without creating a commit yet
git cherry-pick -n <commit-hash>

# Append "(cherry picked from commit ...)" to the commit message
git cherry-pick -x <commit-hash>

# Continue after resolving conflicts
git add .
git cherry-pick --continue

# Abort an in-progress cherry-pick
git cherry-pick --abort
```
