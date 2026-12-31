# CODEOWNERS

## Definition

A **`CODEOWNERS`** file automatically assigns individuals or teams as required reviewers on Pull Requests whenever specific files or directories in the repository are modified.

---

## File Locations

GitHub checks for `CODEOWNERS` in one of these three locations (in order):
1. `.github/CODEOWNERS` *(Recommended)*
2. `CODEOWNERS` (repository root)
3. `docs/CODEOWNERS`

---

## Example `.github/CODEOWNERS`

```text
# Default owner for everything in the repo
*                       @org/core-maintainers

# Frontend files owned by frontend team
/src/frontend/          @org/frontend-team

# All JavaScript/TypeScript files
*.js                    @alice
*.ts                    @alice @bob

# Security-sensitive files and CI workflows
/.github/workflows/     @org/devops
/auth/                  @org/security-team
```

---

## Enforcement

To make CODEOWNERS reviews mandatory before merging:
1. Go to **Settings → Branches** (or **Rulesets**).
2. Enable **Require a pull request before merging**.
3. Check **Require review from Code Owners**.
