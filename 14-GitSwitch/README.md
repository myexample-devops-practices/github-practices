# Git Switch

## Definition

`git switch` (introduced in Git 2.23) is a dedicated, safer command for switching between branches and creating new branches. It separates branch-switching from file-restoring (`git restore`), making `git checkout` less ambiguous.

---

## Syntax

```bash
git switch [options] <branch-name>
```

---

## Common Commands

```bash
# Switch to an existing local branch
git switch <branch-name>

# Create a new branch and switch to it
git switch -c <new-branch-name>

# Create a branch from a specific commit or tag
git switch -c <new-branch-name> <commit-hash>

# Switch back to the previous branch
git switch -

# Switch to a remote branch (automatically creates a local tracking branch)
git switch <remote-branch-name>

# Force create/reset a branch and switch to it
git switch -C <branch-name>

# Detach HEAD at a specific commit
git switch --detach <commit-hash>
```
