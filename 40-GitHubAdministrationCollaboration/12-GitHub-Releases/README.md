# GitHub Releases

## Definition

**GitHub Releases** package and distribute specific versions of your software based on **Git tags** (such as `v1.0.0`). Each release includes release notes, source code archives (`.zip` / `.tar.gz`), and optional compiled binaries or installer assets.

---

## Key Concepts

- **Tag Version:** Usually follows Semantic Versioning (`MAJOR.MINOR.PATCH`, e.g., `v2.1.0`).
- **Release Notes:** Auto-generated or custom changelog summarizing merged PRs and contributors.
- **Pre-release:** Marks alpha, beta, or release-candidate builds as not yet production-ready.
- **Draft Release:** Save and edit release notes privately before publishing.

---

## Useful Commands (Git + GitHub CLI `gh`)

```bash
# Create and push an annotated Git tag
git tag -a v1.0.0 -m "Release v1.0.0"
git push origin v1.0.0

# Create a GitHub Release with auto-generated notes
gh release create v1.0.0 --generate-notes

# Create a release and attach build artifacts
gh release create v1.0.0 ./dist/app.zip --title "v1.0.0" --notes "Initial stable release"

# List releases
gh release list

# Download assets from the latest release
gh release download
```
