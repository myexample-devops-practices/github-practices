# Git Commit

## Definition

`git commit` records the snapshot of changes currently in the **Staging Area** into the **Local Repository** history, creating a new commit object with a unique SHA-1 hash, author metadata, timestamp, and commit message.

---

## Syntax

```bash
git commit [options]
```

---

## Common Commands

```bash
# Commit staged changes with an inline message
git commit -m "Add user authentication"

# Open the default text editor to write a multi-line commit message
git commit

# Stage all tracked modified/deleted files and commit in one step
git commit -am "Fix typo in README"

# Add a title and detailed body using multiple -m flags
git commit -m "Add search filter" -m "Supports filtering by date and status."

# Create an empty commit (useful for triggering CI pipelines)
git commit --allow-empty -m "Trigger CI build"

# Modify the most recent commit (message or staged files)
git commit --amend -m "Updated commit message"
```

---

## Best Practices for Commit Messages

- Use the imperative mood in the subject line (e.g., `"Add feature"` rather than `"Added feature"`).
- Keep the first line under 50–72 characters.
- Make small, atomic commits focused on a single logical change.
