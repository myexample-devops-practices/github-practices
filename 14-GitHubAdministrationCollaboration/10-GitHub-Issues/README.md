# GitHub Issues

## Definition

**GitHub Issues** is a built-in tracking system for bugs, feature requests, tasks, and project discussions. Issues support labels, assignees, milestones, reactions, tasklists, and automatic linking/closing via Pull Requests.

---

## Key Features

- **Labels:** Categorize issues (e.g., `bug`, `enhancement`, `good first issue`).
- **Assignees & Milestones:** Track who is working on what and group issues into target releases.
- **Closing Keywords in PRs:** Using `Closes #42`, `Fixes #42`, or `Resolves #42` in a PR description automatically closes issue `#42` when the PR merges into the default branch.

---

## Useful GitHub CLI (`gh`) Commands

```bash
# List open issues
gh issue list

# Create a new issue
gh issue create --title "Login button unresponsive" --body "Steps to reproduce..." --label bug

# View details of an issue
gh issue view 42

# Close an issue
gh issue close 42

# Reopen an issue
gh issue reopen 42
```
