# Git and GitHub Fundamentals

## Introduction
Git is a version control system used to track changes in code. GitHub is an online platform used to host Git repositories and collaborate with other developers.

## Basic Git Commands
- `git init` - Initializes a Git repository.
- `git status` - Checks the current repository status.
- `git add .` - Stages all changes.
- `git commit -m "message"` - Saves changes in a commit.
- `git log` - Displays commit history.
- `git clone` - Copies a remote repository locally.
- `git diff` - Shows changes in files.

## Branching and Merging
- `git branch` - Lists available branches.
- `git switch branch-name` - Switches to another branch.
- `git switch -c branch-name` - Creates and switches to a new branch.
- `git merge branch-name` - Merges another branch into the current branch.
- `git branch -d branch-name` - Deletes a branch.

## GitHub Commands
- `git remote -v` - Displays remote repositories.
- `git remote add origin URL` - Connects a remote repository.
- `git push` - Uploads local commits to GitHub.
- `git pull` - Downloads and integrates remote changes.
- `git fetch` - Downloads remote changes without integrating them.

## Important Concepts
- Repository - A project managed by Git.
- Commit - A saved snapshot of changes.
- Branch - An independent line of development.
- HEAD - Points to the currently checked-out commit.
- Merge Conflict - Occurs when Git cannot automatically combine changes.
- Pull Request - A request to merge changes into another branch.
- Fork - A copy of another user's repository.

## Why Git Matters in DevOps
Git helps developers track changes, collaborate, manage code safely, and maintain project history. It is also an important part of CI/CD pipelines.