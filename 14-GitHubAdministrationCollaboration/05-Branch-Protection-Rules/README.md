# Branch Protection Rules

## Definition

**Branch Protection Rules** are repository settings that safeguard important branches (like `main` or `release/*`) from accidental deletion, force pushes, or unreviewed changes by enforcing workflow requirements before a branch can be updated.

---

## Common Protection Settings

- **Require a pull request before merging:** Prevent direct pushes to `main`.
  - Require a minimum number of approvals (e.g., 1 or 2).
  - Dismiss stale pull request approvals when new commits are pushed.
  - Require review from **Code Owners**.
- **Require status checks to pass before merging:** Ensure CI tests, linters, and builds succeed before merging.
- **Require conversation resolution before merging:** All review comments must be resolved.
- **Require signed commits:** Enforce GPG/SSH commit verification.
- **Do not allow bypassing the above settings:** Apply rules to repository administrators too.
- **Restrict force pushes and deletions:** Protect commit history from being overwritten.

---

## Useful GitHub CLI (`gh`) Commands

```bash
# View branch protection rules on main
gh api repos/<owner>/<repo>/branches/main/protection

# Check if main branch is protected
gh api repos/<owner>/<repo>/branches/main --jq '{name: .name, protected: .protected}'
```
