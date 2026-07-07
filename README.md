# 🚀 Git Complete Cheat Sheet

> A complete Git reference for beginners and professionals.
>
> This repository contains the most commonly used Git commands with descriptions and practical examples.

---

# 📑 Table of Contents

1. Installation & Configuration
2. Repository Commands
3. Status & Tracking
4. Staging Files
5. Commit Commands
6. Branch Management
7. Remote Repository
8. Push & Pull
9. Merge & Rebase
10. Undo Changes
11. Stashing
12. Logs & History
13. Tags
14. File Operations
15. Useful Commands
16. Complete Git Workflow

---

# 1️⃣ Installation & Configuration

## Check Git Version

```bash
git --version
```

**Description**

Displays the installed Git version.

---

## Configure Username

```bash
git config --global user.name "Your Name"
```

Sets your Git username.

---

## Configure Email

```bash
git config --global user.email "you@example.com"
```

Sets your Git email.

---

## View Configuration

```bash
git config --list
```

Shows all configured Git settings.

---

# 2️⃣ Repository Commands

## Initialize Repository

```bash
git init
```

Creates a new Git repository.

Example

```bash
mkdir MyProject
cd MyProject
git init
```

---

## Clone Repository

```bash
git clone https://github.com/username/repository.git
```

Downloads an existing repository.

---

# 3️⃣ Status & Tracking

## Check Status

```bash
git status
```

Shows

- Modified files
- New files
- Deleted files
- Staged files

---

## View Differences

```bash
git diff
```

Shows changes not yet staged.

Compare branches

```bash
git diff main feature-login
```

---

# 4️⃣ Staging Files

## Add Single File

```bash
git add app.py
```

---

## Add Multiple Files

```bash
git add file1.py file2.py
```

---

## Add All Files

```bash
git add .
```

Stages every changed file.

---

# 5️⃣ Commit Commands

## Commit Changes

```bash
git commit -m "Added login page"
```

Creates a new commit.

---

## Amend Last Commit

```bash
git commit --amend
```

Updates the latest commit.

---

# 6️⃣ Branch Management

## List Branches

```bash
git branch
```

---

## Remote Branches

```bash
git branch -r
```

---

## All Branches

```bash
git branch -a
```

---

## Create Branch

```bash
git branch feature-login
```

---

## Switch Branch

```bash
git switch feature-login
```

or

```bash
git checkout feature-login
```

---

## Create & Switch

```bash
git switch -c feature-payment
```

Old syntax

```bash
git checkout -b feature-payment
```

---

## Rename Branch

```bash
git branch -m new-name
```

---

## Delete Branch

```bash
git branch -d feature-login
```

Force delete

```bash
git branch -D feature-login
```

---

# 7️⃣ Remote Repository

## Add Remote

```bash
git remote add origin https://github.com/username/project.git
```

---

## View Remote

```bash
git remote -v
```

---

## Remove Remote

```bash
git remote remove origin
```

---

## Rename Remote

```bash
git remote rename origin github
```

---

# 8️⃣ Push & Pull

## First Push

```bash
git push -u origin main
```

---

## Push

```bash
git push
```

---

## Pull

```bash
git pull
```

---

## Pull Specific Branch

```bash
git pull origin main
```

---

## Fetch

```bash
git fetch
```

Downloads updates without merging.

---

# 9️⃣ Merge

## Merge Branch

```bash
git checkout main
git merge feature-login
```

Merges another branch into the current branch.

---

# 🔟 Undo Changes

## Restore File

```bash
git restore app.py
```

Undo local changes.

---

## Unstage File

```bash
git restore --staged app.py
```

Removes file from staging.

---

## Soft Reset

```bash
git reset --soft HEAD~1
```

Undo commit while keeping staged changes.

---

## Mixed Reset

```bash
git reset HEAD~1
```

Undo commit while keeping files.

---

## Hard Reset ⚠️

```bash
git reset --hard HEAD~1
```

Deletes commits and local changes.

---

## Revert Commit

```bash
git revert <commit-id>
```

Safely undoes a commit.

---

# 1️⃣1️⃣ Stashing

## Save Work

```bash
git stash
```

---

## View Stashes

```bash
git stash list
```

---

## Apply Stash

```bash
git stash apply
```

---

## Pop Stash

```bash
git stash pop
```

---

## Delete Stash

```bash
git stash drop
```

---

# 1️⃣2️⃣ Logs & History

## Full History

```bash
git log
```

---

## One Line History

```bash
git log --oneline
```

---

## Show Commit

```bash
git show
```

---

## Show Specific Commit

```bash
git show <commit-id>
```

---

## Search Commit

```bash
git log --grep="login"
```

---

## Blame

```bash
git blame file.py
```

Shows who changed each line.

---

## Reflog

```bash
git reflog
```

Shows every HEAD movement.

---

# 1️⃣3️⃣ Tags

## Create Tag

```bash
git tag v1.0
```

---

## Push Tags

```bash
git push origin --tags
```

---

# 1️⃣4️⃣ File Operations

## Remove File

```bash
git rm file.txt
```

---

## Remove From Git Only

```bash
git rm --cached .env
```

---

## Rename File

```bash
git mv old.py new.py
```

---

## Clean Untracked Files

Preview

```bash
git clean -n
```

Delete

```bash
git clean -f
```

Delete folders too

```bash
git clean -fd
```

---

# 1️⃣5️⃣ Useful Commands

## Cherry Pick

```bash
git cherry-pick <commit-id>
```

Apply a commit from another branch.

---

## .gitignore Example

```gitignore
__pycache__/
*.pyc
.env
venv/
node_modules/
db.sqlite3
media/
```

---

# 1️⃣6️⃣ Complete Git Workflow

## Create New Project

```bash
git init
git add .
git commit -m "Initial Commit"
git branch -M main
git remote add origin https://github.com/username/project.git
git push -u origin main
```

---

## Daily Development Workflow

```bash
git pull

git checkout -b feature-login

# Write code

git status

git add .

git commit -m "Implemented Login"

git push origin feature-login
```

---

## Merge Feature Branch

```bash
git checkout main

git pull

git merge feature-login

git push
```

---

# ⭐ Most Used Commands

| Command | Purpose |
|----------|----------|
| `git init` | Create repository |
| `git clone` | Download repository |
| `git status` | Check repository status |
| `git add .` | Stage all files |
| `git commit -m ""` | Save changes |
| `git push` | Upload changes |
| `git pull` | Download latest changes |
| `git fetch` | Download without merge |
| `git branch` | View branches |
| `git switch` | Switch branch |
| `git merge` | Merge branches |
| `git log --oneline` | Commit history |
| `git diff` | Compare changes |
| `git stash` | Save temporary work |
| `git restore` | Undo local changes |
| `git reset` | Reset commits |
| `git revert` | Undo committed changes |

---

# 📚 Recommended Resources

- Git Documentation: https://git-scm.com/doc
- Pro Git Book: https://git-scm.com/book/en/v2
- GitHub Docs: https://docs.github.com

---

# 🤝 Contributing

Feel free to fork this repository and add more Git tips or examples through a Pull Request.

---

# 📄 License

This project is licensed under the MIT License.

---

⭐ If this repository helps you, don't forget to **Star** it!
