# Signed Commits and Tags

## Definition

**Signed Commits and Tags** use cryptographic signatures (via **GPG**, **SSH**, or **S/MIME**) to prove the identity of the commit or tag author and guarantee that the commit or release tag has not been tampered with.

---

## Signing with SSH Keys (Git 2.34+)

In addition to GPG, modern Git lets you sign commits and tags using your existing SSH key:

```bash
# Configure Git to use SSH for commit signing
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub

# Enable automatic signing for commits and tags
git config --global commit.gpgsign true
git config --global tag.gpgsign true
```

*(Remember to add the SSH key on GitHub as a **Signing Key** under Settings → SSH and GPG keys.)*

---

## Signing & Verifying Commands

```bash
# Create a signed commit
git commit -S -m "Add verified feature"

# Create a signed annotated tag
git tag -s v1.0.0 -m "Signed release v1.0.0"

# Verify commit signatures in git log
git log --show-signature

# Verify a signed tag
git tag -v v1.0.0
```
