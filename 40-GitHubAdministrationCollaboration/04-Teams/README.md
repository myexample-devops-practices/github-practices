# Teams

## Definition

**GitHub Teams** are groups of organization members that reflect your company or project structure (e.g., `frontend`, `platform-eng`, `security`). Teams simplify permission management across multiple repositories and allow mentioning entire groups in issues and PRs (e.g., `@my-org/frontend`).

---

## Key Features

- **Bulk Access Control:** Grant a team Read/Write/Maintain/Admin access to dozens of repositories at once.
- **Nested Teams:** Create parent/child team hierarchies (e.g., `engineering` → `backend`, `frontend`) that inherit permissions.
- **Code Review Assignment:** Enable automatic round-robin or load-balanced review assignment when a team is requested on a PR.
- **Team Mentions:** Notify all members using `@org-name/team-name`.

---

## Useful GitHub CLI (`gh`) Commands

```bash
# List all teams in an organization
gh api orgs/<org-name>/teams --jq '.[].slug'

# List members of a specific team
gh api orgs/<org-name>/teams/<team-slug>/members --jq '.[].login'

# Add a user to a team
gh api -X PUT orgs/<org-name>/teams/<team-slug>/memberships/<username> -f role=member
```
