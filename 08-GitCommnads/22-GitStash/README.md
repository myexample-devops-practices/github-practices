# Git Stash

## Definition

`git stash` temporarily saves uncommitted changes (both staged and unstaged) in a stack and reverts your working directory to a clean state matching `HEAD`. This lets you switch branches or pull updates without committing unfinished work.

---

## Syntax

```bash
git stash [subcommand] [options]
```

---

## Common Commands

```bash
# Save tracked modified/staged changes to a new stash
git stash

# Save stash with a descriptive message
git stash push -m "WIP: payment validation"

# Include untracked files in the stash
git stash -u

# Include untracked AND ignored files
git stash -a

# List all saved stashes
git stash list

# Apply the latest stash and keep it in the stash list
git stash apply

# Apply the latest stash and remove it from the stash list
git stash pop

# Apply a specific stash by index
git stash apply stash@{1}

# View changes inside a stash
git stash show -p stash@{0}

# Delete a specific stash
git stash drop stash@{0}

# Delete all stashes
git stash clear

# Create a new branch from a stash
git stash branch <new-branch-name> stash@{0}
```
