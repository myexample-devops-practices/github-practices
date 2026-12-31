# Git Push `-u` (`--set-upstream`)

## Definition

`git push -u` (short for `--set-upstream`) pushes a local branch to a remote repository **and** links the local branch to the remote branch as its upstream tracking branch. Once configured, future `git push`, `git pull`, and `git status` commands work without specifying the remote or branch name.

---

## Syntax

```bash
git push -u <remote> <branch-name>
```

---

## Common Commands

```bash
# Push a new local branch and set upstream tracking to origin
git push -u origin feature/login

# Push the currently checked-out branch and set upstream automatically
git push -u origin HEAD

# Verify tracking relationship after pushing
git branch -vv

# Subsequent pushes/pulls on this branch no longer need arguments
git push
git pull
```

---

## Auto-Setup Upstream (Git 2.37+)

You can configure Git to automatically set upstream tracking on the first push of any new branch:

```bash
git config --global push.autoSetupRemote true
```
