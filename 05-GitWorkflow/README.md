# Git Workflow

## Definition

The **Git Workflow** describes the lifecycle of files as they move between the **Working Directory**, the **Staging Area (Index)**, the **Local Repository**, and the **Remote Repository**.

---

## The Four Areas of Git

1. **Working Directory:** The local folder on your disk where you create, edit, and delete files.
2. **Staging Area (Index):** A snapshot preparation area where you group changes before committing them.
3. **Local Repository (`.git`):** Stores all committed snapshots, branches, and history locally.
4. **Remote Repository:** A hosted copy of the repository (e.g., on GitHub) used for backup and team collaboration.

```text
Working Directory  --(git add)-->  Staging Area  --(git commit)-->  Local Repo  --(git push)-->  Remote Repo
       ^                                                                                              |
       |-----------------------------(git pull / git fetch + git merge)-------------------------------|
```

---

## Standard Daily Workflow Commands

```bash
# 1. Check current file status
git status

# 2. Stage modified or new files
git add <file-name>
git add .

# 3. Commit staged changes to the local repository
git commit -m "Describe the change clearly"

# 4. Fetch and integrate latest remote changes
git pull origin main

# 5. Push local commits to the remote repository
git push origin main
```

---

## Feature Branch Workflow

```bash
# Create and switch to a new feature branch
git switch -c feature/login

# Make changes, stage, and commit
git add .
git commit -m "Add login validation"

# Push the feature branch and set upstream tracking
git push -u origin feature/login
```
