# Repository Permissions

## Definition

**Repository Permissions** define what actions a user or team can perform on a GitHub repository, following the **Principle of Least Privilege** (granting only the access required for a role).

---

## Standard Permission Levels

| Role         | Capabilities                                                                 |
| ------------ | ---------------------------------------------------------------------------- |
| **Read**     | View code, clone, open issues, and comment on PRs (for non-code contributors)|
| **Triage**   | Read + manage issues and PRs (apply labels, assignees, close) without push   |
| **Write**    | Triage + push to branches, create/merge PRs, and manage releases             |
| **Maintain** | Write + manage repo settings, topics, and branch protection (no destructive)  |
| **Admin**    | Full control: delete repo, change visibility, manage collaborators & secrets |

---

## Useful GitHub CLI (`gh`) / API Commands

```bash
# Check repository permissions for collaborators via GitHub CLI API
gh api repos/<owner>/<repo>/collaborators

# Grant a team 'push' (Write) permission on a repository
gh api -X PUT repos/<owner>/<repo>/teams/<team-slug> -f permission=push

# Grant a user 'triage' permission
gh api -X PUT repos/<owner>/<repo>/collaborators/<username> -f permission=triage
```
