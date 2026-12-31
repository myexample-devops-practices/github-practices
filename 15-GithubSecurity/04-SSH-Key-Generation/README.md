# SSH Key Generation

## Definition

**SSH Key Generation** creates a cryptographic public/private key pair on your local machine using `ssh-keygen`. **Ed25519** is the recommended algorithm because it is faster and more secure than legacy RSA keys.

---

## Common Commands

```bash
# Generate a modern Ed25519 SSH key pair (recommended)
ssh-keygen -t ed25519 -C "you@example.com"

# Generate a 4096-bit RSA key (for legacy systems that don't support Ed25519)
ssh-keygen -t rsa -b 4096 -C "you@example.com"

# Generate a key with a custom file name (useful for multiple accounts)
ssh-keygen -t ed25519 -C "work@company.com" -f ~/.ssh/id_ed25519_work

# List existing SSH keys in ~/.ssh
ls -la ~/.ssh

# Display the public key to copy into GitHub
cat ~/.ssh/id_ed25519.pub
```

---

## Important Note

- **Share only `.pub`** (the public key, e.g., `id_ed25519.pub`).
- **Never share** the private key (`id_ed25519`), and protect it with a strong passphrase.
