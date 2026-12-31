# Pull Request Templates

## Definition

**Pull Request Templates** are Markdown files in a repository that automatically pre-populate the description body whenever a contributor opens a new Pull Request. They ensure consistent context, testing notes, and review checklists across all PRs.

---

## File Locations

- **Single default template:** `.github/PULL_REQUEST_TEMPLATE.md` (or in root / `docs/`).
- **Multiple templates:** `.github/PULL_REQUEST_TEMPLATE/feature.md`, `bugfix.md` (selected via `?template=feature.md` in the PR URL).

---

## Example `.github/PULL_REQUEST_TEMPLATE.md`

```markdown
## Summary
<!-- Describe what this PR changes and why -->

## Related Issue
Closes #

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Checklist
- [ ] My code follows the project style guidelines
- [ ] I have added or updated tests
- [ ] All tests pass locally
```
