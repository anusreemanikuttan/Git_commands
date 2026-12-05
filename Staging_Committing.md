# 📦 Staging and Committing

You've created your repository and started working on your project. Maybe you've added a Python file, updated your README, or fixed a bug.

Now, how do you tell Git which changes you want to save?

That's where **staging and committing** come in!

Before we get started, let's understand three important areas in Git:

### How Git Tracks Your Changes

| Area | What it means |
|---|---|
| Working Directory | Where you create, edit, or delete files. |
| Staging Area | Where you prepare changes for your next commit. |
| Repository | Where your committed changes are stored. |

Think of staging as selecting the changes you want to save and committing as actually saving them in your project's history.

---

## ➕ 1. Adding Files to the Staging Area

The `git add` command tells Git which changes you want to include in your next commit.

### Add a specific file

```bash
git add filename.py
```

Stages only the file you specify.

For example:

```bash
git add app.py
```

This stages `app.py` without staging other changed files.

### Add multiple files

```bash
git add file1.py file2.py
```

Useful when you want to stage only a few selected files.

### Add all changes

```bash
git add .
```

One of the commands you'll probably use quite often!

It stages new, modified, and deleted files in the current directory and its subdirectories.

### Add all changes in the repository

```bash
git add -A
```

Stages all changes across the repository, regardless of your current directory.

### Interactively add changes

```bash
git add -p
```

This is useful when you've made several changes in a file but want to stage only selected parts of them.

Git lets you review and choose which sections to stage.

---

## 🔍 2. Checking Staged Changes

Before committing, it's always a good idea to check what you've staged.

### Check repository status

```bash
git status
```

Shows which files are modified, untracked, staged, or ready to be committed.

### View staged changes

```bash
git diff --staged
```

Displays the actual changes you've added to the staging area.

**Why is this useful?**

Imagine you used `git add .` and accidentally staged a file you didn't intend to include. Checking your staged changes helps you catch that before committing.

---

## 💾 3. Committing Your Changes

Once you're happy with the staged files, it's time to commit!

A **commit** is a snapshot of the staged changes saved in your local Git repository.

### Create a commit

```bash
git commit -m "Your commit message"
```

The `-m` option lets you add a short message describing what you changed.

For example:

```bash
git commit -m "Add data visualization exercises"
```

Try to write meaningful messages so you can easily understand your project history later.

### Create a commit with a detailed message

```bash
git commit
```

This opens your configured text editor, where you can write a longer commit message.

### Modify the previous commit

```bash
git commit --amend
```

Made a small mistake in your last commit message? Or forgot to include a file?

You can use `--amend` to modify your most recent commit.

To change only its message:

```bash
git commit --amend -m "Updated commit message"
```

**A small warning:** Amending creates a replacement commit. Avoid amending commits that have already been shared with others unless you understand the implications.

---

## ↩️ 4. Unstaging Files

Sometimes you may accidentally add a file to the staging area.

Don't worry! You can remove it from staging without deleting the actual file.

### Unstage a specific file

```bash
git restore --staged filename.py
```

Removes the selected file from the staging area while keeping your changes in the working directory.

### Unstage all staged changes

```bash
git restore --staged .
```

Removes all staged changes from the staging area.

Your actual file modifications remain untouched.

---

## 🚫 5. Ignoring Files with .gitignore

Not every file in your project needs to be uploaded to GitHub.

For example:
- Python cache files
- Virtual environments
- Temporary files
- Environment variables
- Large generated files that you don't intend to track

This is where `.gitignore` comes in!

It tells Git which untracked files and folders to ignore.

### Create a .gitignore file

```bash
touch .gitignore
```

### Example .gitignore content

```gitignore
# Python cache files
__pycache__/
*.pyc

# Virtual environments
venv/
.venv/

# Jupyter Notebook checkpoints
.ipynb_checkpoints/

# Environment variables
.env

# Model files
*.pkl
*.h5
*.keras
```

You can add or remove patterns depending on your project.

**Important:** `.gitignore` only prevents untracked files from being added. It does not automatically stop tracking files that Git already tracks.

### Stop tracking a file but keep it locally

```bash
git rm --cached filename
```

### Stop tracking an entire folder

```bash
git rm -r --cached folder_name/
```

These commands remove files from Git's index while keeping them on your computer.

---

## 🗑️ 6. Removing Files from Git

What if you actually want to delete a tracked file from your project?

Git provides the `git rm` command.

### Remove a file

```bash
git rm filename.py
```

Removes the file from your working directory and stages its deletion.

### Remove a folder

```bash
git rm -r folder_name/
```

Removes the folder and its contents, staging the deletion.

Remember, these deletions become part of your repository history only after you commit them.

---

## 🔄 7. A Typical Staging and Committing Workflow

Let's put everything together!

Imagine you've created a new Python file called `analysis.py` and want to save it in Git.

Here's how you would do it:

**Step 1: Check the current status**

```bash
git status
```

First, see which files have been changed.

**Step 2: Stage your changes**

```bash
git add analysis.py
```

Tell Git that you want to include this file in your next commit.

**Step 3: Review your staged changes**

```bash
git diff --staged
```

Check what you're about to commit.

**Step 4: Create a commit**

```bash
git commit -m "Add data analysis script"
```

Your changes are now saved in the local Git history.

**Step 5: Check the status again**

```bash
git status
```

If everything has been committed, Git will usually report that your working tree is clean.

And that's it! You've successfully staged and committed your changes.

---

## 📋 Quick Reference

| Command | What it does |
|---|---|
| `git add filename` | Stages a specific file |
| `git add file1 file2` | Stages multiple files |
| `git add .` | Stages changes in the current directory |
| `git add -A` | Stages all repository changes |
| `git add -p` | Interactively stages selected changes |
| `git status` | Checks repository status |
| `git diff --staged` | Displays staged changes |
| `git commit -m "message"` | Creates a commit |
| `git commit` | Opens the editor for a commit message |
| `git commit --amend` | Modifies the previous commit |
| `git restore --staged filename` | Unstages a specific file |
| `git restore --staged .` | Unstages all staged changes |
| `git rm filename` | Removes a tracked file |
| `git rm -r folder/` | Removes a tracked folder |
| `git rm --cached filename` | Stops tracking a file but keeps it locally |

---

## 💡 A Few Things to Remember

- `git add` and `git commit` do different jobs. Adding stages your changes; committing saves them in Git history.
- Always run `git status` to see what's happening in your repository.
- Review your staged changes before committing.
- Write commit messages that explain what you actually changed.
- A commit is saved locally. To upload it to GitHub, you'll need `git push`.

---

## 🎯 What's Next?

You've now learned how to select, organize, and save your changes.

But what happens when you want to experiment with a new feature without affecting your main project?

That's where **Branching and Merging** comes in. Let's explore how Git helps you work on different versions of a project!