# GitHub Organization

## Definition

A **GitHub Organization** is a shared account where teams, companies, and open-source communities collaborate across multiple repositories under centralized ownership, billing, security policies, and role-based access control.

---

## Key Features

- **Centralized Ownership:** Repositories belong to the organization rather than an individual user.
- **Teams & Permissions:** Group members into hierarchical teams (e.g., `@org/backend`, `@org/devops`).
- **Security & Governance:** Enforce 2FA, SAML SSO, organization-wide rulesets, and audit logs.
- **Organization Secrets & Runners:** Share CI/CD secrets and self-hosted runners across repositories.

---

## Organization Roles

| Role             | Capabilities                                                        |
| ---------------- | ------------------------------------------------------------------- |
| **Owner**        | Full administrative access to billing, members, settings, and repos |
| **Member**       | Default role; access depends on base permissions and team membership|
| **Moderator**    | Manage comments, block abusive users, and moderate discussions      |
| **Billing Manager** | Manage billing settings without access to code                   |
| **Security Manager** | View security alerts and manage security settings across repos   |

---

## Useful GitHub CLI (`gh`) Commands

```bash
# List organizations you belong to
gh org list

# List repositories in an organization
gh repo list <org-name>

# Create a new repository inside an organization
gh repo create <org-name>/<repo-name> --private
```
