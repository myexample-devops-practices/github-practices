# HTTPS Authentication

## Definition

**HTTPS Authentication** connects Git to GitHub over port 443 (TLS-encrypted), making it work reliably behind strict corporate firewalls and proxies. Because GitHub no longer accepts account passwords for Git operations, HTTPS requires a **Personal Access Token (PAT)** or **Git Credential Manager (GCM)** / **GitHub CLI (`gh`)**.

---

## Common Commands

```bash
# Clone a repository over HTTPS
git clone https://github.com/<username>/<repo>.git

# Authenticate interactively using GitHub CLI (recommended)
gh auth login
gh auth setup-git

# Switch an existing SSH remote to HTTPS
git remote set-url origin https://github.com/<username>/<repo>.git

# Verify current remote URL
git remote -v
```

---

## SSH vs HTTPS

| Feature         | HTTPS                           | SSH                              |
| --------------- | ------------------------------- | -------------------------------- |
| Port            | 443 (firewall-friendly)         | 22 (or 443 via `ssh.github.com`) |
| Credentials     | PAT / Git Credential Manager    | SSH key pair                     |
| Setup           | Very easy with `gh` or GCM      | Requires key generation & upload |
