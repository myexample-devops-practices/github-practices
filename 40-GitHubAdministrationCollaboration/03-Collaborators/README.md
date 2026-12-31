# Collaborators

## Definition

**Collaborators** are individual GitHub users invited to a personal or organization repository with explicit access permissions (such as Read, Write, or Admin). In personal repositories, collaborators get Write access by default; in organization repositories, you can assign granular roles.

---

## Adding & Managing Collaborators

1. Navigate to **Repository → Settings → Collaborators** (or **Collaborators and teams**).
2. Click **Add people** and search by GitHub username or email.
3. Select the appropriate permission role (in organization repos) and send the invitation.

---

## Useful GitHub CLI (`gh`) Commands

```bash
# List all collaborators on a repository
gh api repos/<owner>/<repo>/collaborators --jq '.[].login'

# Invite a collaborator with 'push' (Write) permission
gh api -X PUT repos/<owner>/<repo>/collaborators/<username> -f permission=push

# Remove a collaborator from a repository
gh api -X DELETE repos/<owner>/<repo>/collaborators/<username>
```
