# Git Fundamentals for Developers and DevOps Engineers

## Professional Beginner-to-Advanced Guide

### Prepared By

**Mahmdul Hasan Sarker**  
Full Stack .NET Architect & Blazor Specialist, DataSoft Systems Bangladesh Limited  
Advanced Certificate in Business Administration (ACBA), IBA, University of Dhaka  
MSc in Information and Communication Technology, Bangladesh University of Professionals  
BSc in Computer Science and Engineering, United International University

---

## 📚 Table of Contents

- [Introduction to Git](#1-introduction-to-git)
- [Installing Git](#2-installing-git)
- [Initial Git Configuration](#3-initial-git-configuration)
- [Creating Your First Repository](#4-creating-your-first-repository)
- [Cloning Repositories](#5-cloning-repositories)
- [Git Authentication](#6-git-authentication)
- [Daily Git Workflow](#7-daily-git-workflow)
- [Understanding Commits](#8-understanding-commits)
- [Branching and Merging](#9-branching-and-merging)
- [Working with Remote Repositories](#10-working-with-remote-repositories)
- [Fork and Open Source Workflow](#11-fork-and-open-source-workflow)
- [Pull Requests (PR)](#12-pull-requests-pr)
- [Rollback and Recovery](#13-rollback-and-recovery)
- [GitHub CLI (gh)](#14-github-cli-gh)
- [CI/CD and Deployment Basics](#15-cicd-and-deployment-basics)
- [Heroku Deployment Guide](#16-heroku-deployment-guide)
- [Git Best Practices](#17-git-best-practices)
- [Troubleshooting Common Problems](#18-troubleshooting-common-problems)
- [Quick Command Cheat Sheet](#19-quick-command-cheat-sheet)
- [Conclusion](#20-conclusion)


---

# 1. Introduction to Git

## What is Git?

Git is a distributed version control system used to track source code changes.

It helps developers:

- Track project history
- Collaborate with teams
- Manage code safely
- Recover previous versions
- Work on multiple features simultaneously

---

## Why Git is Important for DevOps Engineers

Git is one of the most important tools in DevOps because it is used in:

- Infrastructure as Code (IaC)
- CI/CD Pipelines
- Configuration Management
- Team Collaboration
- Automated Deployment
- Version Tracking

---

## Core Git Concepts

| Term              | Meaning                           |
| ----------------- | --------------------------------- |
| Repository (Repo) | A project tracked by Git          |
| Commit            | Snapshot of changes               |
| Branch            | Separate line of development      |
| Remote            | Online repository (GitHub/GitLab) |
| Merge             | Combine changes from branches     |
| Clone             | Copy repository to local machine  |
| Pull              | Download latest changes           |
| Push              | Upload local changes              |

---

# 2. Installing Git

## Install Git on Windows

### Method 1: Official Installer

Download Git:

https://git-scm.com/download/win

### Method 2: Chocolatey

```bash
choco install git
```

---

## Install Git on Ubuntu/Debian

```bash
sudo apt update
sudo apt install git
```

---

## Install Git on macOS

```bash
brew install git
```

---

## Verify Installation

```bash
git --version
```

Expected Output:

```bash
git version 2.x.x
```

---

# 3. Initial Git Configuration

After installing Git, configure your identity.

## Set Username

```bash
git config --global user.name "Your Name"
```

## Set Email

```bash
git config --global user.email "your-email@example.com"
```

## Set Default Branch

```bash
git config --global init.defaultBranch main
```

## View Configuration

```bash
git config --list
```

---

# 4. Creating Your First Repository

## Create Project Folder

```bash
mkdir my-project
cd my-project
```

---

## Initialize Git Repository

```bash
git init
```

---

## Create README File

```bash
echo "# My Project" > README.md
```

---

## Check Repository Status

```bash
git status
```

---

## Add File to Staging Area

```bash
git add README.md
```

---

## Create First Commit

```bash
git commit -m "Initial commit"
```

---

# 5. Cloning Repositories

## Clone Using HTTPS

```bash
git clone https://github.com/username/repository.git
```

---

## Clone Using SSH

```bash
git clone git@github.com:username/repository.git
```

---

## Clone Specific Branch

```bash
git clone -b branch-name https://github.com/username/repository.git
```

---

## Clone Into Custom Folder

```bash
git clone https://github.com/username/repository.git my-folder
```

---

# 6. Git Authentication

# HTTPS Authentication

## Using Personal Access Token (PAT)

GitHub no longer supports password authentication.

Use PAT instead.

### Generate Token

GitHub → Settings → Developer Settings → Personal Access Tokens

---

## Clone with Token

```bash
git clone https://USERNAME:TOKEN@github.com/username/repository.git
```

---

# SSH Authentication

SSH is the recommended authentication method.

---

## Generate SSH Key

```bash
ssh-keygen -t ed25519 -C "your-email@example.com"
```

---

## Start SSH Agent

```bash
eval "$(ssh-agent -s)"
```

---

## Add SSH Key

```bash
ssh-add ~/.ssh/id_ed25519
```

---

## Copy Public Key

```bash
cat ~/.ssh/id_ed25519.pub
```

Add the copied key to:

GitHub → Settings → SSH and GPG Keys

---

## Test SSH Connection

```bash
ssh -T git@github.com
```

---

# 7. Daily Git Workflow

This is the most common workflow used by developers.

---

## Step 1: Check Status

```bash
git status
```

---

## Step 2: Add Changes

### Add Specific File

```bash
git add file.txt
```

### Add All Files

```bash
git add .
```

---

## Step 3: Commit Changes

```bash
git commit -m "Add login feature"
```

---

## Step 4: Push Changes

```bash
git push origin main
```

---

## Step 5: Pull Latest Changes

```bash
git pull origin main
```

---

# 8. Understanding Commits

## Good Commit Message Examples

```bash
git commit -m "feat: Add login API"
git commit -m "fix: Resolve authentication bug"
git commit -m "docs: Update README"
```

---

## View Commit History

### Full History

```bash
git log
```

### One Line History

```bash
git log --oneline
```

### Graph View

```bash
git log --graph --oneline --all
```

---

# 9. Branching and Merging

## Why Use Branches?

Branches allow developers to work independently without affecting the main code.

---

## Create Branch

```bash
git branch feature-login
```

---

## Create and Switch Branch

```bash
git checkout -b feature-login
```

Or:

```bash
git switch -c feature-login
```

---

## Switch Branch

```bash
git switch main
```

---

## Merge Branch

```bash
git switch main
git merge feature-login
```

---

## Delete Branch

### Safe Delete

```bash
git branch -d feature-login
```

### Force Delete

```bash
git branch -D feature-login
```

---

## Merge Conflict Handling

### Check Conflict

```bash
git status
```

### After Fixing Conflict

```bash
git add .
git commit
```

---

# 10. Working with Remote Repositories

## Add Remote Repository

```bash
git remote add origin https://github.com/username/repo.git
```

---

## Check Remotes

```bash
git remote -v
```

---

## Push Code

```bash
git push -u origin main
```

---

## Fetch Latest Changes

```bash
git fetch origin
```

---

## Pull Latest Changes

```bash
git pull origin main
```

---

## Change Remote URL

### HTTPS to SSH

```bash
git remote set-url origin git@github.com:username/repo.git
```

---

## Understanding origin and upstream

| Remote   | Meaning             |
| -------- | ------------------- |
| origin   | Your own repository |
| upstream | Original repository |

---

## Add Upstream Repository

```bash
git remote add upstream https://github.com/original-owner/repository.git
```

---

## Verify Upstream

```bash
git remote -v
```

---

## Sync Local Repository with Upstream

```bash
git fetch upstream
git checkout main
git merge upstream/main
```

---

# 11. Fork and Open Source Workflow

## What is Fork?

Fork creates a copy of another repository under your GitHub account.

Used mostly in:

- Open source contribution
- Team collaboration
- External projects

---

## Fork Workflow

### Step 1: Fork Repository from GitHub

Click the **Fork** button on GitHub.

---

### Step 2: Clone Your Fork

```bash
git clone https://github.com/YOUR_USERNAME/project.git
```

---

### Step 3: Add Upstream

```bash
git remote add upstream https://github.com/ORIGINAL_OWNER/project.git
```

---

### Step 4: Create Branch

```bash
git checkout -b feature-update
```

---

### Step 5: Push Changes

```bash
git push origin feature-update
```

---

### Step 6: Create Pull Request

Open PR from GitHub.

---

# 12. Pull Requests (PR)

## What is Pull Request?

A Pull Request is a request to merge code changes into another branch.

---

## PR Workflow

### Create Feature Branch

```bash
git checkout -b feature-auth
```

---

### Push Branch

```bash
git push origin feature-auth
```

---

### Create PR from GitHub

- Open repository
- Click Pull Requests
- Click New Pull Request
- Select source and target branch
- Submit PR

---

## PR Best Practices

- Keep PR small
- Use clear title
- Add screenshots if needed
- Write proper description
- Test before submitting

---

# 13. Rollback and Recovery

## Undo Local Changes

```bash
git restore file.txt
```

---

## Remove Staged File

```bash
git restore --staged file.txt
```

---

## Revert Commit (Safe)

```bash
git revert HEAD
```

---

## Reset Last Commit

### Keep Changes

```bash
git reset --soft HEAD~1
```

### Remove Changes Completely

```bash
git reset --hard HEAD~1
```

---

## Recover Lost Commits

```bash
git reflog
```

Restore:

```bash
git reset --hard COMMIT_ID
```

---

## Reset vs Revert

| Command    | Safe for Shared Branch? | Description            |
| ---------- | ----------------------- | ---------------------- |
| git reset  | No                      | Rewrites history       |
| git revert | Yes                     | Creates reverse commit |

---

# 14. GitHub CLI (gh)

## Install GitHub CLI

### Windows

```bash
winget install --id GitHub.cli
```

### Ubuntu

```bash
sudo apt install gh
```

### macOS

```bash
brew install gh
```

---

## Authenticate GitHub CLI

```bash
gh auth login
```

---

## Useful GitHub CLI Commands

### Create Repository

```bash
gh repo create my-project --public
```

---

### Fork Repository

```bash
gh repo fork owner/repository --clone
```

---

### Create Pull Request

```bash
gh pr create
```

---

### View PR List

```bash
gh pr list
```

---

# 15. CI/CD and Deployment Basics

## Why Git is Important in CI/CD

Git triggers automated workflows.

Examples:

- GitHub Actions
- GitLab CI/CD
- Jenkins
- Azure DevOps

---

## Example GitHub Actions Workflow

```yaml
name: CI Pipeline

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3

      - name: Run Tests
        run: echo "Running Tests"
```

---

# 16. Heroku Deployment Guide

## Install Heroku CLI

### Windows

```bash
choco install heroku-cli
```

### Ubuntu

```bash
curl https://cli-assets.heroku.com/install-ubuntu.sh | sh
```

---

## Login to Heroku

```bash
heroku login
```

---

## Create Heroku App

```bash
heroku create my-app
```

---

## Deploy Application

```bash
git push heroku main
```

---

## Open Application

```bash
heroku open
```

---

## View Logs

```bash
heroku logs --tail
```

---

## Common Heroku Commands

| Command            | Purpose                    |
| ------------------ | -------------------------- |
| heroku ps          | View dynos                 |
| heroku restart     | Restart app                |
| heroku config      | View environment variables |
| heroku logs --tail | View live logs             |
| heroku releases    | View release history       |

---

# 17. Git Best Practices

## Branch Naming

Good examples:

```bash
feature/login-api
bugfix/payment-error
hotfix/server-crash
```

---

## Commit Message Rules

Use meaningful messages.

Good examples:

```bash
feat: Add JWT authentication
fix: Resolve login redirect issue
```

---

## Important Best Practices

- Pull latest code before starting work
- Never push directly to production branch
- Use Pull Requests
- Write clean commit messages
- Use feature branches
- Test before pushing
- Keep secrets out of Git

---

# 18. Troubleshooting Common Problems

## Authentication Failed

### Solution

Use Personal Access Token or SSH.

---

## Merge Conflict

### Solution

- Open conflicted file
- Remove conflict markers
- Commit resolved changes

---

## Accidentally Deleted Commit

### Solution

```bash
git reflog
```

Restore using:

```bash
git reset --hard COMMIT_ID
```

---

## Remote Rejected Push

### Solution

```bash
git pull origin main
```

Resolve conflicts and push again.

---

# 19. Quick Command Cheat Sheet

## Repository Commands

```bash
git init
git clone URL
git status
```

---

## Staging and Commit

```bash
git add .
git commit -m "message"
```

---

## Branch Commands

```bash
git branch
git switch branch-name
git checkout -b branch-name
```

---

## Remote Commands

```bash
git remote -v
git push origin main
git pull origin main
```

---

## Undo Commands

```bash
git revert HEAD
git reset --soft HEAD~1
git reset --hard HEAD~1
```

---

# 20. Conclusion

Git is one of the most essential tools for software engineers, DevOps engineers, cloud engineers, and system administrators.

Mastering Git helps you:

- Work professionally in teams
- Build CI/CD pipelines
- Maintain clean project history
- Deploy applications safely
- Recover from mistakes confidently

Practice Git daily using:

- GitHub
- GitLab
- Bitbucket
- Personal projects
- Open source contributions

---

# Recommended Learning Path

## Beginner Level

- Git basics
- Commit workflow
- Branching
- Push and pull

---

## Intermediate Level

- Merge conflicts
- Pull Requests
- Fork workflow
- Rebase

---

## Advanced Level

- CI/CD integration
- GitHub Actions
- Git hooks
- Release workflows
- Branch protection
- Infrastructure repositories

---

# Final Advice

The best way to learn Git is by practicing every day.

Create repositories.
Break things.
Fix them.
Use branches.
Create pull requests.
Collaborate with others.

That is how professional developers and DevOps engineers master Git.

---

# Appendix: Most Important Commands

```bash
# Initialize repository
git init

# Clone repository
git clone URL

# Check status
git status

# Add files
git add .

# Commit changes
git commit -m "message"

# Push changes
git push origin main

# Pull latest changes
git pull origin main

# Create branch
git checkout -b feature-name

# Switch branch
git switch main

# Merge branch
git merge feature-name

# Revert commit
git revert HEAD

# Reset commit
git reset --hard HEAD~1

# View logs
git log --oneline

# Check remotes
git remote -v
```

---

Source Reference: Original uploaded Git guide document.
