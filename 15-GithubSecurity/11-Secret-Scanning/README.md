# GitHub Secret Scanning

## Definition

**GitHub Secret Scanning** automatically scans repositories for known secret formats (such as AWS keys, GitHub PATs, Stripe keys, OpenAI keys, and database credentials) to prevent accidental credential leaks.

- **Partner Alerts:** Notifies the service provider when a public repo leaks a token so it can be revoked.
- **User Alerts:** Notifies repository admins and commit authors in the **Security → Secret scanning** tab.
- **Push Protection:** Actively **blocks** `git push` commands on the client side if a secret is detected in the pushed commits.

---

## Handling a Blocked Push (Push Protection)

When Push Protection blocks a push:
1. Remove the secret from your commit(s) before pushing (e.g., `git reset --soft HEAD~1` or `git commit --amend`).
2. Move the secret into an environment variable or `.env` file listed in `.gitignore`.
3. Re-commit and push again.

---

## Useful GitHub CLI (`gh`) Commands

```bash
# List secret scanning alerts for a repository
gh api repos/<owner>/<repo>/secret-scanning/alerts --jq '.[] | {number: .number, state: .state, secret_type: .secret_type}'
```
