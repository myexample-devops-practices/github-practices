# SSH Agent

## Definition

`ssh-agent` is a background daemon that securely holds your decrypted SSH private keys in memory, so you do not have to re-enter your key passphrase every time you run `git fetch`, `git pull`, or `git push`.

---

## Common Commands

### Linux / macOS (Bash/Zsh)

```bash
# Start the ssh-agent in the background
eval "$(ssh-agent -s)"

# Add your private SSH key to the agent
ssh-add ~/.ssh/id_ed25519

# macOS: store passphrase in Apple Keychain
ssh-add --apple-use-keychain ~/.ssh/id_ed25519

# List keys currently loaded in the agent
ssh-add -l

# Remove all keys from the agent
ssh-add -D
```

### Windows (PowerShell)

```powershell
# Enable and start the OpenSSH Authentication Agent service (Admin PowerShell)
Set-Service -Name ssh-agent -StartupType Automatic
Start-Service ssh-agent

# Add your private SSH key
ssh-add $env:USERPROFILE\.ssh\id_ed25519

# List loaded keys
ssh-add -l
```
