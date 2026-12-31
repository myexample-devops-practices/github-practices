# Git Log & Reflog

## Definition

`git log` displays the commit history of a repository, while `git reflog` (Reference Log) records every movement of `HEAD` and branch pointers locally—including resets, rebases, and checkouts—allowing you to recover "lost" commits.

---

## Subtopics

- [01-GitLog](./01-GitLog/README.md) — Viewing and formatting commit history.
- [02-GitRefLog](./02-GitRefLog/README.md) — Tracking `HEAD` history and recovering lost commits.

---

## Quick Reference

```bash
# View compact commit history
git log --oneline

# View commit history as a branch graph
git log --oneline --graph --all --decorate

# View local HEAD reference history
git reflog
```
