# Recover Accidentally Deleted Git Branches

## 1. What is Git Reflog?

Git Reflog (Reference Logs) records updates to Git references, including changes to `HEAD` and branch references.

It helps recover accidentally deleted branches by identifying the commit where the deleted branch was previously pointing.

### 2. Create a Feature Branch

```bash
# Create and switch to a new branch
git switch -c feature-branch
```

### 3. Create a Commit

```bash
# Create a file
echo "This is my feature" > feature.txt

# Stage the file
git add feature.txt

# Commit changes
git commit -m "Added feature"
```

### 4. Delete the Branch Accidentally

```bash
# Switch to main branch
git switch main

# Force delete the feature branch
git branch -D feature-branch

# Verify branches
git branch
```

**Note:** The branch reference is deleted, but its commit may still be recoverable.

### 5. Check Git Reflog

```bash
# Display reference history
git reflog
```

Example output:

```text
abc1234 HEAD@{0}: checkout: moving from feature-branch to main
def5678 HEAD@{1}: commit: Added feature
789abcd HEAD@{2}: checkout: moving from main to feature-branch
```

Identify the commit hash associated with the deleted branch.

In this example:

```text
def5678
```

### 6. Recover the Deleted Branch

**Method 1: Recover and switch to the branch**

```bash
git switch -c feature-branch def5678
```

**Method 2: Recover without switching**

```bash
git branch feature-branch def5678
```

### 7. Verify Branch Recovery

```bash
# List branches
git branch

# Check commit history
git log --oneline

# Check current branch
git branch --show-current
```

### 8. Recover a Deleted Remote Branch

If the remote branch still exists on GitHub, fetch it and recreate the local branch:

```bash
# Fetch remote branches
git fetch origin

# Restore local branch
git switch -c feature-branch origin/feature-branch
```

If the remote branch was also deleted, but you have recovered the commit locally, push the branch again:

```bash
git push -u origin feature-branch
```

### 9. Important Git Commands

| Command | Description |
|---|---|
| `git reflog` | Display reference history |
| `git reflog show main` | Display main branch reference history |
| `git branch -D branch-name` | Force delete a local branch |
| `git switch -c branch-name commit-hash` | Recover and switch to a branch |
| `git branch branch-name commit-hash` | Recover without switching |
| `git log --oneline` | Display commit history |
| `git fetch origin` | Fetch remote references |
| `git push -u origin branch-name` | Push recovered branch to remote |

### 10. Important Points

1. Git Reflog is maintained locally.
2. Reflog entries have configurable expiration periods.
3. Deleted branches can often be recovered if their commits remain accessible.
4. Reflog does not guarantee recovery after unreachable commits are garbage-collected.
5. Recovering a local branch does not automatically restore its remote counterpart.

### 11. Interview Questions

**Q1. How do you recover an accidentally deleted Git branch?**

Use `git reflog` to identify the last commit associated with the deleted branch, then recreate it:

```bash
git switch -c feature-branch <commit-hash>
```

**Q2. Does deleting a branch delete its commits?**

Not necessarily. Deleting a branch removes its reference. The commits may remain available and recoverable through Git Reflog.

**Q3. What is the difference between Git Log and Git Reflog?**

- `git log`: Displays commit history reachable from the selected reference.
- `git reflog`: Displays the local history of reference and HEAD updates.

**Q4. Can Git Reflog recover a deleted remote branch?**

Git Reflog can help recover the commit locally if the relevant reflog entry remains available. You can then push the recovered branch to the remote repository.

---

**Remember:** `git reflog` is one of the most useful Git commands for recovering accidentally deleted branches and locating previous HEAD positions.