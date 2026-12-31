# Delete Remote Branches

## Definition

Deleting a remote branch removes a branch pointer from the remote repository (such as `origin` on GitHub), typically after a Pull Request has been merged or a feature is abandoned. Cleaning up stale remote-tracking references locally is done with `git fetch --prune`.

---

## Common Commands

```bash
# Delete a remote branch (modern syntax)
git push origin --delete <branch-name>

# Alternative shorthand syntax
git push origin :<branch-name>

# Delete multiple remote branches at once
git push origin --delete branch1 branch2

# Remove stale local remote-tracking references (origin/*) that no longer exist on remote
git fetch --prune
# or
git remote prune origin

# Delete the corresponding local branch too
git branch -d <branch-name>       # Safe (only if merged)
git branch -D <branch-name>       # Force delete
```

---

## Auto-Prune Configuration

Automatically prune deleted remote branches every time you `fetch` or `pull`:

```bash
git config --global fetch.prune true
```
