# Git Log

## Definition

`git log` shows the chronological commit history of the current branch (or specified branches/files), including commit hashes, authors, dates, and commit messages.

---

## Syntax

```bash
git log [options] [<revision-range>] [-- <path>]
```

---

## Common Commands

```bash
# Standard commit log
git log

# Compact one-line summary per commit
git log --oneline

# Show last N commits
git log -n 5

# Visual ASCII branch graph with branch/tag labels
git log --oneline --graph --all --decorate

# Show file change statistics per commit
git log --stat

# Show full diff (patch) introduced by each commit
git log -p

# Filter commits by author
git log --author="Alice"

# Filter commits by date range
git log --since="2026-01-01" --until="2026-12-31"

# Search commit messages by keyword
git log --grep="fix"

# View history of a specific file
git log -- <file-name>
```
