# 🌿 Branching and Merging in Git

Ever wanted to try something new in your project without messing up the code that already works?

That's exactly what Git branches are for!

Imagine you're working on a project, and everything is going well. Suddenly, you get an idea to add a new feature. Instead of making changes directly to your main project, you can create a separate branch, experiment with your ideas, and bring those changes back when you're happy with the result.

That's the beauty of branching in Git!

## 1. First, Let's See Our Branches

Before creating anything, let's check which branches already exist.

```bash
git branch
```

This displays all your local branches. The branch with an asterisk (`*`) is the one you're currently working on.

Want to see both local and remote branches?

```bash
git branch -a
```

## 2. Create Your Own Branch

Let's say you're building a website and want to add a login page.

Instead of making changes directly to `main`, create a new branch:

```bash
git branch feature-login
```

That's it! You've created a branch called `feature-login`.

One small thing to remember: creating a branch doesn't automatically switch you to it. You're still on your previous branch.

## 3. Switch to Another Branch

Now that we've created our branch, let's move into it.

```bash
git checkout feature-login
```

Git also provides a newer, simpler command:

```bash
git switch feature-login
```

Both commands switch you to the selected branch.

## 4. Create and Switch in One Step

Why use two commands when you can do it in one?

```bash
git checkout -b feature-login
```

Or, using the newer command:

```bash
git switch -c feature-login
```

These commands create the branch and switch to it immediately.

Pretty convenient, right?

## 5. Rename a Branch

Made a typo in your branch name? Or perhaps you want a more meaningful name?

No worries!

To rename your current branch:

```bash
git branch -m new-name
```

For example:

```bash
git branch -m login-page
```

To rename a different branch:

```bash
git branch -m old-name new-name
```

## 6. Bring Your Changes Together – Merging

This is where branching gets interesting!

Imagine you've finished building your login page in `feature-login`. Now you want those changes to become part of your main project.

That's what merging does. It combines changes from one branch into another.

First, move to the branch where you want the changes to appear:

```bash
git switch main
```

Now merge your feature branch:

```bash
git merge feature-login
```

And that's it! Git brings the changes from `feature-login` into `main`.

**A little reminder:** Always switch to the destination branch before running the merge command.

## 7. Clean Up Branches You No Longer Need

Once your feature is merged, you may not need that branch anymore.

To delete a local branch:

```bash
git branch -d feature-login
```

Git will normally allow this if the branch has already been merged.

What if you want to delete a branch that hasn't been merged?

```bash
git branch -D feature-login
```

Be careful with this one! It force-deletes the branch, potentially removing work that hasn't been merged elsewhere.

## 8. Share Your Branch on GitHub

Creating a branch on your computer doesn't automatically make it available on GitHub.

To upload it, use:

```bash
git push -u origin feature-login
```

The `-u` option sets up a connection between your local branch and the remote branch.

After that, you can simply use:

```bash
git push
```

to upload future changes from that branch.

## 9. Delete a Branch from GitHub

Finished with a branch and want to remove it from GitHub too?

Run:

```bash
git push origin --delete feature-login
```

Remember, this deletes the remote branch. It doesn't delete your local copy.

## 10. Explore Your Branch History

When you're working with multiple branches, it can sometimes get confusing to understand where your commits went.

This command makes things easier:

```bash
git log --oneline --graph --all
```

It displays your commit history in a graphical format, showing how different branches and commits are connected.

It's especially helpful when learning how merging works!

---

## ⚡ Quick Reference – Commands at a Glance

| Command | What it does |
|---|---|
| `git branch` | Shows local branches |
| `git branch -a` | Shows all branches |
| `git branch name` | Creates a new branch |
| `git switch name` | Switches to a branch |
| `git switch -c name` | Creates and switches to a branch |
| `git branch -m name` | Renames the current branch |
| `git merge name` | Merges another branch |
| `git branch -d name` | Deletes a local branch |
| `git branch -D name` | Force-deletes a local branch |
| `git push -u origin name` | Pushes a new branch to GitHub |
| `git push origin --delete name` | Deletes a remote branch |
| `git log --oneline --graph --all` | Displays branch history |

## 💡 Before You Move On...

Here are a few things worth remembering:

- Branches let you experiment without directly changing your main project.
- You can create as many branches as your project needs.
- Creating a branch and switching to a branch are two different things.
- Merging brings changes from one branch into another.
- Local branches and GitHub branches are separate until you push them.

## What's Next?

We've learned how to create branches, work independently, and bring everything together.

But what happens when something goes wrong? What if you accidentally delete a file, make unwanted changes, or want to undo a commit?

That's what we'll explore in the next guide: **Undoing Changes in Git!**