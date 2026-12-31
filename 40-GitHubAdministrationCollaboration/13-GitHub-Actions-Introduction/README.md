# GitHub Actions Introduction

## Definition

**GitHub Actions** is GitHub's built-in **CI/CD (Continuous Integration / Continuous Deployment)** and automation platform. It lets you define event-driven workflows in YAML files stored under `.github/workflows/` to automatically build, test, lint, and deploy code.

---

## Core Concepts

- **Workflow:** A configurable automated process defined in `.github/workflows/*.yml`.
- **Event (`on`):** A trigger such as `push`, `pull_request`, `schedule`, or `workflow_dispatch`.
- **Job:** A set of steps that execute on the same runner.
- **Step:** An individual shell command (`run`) or reusable action (`uses`).
- **Runner:** A virtual machine (`ubuntu-latest`, `windows-latest`, `macos-latest`) or self-hosted machine that executes jobs.

---

## Example `.github/workflows/ci.yml`

```yaml
name: CI Pipeline

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Run tests
        run: echo "Running tests..."
```

---

## Useful GitHub CLI (`gh`) Commands

```bash
# List workflows in the repository
gh workflow list

# Manually trigger a workflow_dispatch workflow
gh workflow run ci.yml

# List recent workflow runs
gh run list

# View logs of a specific run
gh run view <run-id> --log
```
