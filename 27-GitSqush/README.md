# Git Squash

## Definition

**Squashing** combines multiple commits into a single, clean commit. Git does not have a standalone `git squash` command; instead, you squash commits using `git merge --squash` or **Interactive Rebase** (`git rebase -i`). This keeps the main branch history concise and readable.

---

## Methods to Squash Commits

### Method 1: Interactive Rebase (`git rebase -i`)

```bash
# Squash the last 3 commits
git rebase -i HEAD~3
```

In the editor that opens, keep `pick` on the first commit and change `pick` to `squash` (or `s`)—or `fixup` (`f`) to discard the extra commit messages—on the subsequent commits:

```text
pick a1b2c3d Add login form
squash d4e5f6g Fix CSS alignment
squash g7h8i9j Fix typo in label
```

Save and close the editor, then write the combined commit message.

### Method 2: Merge Squash (`git merge --squash`)

```bash
# Switch to target branch
git switch main

# Combine all commits from feature branch into staged changes
git merge --squash feature/login

# Create a single commit
git commit -m "Implement login feature"
```

### Method 3: Soft Reset

```bash
# Move HEAD back 3 commits while keeping all changes staged
git reset --soft HEAD~3
git commit -m "Combined feature commit"
```
