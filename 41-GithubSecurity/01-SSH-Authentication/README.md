# SSH Authentication

## Definition

**SSH (Secure Shell) Authentication** lets you connect to GitHub securely without entering a username or password on every push/pull. It uses an asymmetric cryptographic key pair: a **private key** kept secret on your local machine and a **public key** uploaded to your GitHub account.

---

## Setup Workflow & Commands

```bash
# 1. Generate an SSH key pair (if you don't have one)
ssh-keygen -t ed25519 -C "you@example.com"

# 2. Start the ssh-agent and add your private key
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519

# 3. Copy the public key and add it to GitHub (Settings -> SSH and GPG keys)
cat ~/.ssh/id_ed25519.pub

# 4. Test your SSH connection to GitHub
ssh -T git@github.com
# Expected: "Hi <username>! You've successfully authenticated..."

# 5. Switch an existing HTTPS remote to SSH
git remote set-url origin git@github.com:<username>/<repo>.git
```
