# ↩️ Undoing Changes in Git

### Made a mistake in Git? Don't panic. There's usually a way back!

We've all been there. You modify a file and realize it was a mistake. You stage the wrong changes, or perhaps you make a commit that you didn't intend to make.

The good news? Git provides several commands to help you undo changes.

In this guide, we'll explore how to undo changes at different stages of the Git workflow.

---

## 📌 1. Understanding the Different Stages

Before learning how to undo changes, let's understand where your changes are.

| Stage | Meaning |
|---|---|
| Working Directory | You've modified files but haven't staged them. |
| Staging Area | You've added changes using `git add`. |
| Local Repository | You've saved changes using `git commit`. |
| Remote Repository | You've pushed commits to GitHub. |

The command you use to undo something depends on which stage your changes have reached.

---

## 📝 2. Undo Changes in the Working Directory

Imagine you've modified a file but haven't staged it yet.

You decide that you don't want those modifications anymore.

Use:

```bash
git restore filename
```

**Example:**

```bash
git restore README.md
```

This restores `README.md` to its last committed version.

**When to use it:** When you've modified a file but haven't staged it and want to discard those changes.

⚠️ **Be careful!** Your uncommitted modifications to that file will be permanently discarded.

---

## 📦 3. Unstage a File

Suppose you accidentally staged a file using:

```bash
git add README.md
```

But you don't want it in the next commit.

You don't need to delete the file or undo its modifications.

Simply run:

```bash
git restore --staged filename
```

**Example:**

```bash
git restore --staged README.md
```

This removes the file from the staging area but keeps your actual modifications in the working directory.

**When to use it:** When you've staged a file by mistake but still want to keep editing it.

---

## 🗑️ 4. Discard All Unstaged Changes

What if you've modified several files and want to discard all their unstaged changes?

Use:

```bash
git restore .
```

The dot (`.`) represents the current directory and its contents.

This restores tracked files to their last committed versions.

⚠️ This permanently discards unstaged modifications. It does not unstage files that are already staged.

---

## 🔙 5. Undo the Last Commit but Keep Your Changes

Imagine you've made a commit but realize you forgot something.

You want to undo the commit while keeping your changes.

Use:

```bash
git reset --soft HEAD~1
```

**What happens?**

- The last commit is removed from your current branch history.
- Your changes remain in the staging area.
- You can make additional changes and commit again.

**When to use it:** When you want to redo your last commit without losing your work.

---

## 🔄 6. Undo the Last Commit and Unstage Changes

What if you want to undo the last commit and move its changes back to the working directory?

Use:

```bash
git reset HEAD~1
```

This is equivalent to:

```bash
git reset --mixed HEAD~1
```

**What happens?**

- The last commit is removed from your current branch history.
- Your changes are kept.
- Your changes are moved out of the staging area.

You can edit the files, stage them again, and create a new commit.

---

## 🚫 7. Undo a Commit Using Revert

Sometimes you've already pushed a commit to GitHub.

You want to undo its changes without rewriting the existing commit history.

This is where `git revert` comes in.

```bash
git revert commit_id
```

**Example:**

```bash
git revert a1b2c3d
```

Git creates a new commit that reverses the changes introduced by the specified commit.

**When to use it:** When you want to undo a commit that has already been shared with others.

💡 Unlike `git reset`, `git revert` preserves the existing commit history.

---

## 🔍 8. How to Find a Commit ID

Before reverting a particular commit, you need its commit ID.

Use:

```bash
git log --oneline
```

Example output:

```text
a1b2c3d Update README
e4f5g6h Add branching guide
i7j8k9l Initial commit
```

The short combination of letters and numbers at the beginning of each line is the commit ID.

You can use it with `git revert`.

---

## ⚖️ 9. Git Reset vs Git Revert vs Git Restore

These commands may look similar, but they serve different purposes.

| Command | Purpose |
|---|---|
| `git restore filename` | Discards unstaged file modifications. |
| `git restore --staged filename` | Removes a file from staging. |
| `git reset --soft HEAD~1` | Undoes the last commit but keeps changes staged. |
| `git reset HEAD~1` | Undoes the last commit but keeps changes unstaged. |
| `git revert commit_id` | Creates a new commit that reverses an earlier commit. |

### 💡 Remember:

- **restore** → Undo file changes.
- **reset** → Move the current branch back to an earlier commit.
- **revert** → Create a new commit to reverse an earlier commit.

---

## ⚠️ A Few Things to Remember

1. Be careful when using `git restore` because it can permanently discard uncommitted changes.
2. Avoid using `git reset --hard` unless you fully understand its consequences. It can permanently remove uncommitted work.
3. Prefer `git revert` when undoing commits that have already been pushed and shared.
4. Before undoing anything, check your repository status:

```bash
git status
```

---

## 🚀 Quick Reference

| Situation | Command |
|---|---|
| Discard changes in a file | `git restore filename` |
| Unstage a file | `git restore --staged filename` |
| Discard all unstaged changes | `git restore .` |
| Undo last commit, keep staged changes | `git reset --soft HEAD~1` |
| Undo last commit, keep unstaged changes | `git reset HEAD~1` |
| Reverse an earlier commit | `git revert commit_id` |
| View commit history | `git log --oneline` |

---

## 🎯 What's Next?

Now that you know how to undo changes, let's explore something equally useful:

**Git Troubleshooting – Understanding and Fixing Common Git Errors.**

Because knowing Git commands is one thing, but knowing how to fix things when they go wrong is another!