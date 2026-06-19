# Git Workflow Notes

## Core Concepts

Git is the local version control tool. GitHub is the online hosting platform for repositories.

A repository is a project folder tracked by Git.

The local repository lives on the laptop. The remote repository lives on GitHub.

## Standard Professional Workflow

1. Start from main.
2. Pull the latest version of main.
3. Create a feature branch.
4. Make code changes.
5. Check file changes using `git status`.
6. Stage changes using `git add .`.
7. Commit changes using `git commit -m "message"`.
8. Push branch using `git push origin branch-name`.
9. Create a pull request on GitHub.
10. Merge the pull request into main.
11. Pull updated main locally.
12. Delete the completed feature branch.

## Commands Used

```powershell
git status
git checkout -b feature/project-setup
git branch
git add .
git commit -m "Initialize ML platform project structure"
git push origin feature/project-setup
git checkout main
git pull origin main
git log --oneline -5
git branch -d feature/project-setup

