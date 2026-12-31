# GitHub Security

## Definition

**GitHub Security** encompasses authentication mechanisms, cryptographic commit signing, secret protection, history sanitization, and repository hardening practices to keep source code, credentials, and software supply chains secure.

---

## Topics Covered

1. [01-SSH-Authentication](./01-SSH-Authentication/README.md) — Passwordless public-key authentication with GitHub.
2. [02-HTTPS-Authentication](./02-HTTPS-Authentication/README.md) — Cloning and pushing over HTTPS using tokens or credential managers.
3. [03-Personal-Access-Tokens-PAT](./03-Personal-Access-Tokens-PAT/README.md) — Scoped tokens for Git and API authentication.
4. [04-SSH-Key-Generation](./04-SSH-Key-Generation/README.md) — Generating modern Ed25519 SSH keys.
5. [05-SSH-Agent](./05-SSH-Agent/README.md) — Caching decrypted SSH keys in memory.
6. [06-Git-Credential-Management](./06-Git-Credential-Management/README.md) — Securely storing HTTPS credentials locally.
7. [07-GPG-Commit-Signing](./07-GPG-Commit-Signing/README.md) — Signing commits with GPG keys.
8. [08-Signed-Commits-and-Tags](./08-Signed-Commits-and-Tags/README.md) — Verifying commit and tag authenticity on GitHub.
9. [09-Gitignore](./09-Gitignore/README.md) — Preventing untracked/sensitive/build files from being committed.
10. [10-Remove-Sensitive-Files-from-Git-History](./10-Remove-Sensitive-Files-from-Git-History/README.md) — Purging leaked secrets from past commits.
11. [11-Secret-Scanning](./11-Secret-Scanning/README.md) — Detecting and blocking leaked credentials with GitHub Secret Scanning & Push Protection.
12. [12-Avoid-Committing-Credentials](./12-Avoid-Committing-Credentials/README.md) — Using `.env` files, secret managers, and pre-commit hooks.
13. [13-Git-Large-File-Storage-LFS](./13-Git-Large-File-Storage-LFS/README.md) — Managing large binary files safely outside standard Git blobs.
14. [14-Repository-Security-Best-Practices](./14-Repository-Security-Best-Practices/README.md) — Comprehensive checklist for securing repositories.
