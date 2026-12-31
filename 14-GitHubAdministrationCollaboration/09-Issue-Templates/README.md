# Issue Templates

## Definition

**Issue Templates** (and **Issue Forms**) are standardized templates stored in `.github/ISSUE_TEMPLATE/` that prompt contributors to provide structured information—such as reproduction steps, environment details, and expected behavior—when opening a new GitHub Issue.

---

## File Locations

- `.github/ISSUE_TEMPLATE/bug_report.yml` (YAML Issue Form — recommended)
- `.github/ISSUE_TEMPLATE/feature_request.md` (Markdown template)
- `.github/ISSUE_TEMPLATE/config.yml` (Controls blank issues and external links)

---

## Example `.github/ISSUE_TEMPLATE/bug_report.yml`

```yaml
name: Bug Report
description: File a bug report to help us improve
title: "[Bug]: "
labels: ["bug", "triage"]
body:
  - type: textarea
    id: description
    attributes:
      label: What happened?
      description: Describe the bug clearly.
    validations:
      required: true
  - type: textarea
    id: steps
    attributes:
      label: Steps to Reproduce
      placeholder: |
        1. Run '...'
        2. See error
    validations:
      required: true
```
