# Git Installation

## Definition

**Git Installation** is the process of installing the Git command-line tools (and optional GUI tools) on your operating system so you can initialize, clone, track, and collaborate on repositories.

---

## Installation by Operating System

### Windows

1. **Using Winget (Recommended):**
   ```powershell
   winget install --id Git.Git -e --source winget
   ```
2. **Using Chocolatey:**
   ```powershell
   choco install git
   ```
3. **Installer:** Download from [git-scm.com/download/win](https://git-scm.com/download/win).

### macOS

1. **Using Homebrew (Recommended):**
   ```bash
   brew install git
   ```
2. **Using Xcode Command Line Tools:**
   ```bash
   xcode-select --install
   ```

### Linux (Ubuntu / Debian)

```bash
sudo apt update
sudo apt install git -y
```

### Linux (Fedora / RHEL / CentOS)

```bash
sudo dnf install git -y
```

---

## Verify Installation

```bash
# Check installed Git version
git --version

# Check where the git binary is located
which git        # macOS/Linux
where.exe git    # Windows
```

---

## Post-Installation Initial Setup

After installing Git, configure your identity so your commits are properly attributed:

```bash
# Set your global username
git config --global user.name "Your Name"

# Set your global email address
git config --global user.email "you@example.com"

# Set default branch name to main
git config --global init.defaultBranch main

# Verify configuration
git config --list
```
