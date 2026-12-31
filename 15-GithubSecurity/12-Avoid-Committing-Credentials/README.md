# Avoid Committing Credentials

## Definition

**Avoiding Committing Credentials** is the practice of keeping passwords, API keys, private keys, and tokens completely out of version control by using environment variables, ignored `.env` files, secret managers, and pre-commit checks.

---

## Best Practices

1. **Use `.env` + `.gitignore`:** Store local secrets in `.env` and add `.env` to `.gitignore`. Commit only a `.env.example` template with placeholder values.
2. **Use Environment Variables & Secret Managers:** Inject secrets at runtime via GitHub Actions Secrets, Azure Key Vault, AWS Secrets Manager, or HashiCorp Vault.
3. **Review Before Committing:** Run `git diff --staged` before every commit.
4. **Use Pre-Commit Hooks:** Run local secret scanners like `gitleaks` or `detect-secrets` before commits are created.
5. **Enable GitHub Push Protection:** Block accidental pushes containing secrets at the remote level.

---

## Useful Commands

```bash
# Review staged changes before committing
git diff --staged

# Run gitleaks locally to scan for secrets before pushing
gitleaks detect --source . -v

# Scan only uncommitted/staged changes
gitleaks protect --staged -v
```
