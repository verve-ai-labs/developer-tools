# VERVEAI - IT Internship Programme

## WEEK 1: Git & Github Guide

## 📌 Introduction

Git and GitHub are essential tools used in modern software development.

Developers use them to manage source code, track changes, maintain project history and collaborate with other developers.

This guide introduces the fundamentals of Git and GitHub, including installation, configuration, repository management and commonly used commands.

---

## 💻 1. Understanding Git and GitHub

### 1.1 What Is Git?

Git is a **distributed version control system** used to track changes made to files and source code.

It allows developers to:

- Track changes in their projects.
- Restore previous versions of files.
- Maintain a history of development activities.
- Work on different features using branches.
- Collaborate with other developers.

### 1.2 What Is GitHub?

GitHub is an online platform that hosts Git repositories.

It allows developers to store projects online, share source code, collaborate and manage software development activities.

### 1.3 Difference Between Git and GitHub

| Git | GitHub |
|:---|:---|
| A version control system. | An online code hosting platform. |
| Installed on a computer. | Accessed through a browser or Git tools. |
| Tracks changes locally. | Hosts remote repositories. |
| Works through commands. | Provides collaboration and project management features. |

---

## ⚙️ 2. Installing Git

Before using Git, it must be installed on your computer.

**Download Git from the official website:**

[https://git-scm.com/downloads](https://git-scm.com/downloads)

Follow the installation instructions for your operating system.

### Verify Installation

Open your terminal or command prompt and run:

```bash
git --version
```

If Git is installed correctly, the terminal will display the installed version.

---

## 🔧 3. Configuring Git

After installation, configure your Git username and email address.

### Set Your Username

```bash
git config --global user.name "Your Name"
```

### Set Your Email Address

```bash
git config --global user.email "your-email@example.com"
```

These details are associated with your Git commits.

Use an email address configured with your GitHub account if you want your commits to be associated with that account.

### Verify Your Configuration

```bash
git config --list
```

---

## 📁 4. Understanding Git Repositories

A Git repository is a project directory where Git tracks file changes and maintains development history.

There are two common types:

| Repository Type | Description |
|:---|:---|
| **Local Repository** | Stored on your computer. |
| **Remote Repository** | Hosted online, for example, on GitHub. |

Developers can connect local and remote repositories to manage and share their projects.

---

## ⌨️ 5. Essential Git Commands

The following commands are commonly used when working with Git.

### 5.1 Initialise a Repository

```bash
git init
```

Creates a new Git repository in the current project directory.

### 5.2 Check Repository Status

```bash
git status
```

Displays information about modified, staged and untracked files.

### 5.3 Stage Changes

```bash
git add .
```

Stages all changes in the current directory for the next commit.

To stage a specific file:

```bash
git add README.md
```

### 5.4 Commit Changes

```bash
git commit -m "Initial commit"
```

Records staged changes in the repository history.

### 5.5 View Commit History

```bash
git log
```

Displays previous commits and their information.

### 5.6 Clone a Repository

```bash
git clone REPOSITORY_URL
```

Downloads an existing remote repository to your computer.

### 5.7 Push Changes

```bash
git push
```

Uploads local commits to the configured remote repository.

### 5.8 Pull Changes

```bash
git pull
```

Retrieves and integrates changes from the remote repository.

---

## 🌐 6. Connecting Git to GitHub

To upload a local project to GitHub, follow these steps.

### Step 1: Create a GitHub Repository

1. Log in to your [GitHub account](https://github.com/).
2. Select **New Repository**.
3. Enter a repository name.
4. Choose the appropriate visibility.
5. Create the repository.

### Step 2: Initialise Your Local Project

Open your project directory in the terminal.

```bash
git init
```

### Step 3: Add Your Project Files

```bash
git add .
```

### Step 4: Create Your First Commit

```bash
git commit -m "Initial commit"
```

### Step 5: Connect to GitHub

Copy your GitHub repository URL and run:

```bash
git remote add origin REPOSITORY_URL
```

Replace `REPOSITORY_URL` with your actual GitHub repository URL.

### Step 6: Push Your Project

```bash
git branch -M main
git push -u origin main
```

Your project should now be available on GitHub.

---

## 🔄 7. Understanding the Git Workflow

A typical Git workflow involves three main stages:

| Stage | Description |
|:---|:---|
| **Working Directory** | Where you create or modify project files. |
| **Staging Area** | Where you prepare changes for a commit. |
| **Repository** | Where committed changes are recorded. |

### Basic Git Workflow

```bash
# Check the current repository status
git status

# Stage changes
git add .

# Commit changes
git commit -m "Describe your changes"

# Upload changes to GitHub
git push
```

This process is repeated whenever you make changes that you want to save and upload.

---

## 🌿 8. Introduction to Git Branches

A branch allows developers to work on different features or changes without directly modifying the main development branch.

Branches are useful when developing new features, fixing bugs or experimenting with changes.

### Common Branch Commands

**Create a branch:**

```bash
git branch feature-name
```

**Switch to a branch:**

```bash
git switch feature-name
```

**Create and switch to a branch:**

```bash
git switch -c feature-name
```

**List available branches:**

```bash
git branch
```

---

## 🔐 9. Git Best Practices

When working with Git and GitHub, follow these practices:

- Write clear and meaningful commit messages.
- Commit changes regularly.
- Keep repositories properly organised.
- Avoid committing unnecessary files.
- Use a `.gitignore` file to exclude files that should not be tracked.
- Never upload passwords, API keys or private credentials.
- Pull relevant remote changes before starting collaborative work.
- Use branches when developing separate features.
- Write clear and informative README files.

> **Important:** Never upload passwords, API keys, access tokens or confidential information to a GitHub repository.

---

## 📚 10. Recommended Learning Resources

| Topic | Learning Resource |
|:---|:---|
| Git Documentation | [Official Git Documentation](https://git-scm.com/doc) |
| Git Basics | [Pro Git Book](https://git-scm.com/book/en/v2) |
| GitHub Documentation | [GitHub Docs](https://docs.github.com/) |
| GitHub Learning | [GitHub Skills](https://skills.github.com/) |
| Markdown | [GitHub Markdown Guide](https://docs.github.com/en/get-started/writing-on-github) |

Interns are encouraged to use these resources for additional practice and independent learning.

---

## 🎓 11. Summary

Git and GitHub are fundamental tools in modern software development.

Git helps developers track and manage changes to their code, while GitHub provides an online platform for hosting repositories and collaborating on projects.

Understanding these tools is important because they will be used throughout the VerveAI internship when developing, managing and submitting practical projects.

---

## 🚀 12. Next Steps

After studying this guide, proceed to the practical coursework.

**[➡️ Week 1 – Git and GitHub Assessment](./assessment.md)**

Ensure you understand the commands and their purposes before completing the practical exercises.
