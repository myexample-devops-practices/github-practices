# Tracking Branches

## Definition

A **Tracking Branch** is a local branch that has a direct relationship with a **remote-tracking branch** (e.g., `main` tracking `origin/main`). This relationship enables `git status` to report how many commits ahead/behind you are, and allows `git pull` and `git push` to work without specifying remote or branch arguments.

---

## Common Commands

```bash
# View all local branches and their tracked remote branches
git branch -vv

# Check out a remote branch and automatically create a local tracking branch
git switch <branch-name>
# or explicitly:
git switch -c <local-branch> --track origin/<remote-branch>

# Set an existing local branch to track a remote branch
git branch -u origin/<branch-name>

# Push a new local branch and set tracking in one command
git push -u origin <branch-name>

# Remove tracking relationship from the current branch
git branch --unset-upstream
```
