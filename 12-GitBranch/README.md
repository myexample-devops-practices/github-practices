# Git Branch

## Definition

A **Branch** in Git is a lightweight, movable pointer to a specific commit. `git branch` lets you list, create, rename, and delete branches so you can develop features, fix bugs, or experiment in isolation without affecting the main codebase.

---

## Syntax

```bash
git branch [options] [branch-name]
```

---

## Common Commands

```bash
# List all local branches (current branch is marked with *)
git branch

# List all local and remote-tracking branches
git branch -a

# List only remote-tracking branches
git branch -r

# List branches with their last commit and tracking status
git branch -vv

# Create a new branch (without switching to it)
git branch <branch-name>

# Rename the current branch
git branch -m <new-branch-name>

# Rename another branch
git branch -m <old-name> <new-name>

# Delete a merged local branch (safe delete)
git branch -d <branch-name>

# Force delete an unmerged local branch
git branch -D <branch-name>

# List branches that have been merged into the current branch
git branch --merged

# List branches not yet merged into the current branch
git branch --no-merged
```
