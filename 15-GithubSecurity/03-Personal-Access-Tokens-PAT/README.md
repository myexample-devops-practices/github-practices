# Personal Access Tokens (PAT)

## Definition

A **Personal Access Token (PAT)** is a revocable, scoped credential used instead of a password when authenticating to GitHub over HTTPS or calling the GitHub REST/GraphQL APIs.

---

## Types of Personal Access Tokens

1. **Fine-grained PAT (Recommended):** Scoped to specific repositories and granular permissions (e.g., `Contents: Read and write`), with a mandatory expiration date.
2. **Classic PAT:** Broad OAuth-style scopes (e.g., `repo`, `workflow`, `admin:org`) across all repositories you can access.

---

## Usage Commands

```bash
# Clone using a PAT (prefer credential manager over embedding in URLs)
git clone https://github.com/<username>/<repo>.git
# When prompted for password, paste your PAT

# Authenticate GitHub CLI using a PAT from stdin
echo "<your-pat>" | gh auth login --with-token

# Call the GitHub API using a PAT
curl -H "Authorization: Bearer <your-pat>" https://api.github.com/user
```

---

## Security Best Practices

- Prefer **Fine-grained PATs** with the minimum required permissions.
- Set a short expiration date and rotate tokens regularly.
- Never hardcode PATs in source code, scripts, or Git remote URLs.
