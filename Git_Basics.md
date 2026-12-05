# 📌 Git Basics

A beginner-friendly guide to essential Git commands, from checking repository status to inspecting changes and understanding commit history.

Whether you're just starting with Git or need a quick command reference, this guide will help you get comfortable with the basics.

---

## 📖 What is Git?

**Git** is a version control system that helps developers track changes in their code, maintain different versions of a project, and collaborate with others.

Think of it as a history book for your project — you can see what changed, when it changed, and who made the changes.

---

## ⚙️ 1. Git Version

Check whether Git is installed and view the installed version.

```bash
git --version
```

---

## 📂 2. Repository Status

Check the current state of your working directory and staging area.

```bash
git status
```

It tells you:
- Which files have been modified.
- Which files are untracked.
- Which changes are staged for commit.
- Whether your working directory is clean.

---

## 🔍 3. Inspecting Changes – Git Diff

`git diff` helps you compare changes between different versions of your files.

### View unstaged changes

```bash
git diff
```

Displays changes that haven't been added to the staging area.

### View staged changes

```bash
git diff --staged
```

Displays changes that have been staged but not committed.

### Compare two commits

```bash
git diff commit1 commit2
```

Compares the differences between two commits.

### Compare specific files

```bash
git diff -- filename
```

Displays changes in a particular file.

### View word-level differences

```bash
git diff --word-diff
```

Highlights individual words that have been added or removed instead of showing entire changed lines.

---

## 📝 4. Working with Patch Files

A **patch file** contains a set of changes that can be shared and applied to another copy of a project.

### Create a patch file

```bash
git diff > changes.patch
```

Saves your unstaged changes into a file named `changes.patch`.

### Apply a patch

```bash
git apply changes.patch
```

Applies the changes stored in the patch file to your working directory.

### Check a patch before applying

```bash
git apply --check changes.patch
```

Checks whether the patch can be applied successfully without actually applying it.

### Remove a patch's changes

```bash
git apply -R changes.patch
```

Reverses the changes introduced by the patch, provided the patch can be applied in reverse.

---

## 📜 5. Commit History

View the history of commits made in your repository.

### View complete commit history

```bash
git log
```

### View compact commit history

```bash
git log --oneline
```

### View the latest 5 commits

```bash
git log -5
```

### View commit history with a graph

```bash
git log --oneline --graph --all
```

Displays commits in a graphical representation, making branches and merges easier to understand.

---

## 🛠️ 6. Getting Help

Git provides built-in documentation for its commands.

### View general Git help

```bash
git help
```

### Get help for a specific command

```bash
git help commit
```

You can replace `commit` with any Git command.

Alternatively:

```bash
git commit --help
```

---

## 🧹 7. Terminal Commands

These are useful terminal commands when working with Git Bash.

| Command | Purpose |
|---|---|
| `clear` | Clear the terminal screen |
| `pwd` | Display the current directory |
| `ls` | List files and folders |
| `cd folder_name` | Navigate into a folder |
| `cd ..` | Move to the parent directory |
| `mkdir folder_name` | Create a new folder |

---

## 📋 Quick Reference

| Command | Purpose |
|---|---|
| `git --version` | Check Git version |
| `git status` | Check repository status |
| `git diff` | View unstaged changes |
| `git diff --staged` | View staged changes |
| `git diff --word-diff` | View word-level differences |
| `git diff > changes.patch` | Create a patch file |
| `git apply changes.patch` | Apply a patch |
| `git apply --check changes.patch` | Check a patch |
| `git log` | View commit history |
| `git log --oneline` | View compact commit history |
| `git help <command>` | Get command documentation |

---

## 💡 Beginner Tips

Before making changes to your repository, remember these three commands:

- `git status` — Check what's happening.
- `git diff` — Check what changed.
- `git log` — Check what happened previously.

**Remember:** Git is not just about saving code. It's about tracking, understanding, and managing the changes you make throughout a project's development.

---

## 🚀 What's Next?

Now that you've covered the basics, move on to **Repository Setup** to learn how to initialize a Git repository, clone an existing project, and configure Git for the first time.