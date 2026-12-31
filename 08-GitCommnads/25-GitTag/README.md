# Git Tag

## Definition

A **Git Tag** is a named, immutable reference pointing to a specific commit in history—commonly used to mark release versions (e.g., `v1.0.0`, `v2.1.3`). Git supports **Lightweight Tags** (simple pointers) and **Annotated Tags** (full objects storing tagger name, date, message, and optional GPG signature).

---

## Syntax

```bash
git tag [options] [<tag-name>] [<commit>]
```

---

## Common Commands

```bash
# List all tags
git tag

# Search tags matching a pattern
git tag -l "v1.*"

# Create a lightweight tag on the current commit
git tag v1.0.0

# Create an annotated tag (recommended for releases)
git tag -a v1.0.0 -m "Release version 1.0.0"

# Tag a specific historical commit
git tag -a v0.9.0 <commit-hash> -m "Beta release"

# View details of an annotated tag
git show v1.0.0

# Push a specific tag to remote
git push origin v1.0.0

# Push all local tags to remote
git push origin --tags

# Delete a local tag
git tag -d v1.0.0

# Delete a remote tag
git push origin --delete v1.0.0
```
