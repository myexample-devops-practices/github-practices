## Git Branching Strategy

Branching allows developers to work on different features, bug fixes, and releases without directly affecting the main codebase.

Common branch names:

- `main` – Production-ready code.
- `develop` – Development integration branch.
- `feature` – New feature development.
- `release` – Release preparation.
- `hotfix` – Production bug fixes.

### Example Branching Structure

```text
                 main
                  |
          -----------------
          |               |
       develop         release
          |
     -------------
     |           |
  feature-1   feature-2
```

---