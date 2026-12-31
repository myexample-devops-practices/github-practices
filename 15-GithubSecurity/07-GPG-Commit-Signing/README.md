# GPG Commit Signing

## Definition

**GPG Commit Signing** uses a **GNU Privacy Guard (GPG)** cryptographic key pair to digitally sign your Git commits and tags. When you upload your GPG public key to GitHub, commits signed by your private key display a green **Verified** badge, proving the commit truly came from you.

---

## Setup & Commands

```bash
# 1. Generate a new GPG key (choose RSA 4096 or ECC)
gpg --full-generate-key

# 2. List your secret GPG keys and copy the Key ID (e.g., 3AA5C34371567BD2)
gpg --list-secret-keys --keyid-format=long

# 3. Export your GPG public key (paste output into GitHub Settings -> SSH and GPG keys)
gpg --armor --export <KEY_ID>

# 4. Tell Git which GPG key to use
git config --global user.signingkey <KEY_ID>

# 5. Enable automatic signing for all commits
git config --global commit.gpgsign true

# 6. Manually sign a single commit
git commit -S -m "Signed commit"
```

---

## Troubleshooting

If `gpg` fails to prompt for a passphrase on Linux/macOS, set `GPG_TTY`:

```bash
export GPG_TTY=$(tty)
```
