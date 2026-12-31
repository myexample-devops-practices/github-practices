# GitHub Secrets and Variables

## Definition

**GitHub Secrets** and **Variables** store configuration and sensitive credentials (such as API keys, tokens, and deployment passwords) at the **Repository**, **Environment**, or **Organization** level for use in GitHub Actions workflows.

- **Secrets:** Encrypted values that are masked in workflow logs (`***`) and never exposed after creation.
- **Variables:** Plaintext configuration values (like `NODE_ENV`, `APP_REGION`) that are visible in logs and settings.

---

## Using Secrets & Variables in Workflows

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Deploy with secret and variable
        env:
          API_KEY: ${{ secrets.DEPLOY_API_KEY }}
          ENVIRONMENT: ${{ vars.APP_ENV }}
        run: echo "Deploying to $ENVIRONMENT"
```

---

## Useful GitHub CLI (`gh`) Commands

```bash
# List repository secrets (names only, values are never shown)
gh secret list

# Set a repository secret
gh secret set DEPLOY_API_KEY

# Delete a repository secret
gh secret delete DEPLOY_API_KEY

# Set and list repository variables
gh variable set APP_ENV --body "production"
gh variable list
```
