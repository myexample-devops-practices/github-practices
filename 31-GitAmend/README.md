# Git Amend

## Definition

`git commit --amend` modifies the most recent commit on the current branch. It allows you to fix a typo in the commit message or add forgotten staged changes into the latest commit instead of creating a separate "fix" commit.

> **Note:** Amending replaces the previous commit with a new commit hash. Avoid amending commits that have already been pushed to a shared branch.

---

## Syntax

```bash
git commit --amend [options]
```

---

## Common Commands

```bash
# Change the last commit's message directly
git commit --amend -m "New updated commit message"

# Add forgotten files to the last commit without changing its message
git add <forgotten-file>
git commit --amend --no-edit

# Edit the last commit message in the default text editor
git commit --amend

# Update the author of the last commit
git commit --amend --author="Name <email@example.com>" --no-edit

# Safely push an amended commit on a personal feature branch
git push --force-with-lease
```
