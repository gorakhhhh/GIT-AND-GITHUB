# Git and GitHub Practical Guide 🚀

Welcome to my Git and GitHub practical repository! This repository contains notes, commands, examples, and hands-on exercises to help beginners understand version control and manage projects using Git and GitHub.

This repository is designed for students, IT professionals, cloud engineers, and DevOps beginners who want to learn how to track code changes, manage repositories, collaborate with teams, and maintain project history.

## 📚 What is Git?

Git is a distributed version control system used to track changes in files and source code. It allows developers to maintain project history, create branches, compare changes, and work on projects collaboratively.

## ☁️ What is GitHub?

GitHub is a cloud-based platform that hosts Git repositories. It helps developers store projects online, share code, manage collaboration, review changes, and maintain a portfolio of practical work.

## 🛠️ Topics Covered

### 1. Git Installation and Configuration
- Installing Git on Windows and Linux
- Checking the Git version
- Configuring username and email
- Understanding Git configuration settings

### 2. Git Repository Management
- Initializing a local repository
- Creating files and directories
- Checking repository status
- Tracking changes
- Staging files
- Committing changes

### 3. Essential Git Commands

```bash
git --version
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
git init
git status
git add .
git commit -m "Initial commit"
git log
git diff
```

### 4. GitHub Repository Operations
- Creating a GitHub account
- Creating public and private repositories
- Connecting a local repository to GitHub
- Pushing files to GitHub
- Cloning remote repositories
- Pulling updates from GitHub

```bash
git remote add origin <repository-url>
git branch -M main
git push -u origin main
git clone <repository-url>
git pull origin main
```

### 5. Branching and Merging
- Understanding branches
- Creating new branches
- Switching between branches
- Renaming and deleting branches
- Merging branches
- Resolving merge conflicts

```bash
git branch
git branch feature
git switch feature
git switch main
git merge feature
git branch -d feature
```

### 6. Git Commit and Change Management
- Creating meaningful commit messages
- Viewing commit history
- Comparing file changes
- Modifying the latest commit
- Reverting previous commits
- Understanding reset and restore

### 7. Working with Remote Repositories
- Adding remote repositories
- Viewing remote URLs
- Fetching remote changes
- Pulling updates
- Pushing local commits
- Synchronizing local and remote branches

```bash
git remote -v
git fetch origin
git pull origin main
git push origin main
```

### 8. `.gitignore` File
Learn how to prevent unnecessary files from being tracked by Git, including temporary files, logs, build outputs, and sensitive local configuration files.

Example:

```gitignore
.env
*.log
node_modules/
__pycache__/
```

Never commit passwords, API keys, access tokens, or cloud credentials to a repository.

### 9. GitHub Collaboration
- Forking repositories
- Creating pull requests
- Reviewing code changes
- Reporting issues
- Collaborating with other developers
- Understanding repository permissions

### 10. Git and GitHub for DevOps
Git and GitHub are essential tools in modern DevOps workflows. This repository provides a foundation for learning how version control supports:

- CI/CD pipelines
- GitHub Actions
- Infrastructure as Code (IaC)
- Terraform project version control
- Dockerfile and Kubernetes manifest management
- Cloud automation scripts
- Team collaboration and deployment workflows

## 🎯 Learning Objectives

After completing these practicals, you should be able to:

- Understand the fundamentals of version control.
- Use Git commands confidently.
- Create and manage GitHub repositories.
- Upload and update project files.
- Work with branches and merge changes.
- Resolve basic merge conflicts.
- Collaborate through pull requests.
- Maintain a professional GitHub portfolio.
- Apply Git and GitHub skills to cloud computing and DevOps projects.

## 💻 Prerequisites

- Basic computer knowledge
- A computer running Windows or Linux
- Git installed on your system
- A GitHub account
- Basic command-line knowledge

## 👨‍💻 Who Should Use This Repository?

- Beginners learning Git and GitHub
- CCNA and networking students managing lab documentation
- AWS and Azure cloud learners
- Linux administrators
- DevOps beginners
- Developers and IT professionals

## 📌 Practice and Learning

Use the commands and examples in this repository in your own practice environment. Create a test repository, make changes, commit them, and push them to GitHub to gain hands-on experience.

Always review commands before executing them, especially commands that rewrite commit history or delete files.

## 👨‍💻 About the Author

**Gorakhnath Malusare**

Cloud Computing | AWS | Microsoft Azure | Linux | Networking | DevOps

I am passionate about cloud computing, networking, Linux, automation, and DevOps. I use practical projects and documentation to strengthen my technical skills and share knowledge with other learners.

🔗 **GitHub Profile:** [gorakhhhh](https://github.com/gorakhhhh)

## ⭐ Support

If you find this repository useful for your learning, consider starring it on GitHub and sharing it with other students and IT professionals.

Keep learning, keep practicing, and keep building! 🚀
