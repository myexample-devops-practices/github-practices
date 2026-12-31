# Types of Version Control Systems

## Definition

A **Version Control System (VCS)** manages changes to source code and files over time. Depending on where the repository and version history are stored, VCS tools are categorized into three main types:

1. **Local Version Control System (LVCS)**
2. **Centralized Version Control System (CVCS)**
3. **Distributed Version Control System (DVCS)**

---

## 1. Local Version Control System (LVCS)

Maintains a local database on a single machine that stores file patches and revision history.

- **Pros:** Simple setup, works offline.
- **Cons:** No built-in collaboration; single point of failure if the local disk fails.
- **Examples:** RCS (Revision Control System), SCCS.

---

## 2. Centralized Version Control System (CVCS)

Uses a single central server that holds all versioned files. Developers check out files from and commit changes directly to the central server.

- **Pros:** Easy to administer, fine-grained access control, everyone sees what others are doing.
- **Cons:** Requires network access to commit or view history; central server is a single point of failure.
- **Examples:** Subversion (SVN), CVS, Perforce Helix Core.

---

## 3. Distributed Version Control System (DVCS)

Every developer clones the entire repository, including its full commit history, onto their local machine.

- **Pros:** Full offline support (commits, branching, history), fast operations, built-in redundancy, flexible workflows.
- **Cons:** Larger initial clone for repositories with huge binary histories.
- **Examples:** Git, Mercurial, Bazaar.

---

## Comparison Table

| Feature          | LVCS           | CVCS                  | DVCS                        |
| ---------------- | -------------- | --------------------- | --------------------------- |
| Storage          | Local machine  | Central server        | Local + Remote repositories |
| Offline Commits  | Yes            | No                    | Yes                         |
| History Access   | Local only     | Server required       | Full history locally        |
| Collaboration    | None           | Central server        | Push / Pull / Fork / PR     |
| Single Point of Failure | Local disk | Central server       | No (every clone is a backup)|

---

## Related Commands (Git - DVCS)

```bash
# Initialize a local repository
git init

# Clone a remote repository with full history
git clone <repository-url>

# Check repository status offline
git status

# View full commit history locally
git log --oneline
```
