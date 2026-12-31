# Git Large File Storage (LFS)

## Definition

**Git Large File Storage (Git LFS)** is a Git extension that replaces large binary files (such as videos, datasets, 3D models, and compiled binaries) in your repository with tiny text **pointer files**, while storing the actual file contents on a separate LFS server. This keeps repository clones fast and repository size small.

---

## Setup & Common Commands

```bash
# 1. Install Git LFS in your user environment (one-time setup)
git lfs install

# 2. Track large file types by extension (updates .gitattributes)
git lfs track "*.psd"
git lfs track "*.zip"
git lfs track "assets/*.mp4"

# 3. Stage and commit .gitattributes along with your large files
git add .gitattributes
git add large-video.mp4
git commit -m "Track large binary assets with Git LFS"

# 4. Push to remote (LFS uploads the binary to LFS storage automatically)
git push origin main

# List files currently tracked by Git LFS
git lfs ls-files

# View configured LFS tracking patterns
git lfs track

# Pull LFS objects for the current branch
git lfs pull
```
