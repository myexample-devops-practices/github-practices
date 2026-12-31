# Git Push

## Definition

`git push` uploads local repository commits, branches, or tags to a remote repository (such as GitHub) so others can access your changes.

---

## Syntax

```bash
git push [<remote> [<branch>]]
```

---

## Common Commands

```bash
# Push to the configured upstream branch
git push

# Push a specific local branch to a remote
git push origin main

# Push all local branches to the remote
git push --all origin

# Push a specific tag to the remote
git push origin v1.0.0

# Push all local tags to the remote
git push --tags

# Safely force-push after a rebase/amend (fails if remote has new commits you haven't seen)
git push --force-with-lease

# Delete a remote branch
git push origin --delete <branch-name>
```

---

## Warning on Force Push

Avoid `git push --force` on shared branches (`main`, `develop`), as it overwrites remote history. Always prefer `git push --force-with-lease` on personal feature branches when needed.
