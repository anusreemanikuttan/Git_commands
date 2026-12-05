# ☁️ Working with Remote Repositories

So far, we've learned how to create a Git repository, track files, and save changes using commits. But what if we want to upload our project to GitHub or get the latest changes from an online repository?

That's where **remote repositories** come in!

A remote repository is simply a version of your project hosted online, usually on platforms like GitHub. It helps you keep your code backed up, access it from different computers, and collaborate with other developers.

Let's explore the commands you'll use most often.

---

## 🔗 1. Connecting to a Remote Repository

Before uploading your project, you need to connect your local repository to its GitHub repository.

### Check your remote repositories

```bash
git remote
```

Displays the names of the remote repositories connected to your project.

### View remote URLs

```bash
git remote -v
```

Shows the URLs associated with your remote repositories.

### Add a remote repository

```bash
git remote add origin https://github.com/username/repository-name.git
```

Connects your local repository to GitHub.

Here, `origin` is simply the default name commonly used for the remote repository.

---

## 🚀 2. Uploading Changes to GitHub – Push

Once you've made changes and committed them locally, you'll probably want to upload them to GitHub.

That's exactly what `git push` does!

### Push changes to GitHub

```bash
git push origin main
```

Uploads your local commits to the `main` branch on GitHub.

### Push and set the upstream branch

```bash
git push -u origin main
```

This uploads your changes and connects your local branch with its remote counterpart.

The best part? Once the upstream is configured, you can simply use:

```bash
git push
```

No need to specify the remote and branch every time!

---

## 📥 3. Getting Updates from GitHub – Pull

Imagine you're working on a project from two different computers, or someone else has updated your GitHub repository.

How do you bring those changes into your local project?

Use `git pull`.

```bash
git pull origin main
```

Downloads the latest changes from the remote `main` branch and integrates them into your current branch.

### Pull using rebase

```bash
git pull --rebase origin main
```

This also downloads remote changes, but instead of creating a merge commit, it replays your local commits on top of the updated remote branch.

---

## 🔍 4. Downloading Updates Without Merging – Fetch

Sometimes, you may want to check what's changed on GitHub before bringing those changes into your local project.

That's when `git fetch` is useful.

### Fetch updates from GitHub

```bash
git fetch origin
```

Downloads the latest information from the remote repository without merging it into your current branch.

### Fetch from all remotes

```bash
git fetch --all
```

Fetches updates from all configured remote repositories.

### Remove outdated remote branch references

```bash
git fetch --prune
```

Removes remote-tracking references for branches that have been deleted from the remote repository.

### Pull vs Fetch – What's the difference?

This is a common beginner confusion, so remember it this way:

| `git fetch` | `git pull` |
|---|---|
| Downloads remote updates. | Downloads and integrates remote updates. |
| Doesn't merge changes into your current branch. | Usually merges changes into your current branch. |
| Lets you inspect updates first. | Brings updates into your current branch. |

---

## 🌿 5. Checking Remote Branches

When working on a project, you may come across multiple branches. These commands help you see which branches exist.

### View remote branches

```bash
git branch -r
```

Lists branches available on the remote repository.

### View all branches

```bash
git branch -a
```

Shows both local branches and remote-tracking branches.

### View branch tracking information

```bash
git branch -vv
```

Shows your local branches, their latest commits, and their upstream tracking information.

---

## 🛠️ 6. Managing Remote Repositories

Here are a few more commands that can help when you need to manage your remote connections.

### Change a remote URL

```bash
git remote set-url origin https://github.com/username/new-repository.git
```

Useful when you've changed your repository URL or want to connect to a different remote repository.

### Rename a remote

```bash
git remote rename origin upstream
```

Changes the remote name from `origin` to `upstream`.

### Remove a remote connection

```bash
git remote remove origin
```

Disconnects the remote repository from your local project. Don't worry, this doesn't delete your GitHub repository.

---

## 🗑️ 7. Deleting a Remote Branch

If you no longer need a particular branch on GitHub, you can delete it using:

```bash
git push origin --delete branch-name
```

Replace `branch-name` with the name of the branch you want to delete.

Be careful when using this command, especially when working with shared repositories.

---

## 📋 Quick Reference

| Command | What it does |
|---|---|
| `git remote` | Lists remote names |
| `git remote -v` | Shows remote URLs |
| `git remote add origin <URL>` | Connects a remote repository |
| `git push origin main` | Uploads commits to GitHub |
| `git push -u origin main` | Pushes and sets upstream |
| `git push` | Pushes to the configured upstream |
| `git pull origin main` | Downloads and integrates remote changes |
| `git pull --rebase origin main` | Pulls changes using rebase |
| `git fetch origin` | Downloads remote updates |
| `git fetch --all` | Fetches from all remotes |
| `git fetch --prune` | Removes stale remote branch references |
| `git branch -r` | Lists remote branches |
| `git branch -a` | Lists all branches |
| `git branch -vv` | Shows branch tracking information |
| `git remote set-url origin <URL>` | Changes the remote URL |
| `git remote rename origin upstream` | Renames a remote |
| `git remote remove origin` | Removes a remote connection |
| `git push origin --delete branch-name` | Deletes a remote branch |

---

## 💡 A Few Things Worth Remembering

- **Commit before pushing:** `git push` uploads commits, not simply every change in your working directory.
- **Check before pulling:** If you have uncommitted changes, make sure they won't interfere with the incoming updates.
- **Know your branch:** Run `git branch` to check which branch you're currently working on.
- **Don't panic if something goes wrong:** Git provides ways to recover from many common mistakes. We'll cover those in a separate guide!

---

## 🎯 What's Next?

Now that you know how to connect your local project to GitHub and keep it updated, let's explore **Branching and Merging**.

We'll learn how to work on separate branches, combine changes, and handle those sometimes-confusing merge conflicts!