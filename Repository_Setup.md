# 📂 Repository Setup

Learn how to configure Git, create your first local repository, and connect it to GitHub.

This guide covers the essential commands you'll need when starting a new project or working with an existing repository.

---

## ⚙️ 1. Configure Git

Before using Git, configure your name and email. These details are associated with your commits.

### Set your username

```bash
git config --global user.name "Your Name"
```

### Set your email

```bash
git config --global user.email "your-email@example.com"
```

### View your configuration

```bash
git config --list
```

### Check a specific configuration

```bash
git config user.name
```

```bash
git config user.email
```

**Note:** The `--global` option applies the configuration to all your repositories on your computer.

---

## 📁 2. Create a Local Repository

### Step 1: Navigate to your project folder

```bash
cd path/to/your/project
```

### Step 2: Initialize Git

```bash
git init
```

Initializes a new Git repository in the current folder.

Git creates a hidden `.git` directory to store version control information.

### Step 3: Check repository status

```bash
git status
```

---

## 📥 3. Clone an Existing Repository

Cloning means downloading an existing repository from a remote platform such as GitHub to your local computer.

```bash
git clone https://github.com/username/repository-name.git
```

### Clone into a specific folder

```bash
git clone https://github.com/username/repository-name.git my-project
```

Creates a local folder named `my-project` containing the cloned repository.

### Clone a specific branch

```bash
git clone -b branch-name https://github.com/username/repository-name.git
```

Clones the repository and checks out the specified branch.

---

## 🔗 4. Connect a Local Repository to GitHub

If you created a local repository using `git init`, you can connect it to an existing GitHub repository.

### Add a remote repository

```bash
git remote add origin https://github.com/username/repository-name.git
```

Connects your local repository to the remote repository named `origin`.

### View configured remote repositories

```bash
git remote -v
```

Displays the remote repository URLs used for fetching and pushing.

### Change the remote URL

```bash
git remote set-url origin https://github.com/username/new-repository.git
```

Updates the URL associated with the remote named `origin`.

### Remove a remote repository

```bash
git remote remove origin
```

Removes the remote connection from your local repository. It does not delete the GitHub repository.

---

## 🌿 5. Branch Configuration

### View the current branch

```bash
git branch
```

### Rename the current branch

```bash
git branch -M main
```

Renames the current branch to `main`.

### Create a new branch

```bash
git branch branch-name
```

Creates a new branch without switching to it.

---

## 📋 Quick Reference

| Command | Purpose |
|---|---|
| `git config --global user.name "Name"` | Configure username |
| `git config --global user.email "Email"` | Configure email |
| `git config --list` | View Git configuration |
| `git init` | Initialize a repository |
| `git clone <URL>` | Clone a repository |
| `git remote add origin <URL>` | Add a remote repository |
| `git remote -v` | View remote URLs |
| `git remote set-url origin <URL>` | Change remote URL |
| `git remote remove origin` | Remove remote connection |
| `git branch` | View branches |
| `git branch -M main` | Rename current branch |

---

## 💡 Beginner Tips

- Use `git init` when starting version control in a local project.
- Use `git clone` when you want to download an existing repository.
- Use `git remote -v` to check whether your local repository is connected to GitHub.
- Configure your Git username and email before making your first commit.

---

## 🚀 What's Next?

Move on to **Staging and Committing** to understand how to track files, prepare changes, and save them in your Git history.
