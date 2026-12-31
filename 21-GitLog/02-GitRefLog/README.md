# Git Reflog

## Definition

`git reflog` (Reference Log) records a local, chronological log of every update to `HEAD` and branch tips—even operations that rewrite or remove commits from `git log`, such as `git reset --hard`, `git rebase`, or `git commit --amend`. It is the primary safety net for recovering lost work in Git.

---

## Syntax

```bash
git reflog [show | expire | delete] [ref]
```

---

## Common Commands

```bash
# Show the reflog for HEAD
git reflog

# Show reflog with timestamps
git reflog --date=iso

# Show reflog for a specific branch
git reflog show <branch-name>

# Inspect a previous state from reflog
git show HEAD@{2}

# Recover a lost commit after an accidental git reset --hard
git reset --hard HEAD@{1}

# Or create a new branch at a recovered reflog entry
git switch -c recovered-work HEAD@{2}
```

---

## Important Notes

- Reflog entries are **local only** (never pushed to remotes).
- By default, unreachable reflog entries expire after **30 days** (90 days for reachable entries).
