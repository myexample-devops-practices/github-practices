# GitHub CLI (gh)

## Introduction

**GitHub CLI (`gh`)** is an official command-line tool that allows developers to interact with GitHub directly from their terminal.

It allows you to manage repositories, pull requests, issues, GitHub Actions, releases, and other GitHub resources without opening the GitHub website.

## 1. Installation

### Windows

```powershell
winget install --id GitHub.cli
```

### Ubuntu / Debian Linux

**Step 1: Install dependencies**

```bash
sudo apt update
sudo apt install -y curl
```

**Step 2: Add GitHub CLI GPG key**

```bash
sudo mkdir -p -m 755 /etc/apt/keyrings

curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | \
sudo tee /etc/apt/keyrings/githubcli-archive-keyring.gpg > /dev/null

sudo chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg
```

**Step 3: Add GitHub CLI repository**

```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | \
sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null
```

**Step 4: Install GitHub CLI**

```bash
sudo apt update
sudo apt install -y gh
```

### Fedora / RHEL / CentOS

```bash
sudo dnf install gh
```

### Arch Linux

```bash
sudo pacman -S github-cli
```

### Verify Installation

```bash
gh --version
```

Official website: [https://cli.github.com/](https://cli.github.com/)

## 2. Authentication

Authenticate your GitHub account:

```bash
gh auth login
```

Check authentication status:

```bash
gh auth status
```

Log out:

```bash
gh auth logout
```

## 3. Repository Management

GitHub CLI allows you to manage repositories belonging to your personal GitHub account as well as repositories belonging to GitHub organizations.

### 3.1 List Personal Repositories

```bash
gh repo list
```

List up to 100 repositories:

```bash
gh repo list --limit 100
```

### 3.2 List Organization Repositories

```bash
gh repo list ORGANIZATION_NAME
```

Example:

```bash
gh repo list microsoft
```

List up to 100 organization repositories:

```bash
gh repo list microsoft --limit 100
```

### 3.3 Filter Repositories by Visibility

**List public repositories:**

```bash
gh repo list microsoft --visibility public
```

**List private repositories:**

```bash
gh repo list microsoft --visibility private
```

**List internal repositories:**

```bash
gh repo list microsoft --visibility internal
```

### 3.4 Check Organizations You Belong To

```bash
gh api user/orgs --jq '.[].login'
```

This displays organization names associated with your authenticated GitHub account.

### 3.5 Get Organization Details

```bash
gh api orgs/ORGANIZATION_NAME
```

Example:

```bash
gh api orgs/microsoft
```

### 3.6 Create a Repository

**Create a public repository:**

```bash
gh repo create terraform-practices --public
```

**Create a private repository:**

```bash
gh repo create terraform-practices --private
```

**Create a repository inside an organization:**

```bash
gh repo create ORGANIZATION_NAME/terraform-practices --private
```

### 3.7 Clone an Existing Repository

```bash
gh repo clone OWNER/REPOSITORY_NAME
```

Example:

```bash
gh repo clone microsoft/vscode
```

### 3.8 View Repository Details

```bash
gh repo view
```

View a specific repository:

```bash
gh repo view OWNER/REPOSITORY_NAME
```

### 3.9 Fork a Repository

```bash
gh repo fork OWNER/REPOSITORY_NAME
```

### 3.10 Delete a Repository

```bash
gh repo delete OWNER/REPOSITORY_NAME
```

### 3.11 Change Repository Visibility

GitHub CLI allows you to change an existing repository's visibility between private and public.

**Private to Public:**

```bash
gh repo edit OWNER/REPOSITORY_NAME --visibility public
```

Example:

```bash
gh repo edit myexample-versioncontrol/github-git-cli --visibility public
```

**Public to Private:**

```bash
gh repo edit OWNER/REPOSITORY_NAME --visibility private
```

Example:

```bash
gh repo edit myexample-versioncontrol/github-git-cli --visibility private
```

**Skip the visibility confirmation prompt:**

```bash
gh repo edit OWNER/REPOSITORY_NAME \
  --visibility public \
  --accept-visibility-change-consequences
```

**Verify repository visibility:**

```bash
gh repo view OWNER/REPOSITORY_NAME
```

**Important Notes:**

- You need sufficient repository permissions to change visibility.
- Organization policies may restrict visibility changes.
- Before making a private repository public, review its files, commit history, and secrets.
- Making a repository private does not erase copies or forks that were created while it was public.

### 3.12 Practical: Push a Local Project to GitHub

Navigate to your project:

```bash
cd terraform-practices
```

Initialize Git:

```bash
git init
```

Stage and commit files:

```bash
git add .
git commit -m "Initial commit"
```

Create a GitHub repository and push:

```bash
gh repo create terraform-practices \
  --public \
  --source=. \
  --remote=origin \
  --push
```

**Important Notes:**

- `OWNER` can be your GitHub username or an organization name.
- You need appropriate permissions to access private organization repositories.
- Organization SSO authorization may be required.
- Organization repository creation depends on your organization's permissions and policies.

## 4. Pull Request Management

| Command             | Description               |
| ------------------- | ------------------------- |
| `gh pr list`        | List pull requests        |
| `gh pr create`      | Create a pull request     |
| `gh pr view`        | View pull request details |
| `gh pr checkout 10` | Checkout pull request #10 |
| `gh pr merge 10`    | Merge pull request #10    |
| `gh pr close 10`    | Close pull request #10    |
| `gh pr review 10`   | Review pull request #10   |

### Create a Pull Request

```bash
gh pr create \
  --title "Add Terraform VPC module" \
  --body "Added Terraform VPC configuration"
```

## 5. Issue Management

| Command              | Description     |
| -------------------- | --------------- |
| `gh issue list`      | List issues     |
| `gh issue create`    | Create an issue |
| `gh issue view 10`   | View issue #10  |
| `gh issue close 10`  | Close an issue  |
| `gh issue reopen 10` | Reopen an issue |

### Create an Issue

```bash
gh issue create \
  --title "Terraform deployment failed" \
  --body "Investigate the deployment failure"
```

## 6. GitHub Actions Management

| Command            | Description              |
| ------------------ | ------------------------ |
| `gh workflow list` | List workflows           |
| `gh workflow view` | View workflow details    |
| `gh workflow run`  | Trigger a workflow       |
| `gh run list`      | List workflow runs       |
| `gh run view`      | View workflow execution  |
| `gh run watch`     | Watch workflow execution |
| `gh run rerun`     | Rerun a workflow         |

### Trigger a Workflow

```bash
gh workflow run terraform-deploy.yml
```

List workflow executions:

```bash
gh run list
```

Watch a workflow execution:

```bash
gh run watch
```

## 7. Release Management

| Command               | Description             |
| --------------------- | ----------------------- |
| `gh release list`     | List releases           |
| `gh release create`   | Create a release        |
| `gh release view`     | View release details    |
| `gh release download` | Download release assets |
| `gh release delete`   | Delete a release        |

### Create a Release

```bash
gh release create v1.0.0 \
  --title "Version 1.0.0" \
  --notes "Initial release"
```

## 8. GitHub Gist Management

| Command          | Description     |
| ---------------- | --------------- |
| `gh gist list`   | List your Gists |
| `gh gist create` | Create a Gist   |
| `gh gist view`   | View a Gist     |
| `gh gist edit`   | Edit a Gist     |
| `gh gist delete` | Delete a Gist   |

## 9. GitHub API

GitHub CLI also provides access to the GitHub REST API.

Get authenticated user details:

```bash
gh api user
```

List repositories:

```bash
gh api user/repos
```

Get repository details:

```bash
gh api repos/OWNER/REPO
```

List organizations:

```bash
gh api user/orgs --jq '.[].login'
```

Get organization details:

```bash
gh api orgs/ORGANIZATION_NAME
```

## 10. Git vs GitHub CLI

| Feature                  | Git           | GitHub CLI        |
| ------------------------ | ------------- | ----------------- |
| Initialize repository    | `git init`    | Not supported     |
| Stage files              | `git add`     | Not supported     |
| Commit changes           | `git commit`  | Not supported     |
| Push changes             | `git push`    | Not supported     |
| Create GitHub repository | Not supported | `gh repo create`  |
| Clone repository         | `git clone`   | `gh repo clone`   |
| Create pull request      | Not supported | `gh pr create`    |
| Manage issues            | Not supported | `gh issue`        |
| Trigger GitHub Actions   | Not supported | `gh workflow run` |
| Manage releases          | Not supported | `gh release`      |

**Remember:**

- Git manages local and remote version control.
- GitHub CLI manages GitHub resources through the command line.
- Both tools complement each other.

## 11. Help Commands

```bash
gh help
gh repo --help
gh pr --help
gh issue --help
gh workflow --help
gh api --help
```

## 12. Official Documentation

- [GitHub CLI Official Website](https://cli.github.com/)
- [GitHub CLI Manual](https://cli.github.com/manual/)
- [GitHub CLI Quickstart](https://docs.github.com/en/github-cli/github-cli/quickstart)
- [GitHub CLI Authentication](https://docs.github.com/en/github-cli/github-cli/authenticating-with-github-cli)
- [GitHub CLI Linux Installation](https://github.com/cli/cli/blob/trunk/docs/install_linux.md)
- [Repository Management](https://cli.github.com/manual/gh_repo)
- [Pull Request Management](https://cli.github.com/manual/gh_pr)
- [GitHub API](https://cli.github.com/manual/gh_api)

---

**Happy Learning! 🚀**