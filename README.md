# Git-Fundamentals
A basic Git and GitHub assignment covering version control concepts, branching, and essential commands.

## What is Version Control?
Version control is a system that helps track changes in files over time. It allows developers to collaborate, revert changes, and maintain a history of work.

---

## Difference Between Git and GitHub
| Git | GitHub |
|-----|--------|
| A version control system | A cloud platform for hosting Git repositories |
| Works locally on your computer | Works online |
| Tracks changes in code | Helps with collaboration and sharing |

---

## GitHub Alternatives
- GitLab
- Bitbucket
- SourceForge

---

## git fetch vs git pull
- **Git Fetch**: Downloads changes from a remote repository but does NOT apply them.
- **Git Pull**: Downloads changes AND automatically merges them into your current branch.

---

## Git Rebase
Git rebase moves your branch to a new base (usually the latest version of another branch) to keep history clean.

### Command:
```bash
git rebase main
```

---

## Git Cherry-Pick
Git cherry-pick allows you to pick a specific commit from another branch and apply it to your current branch.

### Command:
```bash
git cherry-pick <commit-hash>
```