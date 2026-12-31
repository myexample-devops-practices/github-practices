# Git Clone

## Definition

`git clone` creates a local copy of an existing remote repository, including all its files, branches, tags, and full commit history. It also automatically sets up a remote tracking connection named `origin` pointing back to the source repository.

---

## Syntax

```bash
git clone <repository-url> [target-directory]
```

---

## Common Commands & Options

```bash
# Clone a repository via HTTPS
git clone https://github.com/username/repository.git

# Clone a repository via SSH
git clone git@github.com:username/repository.git

# Clone into a specific local folder name
git clone https://github.com/username/repository.git my-project

# Clone only a specific branch
git clone -b <branch-name> --single-branch https://github.com/username/repository.git

# Shallow clone (fetch only the latest N commits to save time/space)
git clone --depth 1 https://github.com/username/repository.git

# Clone a repository along with all its submodules
git clone --recurse-submodules https://github.com/username/repository.git
```

---

## Inspecting After Cloning

```bash
# Move into the cloned directory
cd repository

# Check configured remote URL
git remote -v

# List local and remote-tracking branches
git branch -a
```
