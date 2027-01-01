# Git Lightweight Tag

## 1. What is a Lightweight Tag?

A Lightweight Tag is a simple reference (pointer) to a specific Git commit.

It does not create a separate tag object and does not store additional metadata such as tagger information, date, or a tag message.

### 2. Create a Lightweight Tag

```bash
# Create a lightweight tag
git tag v1.0.0

# List all tags
git tag

# View tag information
git show v1.0.0
```

### 3. Push Tags to Remote Repository

```bash
# Push a specific tag
git push origin v1.0.0

# Push all tags
git push origin --tags
```

### 4. Delete a Lightweight Tag

```bash
# Delete local tag
git tag -d v1.0.0

# Delete remote tag
git push origin --delete v1.0.0
```

### 5. Create a Tag for a Specific Commit

```bash
git tag v1.0.1 <commit-hash>
```

### 6. Important Points

- Lightweight tags are simple pointers to commits.
- They do not contain tag messages.
- They do not store tagger metadata.
- They are useful for temporary bookmarks and internal references.

### 7. Verify Tags

```bash
git tag
git show v1.0.0
git ls-remote --tags origin
```