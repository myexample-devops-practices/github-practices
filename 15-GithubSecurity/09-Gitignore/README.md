# `.gitignore`

## Definition

A **`.gitignore`** file specifies intentional patterns of untracked files and directories (such as `.env`, `node_modules/`, build outputs, IDE settings, and logs) that Git should ignore and never stage or commit.

---

## Common `.gitignore` Patterns

```gitignore
# Environment & secret files
.env
.env.local
*.pem
*.key

# Dependencies
node_modules/
venv/
__pycache__/

# Build artifacts & logs
dist/
build/
*.log

# OS & Editor files
.DS_Store
Thumbs.db
.vscode/
.idea/
```

---

## Useful Commands

```bash
# Check why a specific file is being ignored
git check-ignore -v <file-path>

# List all currently ignored files in the working directory
git status --ignored

# Untrack a file that was already committed before adding it to .gitignore
git rm --cached <file-path>
git commit -m "Stop tracking <file-path>"

# Configure a global gitignore file for personal OS/editor files
git config --global core.excludesfile ~/.gitignore_global
```
