# Git Credential Management

## Definition

**Git Credential Management** securely caches or stores your HTTPS credentials (such as Personal Access Tokens or OAuth tokens) in your operating system's native credential store (Windows Credential Manager, macOS Keychain, or Linux Secret Service) so you don't have to re-enter them on every Git operation.

---

## Common Commands

```bash
# Check the currently configured credential helper
git config --global credential.helper

# Use Git Credential Manager (cross-platform, bundled with Git for Windows)
git config --global credential.helper manager

# macOS: use macOS Keychain
git config --global credential.helper osxkeychain

# Linux: cache credentials in memory for 1 hour (3600 seconds)
git config --global credential.helper "cache --timeout=3600"

# Use GitHub CLI as your Git credential helper
gh auth setup-git

# Clear/erase stored credentials for github.com
git credential reject <<EOF
protocol=https
host=github.com
EOF
```
