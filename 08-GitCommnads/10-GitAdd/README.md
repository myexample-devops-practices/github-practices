# Git Add

## Definition

`git add` moves changes from the **Working Directory** to the **Staging Area (Index)**, preparing them to be included in the next commit. It tracks new files, modified files, and deletions.

---

## Syntax

```bash
git add [options] <pathspec>
```

---

## Common Commands

```bash
# Stage a single file
git add <file-name>

# Stage multiple specific files
git add file1.txt file2.js

# Stage all changes (new, modified, deleted) in the current directory and subdirectories
git add .

# Stage all changes across the entire repository
git add -A
git add --all

# Stage only modified and deleted files (ignore untracked new files)
git add -u

# Interactively choose specific hunks/chunks of a file to stage
git add -p <file-name>

# Preview what would be staged without actually staging
git add -n .
```
