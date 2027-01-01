# Git Annotated Tag

## 1. What is an Annotated Tag?

An Annotated Tag is a Git object that stores additional metadata about a specific commit.

It includes:

- Tagger name
- Tagger email
- Tag creation date
- Tag message
- Target commit

Annotated tags are recommended for official software releases.

### 2. Create an Annotated Tag

```bash
# Create an annotated tag
git tag -a v1.0.0 -m "First production release"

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

### 4. Create an Annotated Tag for a Specific Commit

```bash
git tag -a v1.0.1 <commit-hash> -m "Release version 1.0.1"
```

### 5. Sign an Annotated Tag Using GPG

```bash
# Create a signed annotated tag
git tag -s v1.0.2 -m "Signed production release"

# Verify signed tag
git tag -v v1.0.2
```

### 6. Delete an Annotated Tag

```bash
# Delete local tag
git tag -d v1.0.0

# Delete remote tag
git push origin --delete v1.0.0
```

### 7. Important Points

- Annotated tags create separate Git objects.
- They contain tagger information and a timestamp.
- They support release messages.
- They support GPG signing.
- They are recommended for production releases and version management.

### 8. Verify Tags

```bash
git tag
git show v1.0.0
git cat-file -t v1.0.0
git cat-file -p v1.0.0
```