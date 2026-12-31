# Repository Security Best Practices

## Definition

**Repository Security Best Practices** are the essential configurations and workflows used to protect source code, enforce accountability, prevent credential leaks, and secure software dependencies on GitHub.

---

## Security Checklist

1. **Authentication & Identity:**
   - Enable **Two-Factor Authentication (2FA)** for all contributors.
   - Use **Ed25519 SSH keys** or **Fine-grained PATs** with short expirations.
   - Require **Signed Commits** (GPG or SSH).
2. **Branch & Merge Governance:**
   - Protect `main` with **Rulesets** or **Branch Protection Rules**.
   - Require **Pull Request reviews** and **CODEOWNERS** approval.
   - Require passing **CI status checks** before merging.
3. **Secret & File Hygiene:**
   - Maintain a strict `.gitignore` for `.env`, keys, and build artifacts.
   - Enable **GitHub Secret Scanning** and **Push Protection**.
4. **Dependency & Code Security:**
   - Enable **Dependabot alerts** and **Dependabot security updates**.
   - Enable **CodeQL / Code Scanning** for static analysis (SAST).
   - Add a `SECURITY.md` file explaining how to report vulnerabilities privately.
5. **Least Privilege:**
   - Grant collaborators and teams the minimum required repository role (`Read`, `Triage`, `Write`, `Maintain`, `Admin`).

---

## Useful Audit Commands

```bash
# Check local Git signing and credential config
git config --list --show-origin

# Verify SSH authentication
ssh -T git@github.com

# Check GitHub CLI authentication status and token scopes
gh auth status
```
