# Remove Sensitive Files from Git History

## Definition

Simply deleting a secret or file in a new commit does **not** remove it from Git—it remains accessible in older commits. **Removing Sensitive Files from Git History** rewrites the repository's commit history (using `git filter-repo` or BFG Repo-Cleaner) to completely purge the file or secret from every commit.

> **Important:** If a secret was ever pushed to GitHub, **rotate/revoke the secret immediately** first, as rewriting history does not invalidate already-exposed credentials.

---

## Method 1: `git filter-repo` (Recommended by Git)

```bash
# Install git-filter-repo (via pip or package manager)
pip install git-filter-repo

# Remove a specific file from all commits in history
git filter-repo --path secrets.env --invert-paths

# Force-push the rewritten history to all branches and tags
git push origin --force --all
git push origin --force --tags
```

---

## Method 2: BFG Repo-Cleaner

```bash
# Delete a file named secrets.env across all commits
java -jar bfg.jar --delete-files secrets.env

# Clean up and push rewritten history
git reflog expire --expire=now --all
git gc --prune=now --aggressive
git push --force --all
```

---

## Post-Cleanup Steps

1. **Rotate** all exposed API keys, passwords, and tokens.
2. Ask all collaborators to **re-clone** the repository (or reset their local branches) so old history isn't pushed back.
