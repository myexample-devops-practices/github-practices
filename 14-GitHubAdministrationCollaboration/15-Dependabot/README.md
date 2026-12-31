# Dependabot

## Definition

**Dependabot** is GitHub's automated dependency management tool. It monitors your repository's package manifests (e.g., `package.json`, `requirements.txt`, `pom.xml`, `Dockerfile`, GitHub Actions) to:
1. **Dependabot Alerts:** Notify you when a dependency has a known security vulnerability (CVE).
2. **Dependabot Security Updates:** Automatically open Pull Requests to upgrade vulnerable dependencies.
3. **Dependabot Version Updates:** Periodically open Pull Requests to keep dependencies up to date based on `.github/dependabot.yml`.

---

## Example `.github/dependabot.yml`

```yaml
version: 2
updates:
  # Keep npm dependencies updated weekly
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
    open-pull-requests-limit: 5

  # Keep GitHub Actions updated monthly
  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "monthly"
```

---

## Useful GitHub CLI (`gh`) Commands

```bash
# List Dependabot security alerts for a repository
gh api repos/<owner>/<repo>/dependabot/alerts --jq '.[] | {number: .number, state: .state, package: .dependency.package.name}'
```
