# GitHub Projects

## Definition

**GitHub Projects** is an adaptable planning and tracking tool built into GitHub. It lets teams organize Issues and Pull Requests into **Tables**, **Kanban Boards**, and **Roadmaps** with custom fields (Status, Priority, Sprint, Iteration, Target Date) and automated workflows.

---

## Key Features

- **Multiple Views:** Switch between Table (spreadsheet), Board (Kanban columns), and Roadmap (timeline) using the same underlying items.
- **Custom Fields:** Add single-select statuses, dates, numbers, and iteration/sprint fields.
- **Built-in Automation:** Automatically move items to *In Progress* when a PR is opened or *Done* when an issue/PR is closed.
- **Cross-Repository:** Track issues and PRs from multiple repositories in one organization-level project.

---

## Useful GitHub CLI (`gh`) Commands

```bash
# List projects for a user or organization
gh project list --owner <owner-or-org>

# View a project's details
gh project view <project-number> --owner <owner-or-org>

# Add an issue or PR to a project
gh project item-add <project-number> --owner <owner-or-org> --url <issue-or-pr-url>
```
