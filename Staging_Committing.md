# 📦 Staging and Committing

Learn how to track files, prepare changes, and save them permanently in your Git commit history.

Git uses three main areas:

1. **Working Directory:** Where you create or modify files.
2. **Staging Area:** Where you prepare changes for your next commit.
3. **Repository:** Where committed changes are stored.

---

## 1. Add Files to the Staging Area

The `git add` command stages changes so they can be included in the next commit.

### Stage a specific file

```bash
git add filename.py
```

Stages only the specified file.

### Stage multiple files

```bash
git add file1.py file2.py
```

Stages multiple selected files.

### Stage all changes

```bash
git add .
```

Stages new, modified, and deleted files in the current directory and its subdirectories.

### Stage all changes in the repository

```bash
git add -A
```

Stages all changes across the repository, including files outside the current directory.

### Interactively stage changes

```bash
git add -p
```

Allows you to select individual sections (hunks) of changes to stage.

---

## 2. Check Staged Changes

Before committing, check which files are staged.

```bash
git status
```

View the actual staged changes:

```bash
git diff --staged
```

This helps you review what will be included in your next commit.

---

## 3. Commit Changes

A commit saves the staged changes as a snapshot in your repository's history.

### Create a commit

```bash
git commit -m "Your commit message"
```

Example:

```bash
git commit -m "Add data visualization exercises"
```

### Commit with a detailed message

```bash
git commit
```

Opens your configured text editor so you can write a longer commit message.

### Amend the previous commit

```bash
git commit --amend
```

Allows you to modify the most recent commit message or include additional staged changes.

To change only the previous commit message:

```bash
git commit --amend -m "Updated commit message"
```

**Note:** Amending changes the previous commit. Avoid amending commits that have already been shared with others unless you understand the implications.

---

## 4. Remove Files from the Staging Area

Sometimes you may accidentally stage a file. You can unstage it without deleting the actual file.

### Unstage a specific file

```bash
git restore --staged filename.py
```

### Unstage all staged files

```bash
git restore --staged .
```

These commands remove changes from the staging area while keeping them in your working directory.

---

## 5. Ignore Files Using .gitignore

The `.gitignore` file tells Git which untracked files and folders to ignore.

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

**Important:** `.gitignore` does not automatically stop tracking files that have already been committed.

To stop tracking an already tracked file while keeping it locally:

```bash
git rm --cached filename
```

To stop tracking an entire folder:

```bash
git rm -r --cached folder_name/
```

---

## 6. Remove Files from Git

### Remove a file from Git and your computer

```bash
git rm filename.py
```

Stages the file deletion and removes the file from your working directory.

### Remove a folder

```bash
git rm -r folder_name/
```

Removes the folder and its contents from the working directory and stages the deletion.

---

## 7. Commit Workflow Example

A typical Git workflow looks like this:

**Step 1:** Check the current status.

```bash
git status
```

**Step 2:** Stage your changes.

```bash
git add .
```

**Step 3:** Review staged changes.

```bash
git diff --staged
```

**Step 4:** Commit your changes.

```bash
git commit -m "Add new project files"
```

**Step 5:** Check the status again.

```bash
git status
```

Your changes are now saved in the local Git history.

---

## 📋 Quick Reference

| Command | Purpose |
|---|---|
| `git add filename` | Stage a specific file |
| `git add .` | Stage changes in the current directory |
| `git add -A` | Stage all repository changes |
| `git add -p` | Interactively stage selected changes |
| `git status` | Check repository status |
| `git diff --staged` | View staged changes |
| `git commit -m "message"` | Commit staged changes |
| `git commit --amend` | Modify the previous commit |
| `git restore --staged filename` | Unstage a file |
| `git restore --staged .` | Unstage all staged changes |
| `git rm filename` | Remove a tracked file |
| `git rm -r folder/` | Remove a tracked folder |
| `git rm --cached filename` | Stop tracking a file but keep it locally |

---

## 💡 Beginner Tips

- Always check `git status` before staging or committing.
- Review staged changes using `git diff --staged`.
- Write meaningful commit messages that describe what you changed.
- Use `.gitignore` to avoid accidentally committing virtual environments, cache files, and sensitive information.
- Remember that `git commit` saves changes locally. It does not automatically upload them to GitHub.

---

## 🚀 What's Next?

Move on to **Remote Repositories** to learn how to upload your commits to GitHub, download updates, and synchronize your local and remote repositories.