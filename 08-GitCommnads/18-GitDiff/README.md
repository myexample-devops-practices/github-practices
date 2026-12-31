
# Git Diff Command

## 1. Introduction

The `git diff` command is used to compare changes between files, commits, branches, and the Git working directory and staging area.

It helps identify:
- Added lines
- Deleted lines
- Modified lines
- Differences between commits
- Differences between branches

## 2. Basic Git Diff

```bash
git diff
```

**Purpose:** Displays changes in tracked files between the working directory and staging area.

## 3. Understanding Git Diff Output

Example:

```diff
-<h1>Hello World</h1>
+<h1>Hello Git</h1>
 <p>Welcome to Git</p>
+<p>Learning Git Diff</p>
```

**Explanation:**

- `-` Indicates a removed line.
- `+` Indicates an added line.
- No symbol indicates an unchanged line.

## 4. Important Git Diff Commands

| Command | Description |
|---|---|
| `git diff` | Shows unstaged changes |
| `git diff --staged` | Shows staged changes |
| `git diff --cached` | Same as --staged |
| `git diff HEAD` | Shows all changes since the latest commit |
| `git diff --stat` | Shows a summary of changed files |
| `git diff --name-only` | Displays modified filenames |
| `git diff --name-status` | Displays filenames with change status |
| `git diff --color-words` | Highlights word-level differences |
| `git diff --check` | Checks whitespace errors |
| `git diff filename` | Shows changes in a specific file |

## 5. Git Diff Workflow

### Step 1: Modify a File

```bash
# Modify index.html
git diff
```

Shows unstaged changes.

### Step 2: Stage Changes

```bash
git add index.html
```

### Step 3: Check Staged Changes

```bash
git diff --staged
```

Shows changes added to the staging area compared with HEAD.

### Step 4: Commit Changes

```bash
git commit -m "Updated index.html"
```

### Step 5: Verify Changes

```bash
git diff HEAD
```

No output means there are no remaining differences between the working directory and HEAD.

## 6. Compare Branches

### Compare Two Branches

```bash
git diff main dev
```

### Compare a Specific File

```bash
git diff main dev -- index.html
```

## 7. Compare Commits

### Compare Previous Commit with Latest Commit

```bash
git diff HEAD~1 HEAD
```

### Compare Specific Commits

```bash
git diff commit1 commit2
```

## 8. Git Diff vs Git Status

| Feature | git status | git diff |
|---|---|---|
| Shows modified files | Yes | Yes |
| Shows added files | Yes | Yes, if staged |
| Shows deleted files | Yes | Yes |
| Shows actual code changes | No | Yes |
| Shows line-by-line differences | No | Yes |
| Shows staging information | Yes | Through diff options |

## 9. Practical Exercise

Execute the following commands in your Git repository.

```bash
# Check repository status
git status

# Modify an existing file
git diff

# Stage changes
git add .

# Compare staged changes
git diff --staged

# Show modified filenames
git diff --name-only

# Show change summary
git diff --stat

# Commit changes
git commit -m "Git diff practice"

# Compare previous commit with latest commit
git diff HEAD~1 HEAD
```

## 10. Interview Questions

**Q1. What is the purpose of git diff?**

Git diff compares changes between files, commits, branches, and Git working states.

**Q2. Difference between git diff and git diff --staged?**

- `git diff`: Compares working directory against the staging area.
- `git diff --staged`: Compares staging area against the latest commit.

**Q3. How do you compare two branches?**

```bash
git diff main dev
```

**Q4. How do you compare two commits?**

```bash
git diff HEAD~1 HEAD
```

**Q5. How do you display only modified filenames?**

```bash
git diff --name-only
```

**Q6. How do you check whitespace errors?**

```bash
git diff --check
```

## 11. Important Notes

- `git diff` does not modify files.
- `git diff` does not stage changes.
- `git diff` does not create commits.
- Untracked files are not included in normal `git diff` output.
- Always review staged changes before committing.

---

**End of Git Diff Command Practice**