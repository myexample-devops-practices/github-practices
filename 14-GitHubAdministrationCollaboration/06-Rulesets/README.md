# GitHub Rulesets

## Definition

**GitHub Rulesets** are the modern, flexible successor to classic Branch Protection Rules. They allow you to define named bundles of rules targeting multiple branches or tags (using `fnmatch` patterns), layer multiple rulesets together, test rules in **Evaluate mode** before enforcing them, and manage them at either the **Repository** or **Organization** level.

---

## Classic Branch Protection vs Rulesets

| Feature                  | Classic Branch Protection | Rulesets                         |
| ------------------------ | ------------------------- | -------------------------------- |
| Scope                    | Single repo, one pattern  | Repo or Org-wide, multiple patterns |
| Tag Protection           | Separate setting          | Unified in Rulesets              |
| Evaluate / Dry-Run Mode  | No                        | Yes (`Evaluate` mode)            |
| Bypass Lists             | Limited                   | Granular (Roles, Teams, Apps)    |
| Layering Multiple Rules  | Single matching rule wins | All matching rulesets combine    |

---

## Useful GitHub CLI (`gh`) Commands

```bash
# List all rulesets in a repository
gh api repos/<owner>/<repo>/rulesets

# List organization-level rulesets
gh api orgs/<org-name>/rulesets

# Inspect rules applied to a specific branch
gh api repos/<owner>/<repo>/rules/branches/main
```
