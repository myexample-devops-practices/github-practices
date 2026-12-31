# GitHub Pull Request (PR)

## Definition

A **Pull Request (PR)** is a GitHub collaboration feature that lets you propose changes from a feature branch (or fork) to be reviewed, discussed, tested via CI checks, and merged into a target branch (such as `main`).

---

## Standard Pull Request Workflow

1. **Create a branch** from `main`.
2. **Make & commit** changes locally.
3. **Push the branch** to GitHub (`git push -u origin <branch>`).
4. **Open a Pull Request** on GitHub (or via GitHub CLI `gh`).
5. **Review & CI Checks:** Address reviewer comments and push additional commits to the same branch.
6. **Merge & Clean Up:** Merge the PR (Merge commit, Squash & merge, or Rebase & merge) and delete the feature branch.

---

## Commands (Git + GitHub CLI `gh`)

```bash
# 1. Create and switch to a feature branch
git switch -c feature/add-navbar

# 2. Stage and commit changes
git add .
git commit -m "Add responsive navigation bar"

# 3. Push branch to GitHub
git push -u origin feature/add-navbar

# 4. Create a Pull Request using GitHub CLI
gh pr create --title "Add responsive navigation bar" --body "Implements navbar for mobile and desktop." --base main

# List open pull requests
gh pr list

# Check out a teammate's PR locally for testing
gh pr checkout <pr-number>

# Merge a PR using squash strategy and delete the branch
gh pr merge <pr-number> --squash --delete-branch
```
