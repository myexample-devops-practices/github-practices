# Git Status

## Definition

`git status` displays the current state of the **Working Directory** and the **Staging Area**. It shows which branch you are on, whether your branch is ahead/behind its upstream remote, which changes are staged for commit, which are modified but unstaged, and which files are untracked.

---

## Syntax

```bash
git status [options]
```

---

## Common Commands & Options

```bash
# Standard detailed status output
git status

# Compact, short-format output
git status -s
git status --short

# Show branch and tracking info along with short status
git status -sb

# Include ignored files in the output
git status --ignored

# Hide untracked files from the output
git status -uno
```

---

## Short Status (`git status -s`) Codes

| Symbol | Meaning                        |
| ------ | ------------------------------ |
| `??`   | Untracked file                 |
| `A `   | Newly added (staged)           |
| `M `   | Modified and staged            |
| ` M`   | Modified in working tree only  |
| `MM`   | Modified, staged, then edited again |
| `D `   | Deleted and staged             |
| `R `   | Renamed                        |
