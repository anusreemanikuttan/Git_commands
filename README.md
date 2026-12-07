# 🚀 Git & GitHub Commands for Beginners

### Your handy guide to learning Git and GitHub, one command at a time!

Getting started with Git and GitHub can feel confusing, especially when you're new to version control. What does `git add` actually do? What's the difference between `git fetch` and `git pull`? And what should you do when Git throws an error?

This repository is a collection of Git commands, simple explanations, practical examples, and troubleshooting guides to help you understand Git without making things unnecessarily complicated.

Whether you're learning Git for the first time or need a quick reference while working on projects, there's something here for you!

---

## 📚 What's Inside?

The guides are arranged in a learning sequence, starting with the basics and gradually moving towards more advanced concepts.

| No. | Guide | Description |
|---|---|---|
| 01 | [Git Basics](Git_Basics.md) | Understand Git, version control, and essential concepts. |
| 02 | [Repository Setup](Repository_Setup.md) | Learn how to create, initialize, and clone repositories. |
| 03 | [Staging and Committing](Staging_Committing.md) | Understand how to stage and save your changes. |
| 04 | [Remote Repositories](Remote_Repositories.md) | Connect your local repository to GitHub. |
| 05 | [Branching and Merging](Branching_and_Merging.md) | Create branches and combine changes. |
| 06 | [Git Stash](Git_Stash.md) | Temporarily save unfinished changes. |
| 07 | [Undoing Changes](Undoing_Changes.md) | Learn how to undo mistakes and restore files. |
| 08 | [Git Troubleshooting](Git_Troubleshooting.md) | Understand and fix common Git errors. |
| 09 | [Gitignore](Gitignore_Guide.md) | Keep unwanted files out of your repository. |
| 10 | [Git Fetch vs Pull](Git_Fetch_vs_Pull.md) | Understand the difference between fetching and pulling. |
| 11 | [Git Tags and Releases](Git_Tags_and_Releases.md) | Mark important project versions. |
| 12 | [Git Cherry-Pick](Git_Cherry_Pick.md) | Select specific commits from another branch. |
| 13 | [GitHub Collaboration](GitHub_Collaboration.md) | Explore forks, pull requests, and collaboration. |
| 14 | [Git Cheat Sheet](Git_Cheat_Sheet.md) | Quickly find commonly used Git commands. |

---

## 💻 Essential Git Commands

Here are some commands you'll probably use regularly.

| Command | Description |
|---|---|
| `git init` | Initialize a new Git repository. |
| `git clone <url>` | Clone an existing repository. |
| `git status` | Check the current repository status. |
| `git add .` | Stage changes in the current directory. |
| `git commit -m "message"` | Save staged changes in a commit. |
| `git push origin main` | Push commits to GitHub. |
| `git pull origin main` | Fetch and integrate remote changes. |
| `git fetch origin` | Download updates without integrating them. |
| `git log --oneline` | View commit history. |
| `git branch` | List local branches. |
| `git switch <branch>` | Switch to another branch. |
| `git remote -v` | View connected remote repositories. |

---

## 🔄 Basic Git Workflow

One of the most common things you'll do with Git is upload a local project to GitHub.

Here's a simple example:

```bash
# Initialize Git
git init

# Connect your GitHub repository
git remote add origin <repository-url>

# Stage your files
git add .

# Commit your changes
git commit -m "Initial commit"

# Set the main branch
git branch -M main

# Push to GitHub
git push -u origin main
```

That's your basic workflow! You can explore each command in more detail in the individual guides.

---

## ⚠️ When Things Go Wrong...

Git doesn't always work as expected, especially when you're starting out.

This repository also covers common errors and situations such as:

- `fatal: not a git repository`
- `error: failed to push some refs`
- `fatal: refusing to merge unrelated histories`
- `Your branch and origin/main have diverged`
- Merge conflicts
- `remote origin already exists`
- Local changes preventing a pull

Each error comes with an explanation of why it happens and possible ways to fix it.

---

## 🎯 Who Is This For?

- Beginners learning Git and GitHub.
- Students working on programming projects.
- Developers who need a quick command reference.
- Anyone who wants to understand how Git works in real projects.

---

## 🌱 How to Use This Repository

You don't have to memorize every command!

Start with the basics and move through the guides at your own pace.

Each guide focuses on:

- What a command does.
- Why and when you might need it.
- How to use it with practical examples.

Try the commands in your own practice repository and see how they work.

---

## 🤝 Contributions

Found something that could be explained better? Have a suggestion or want to add something useful?

Contributions, corrections, and improvements are welcome!

---

⭐ If this repository helps you understand Git and GitHub, consider giving it a star!

**Happy Learning & Happy Coding!** 💻