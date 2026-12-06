# 📦 Git Stash – Saving Your Unfinished Work

### Not ready to commit? No problem. Put your changes aside for now!

Imagine you're working on a feature in your project. You've made several changes, but you're not ready to commit them yet.

Suddenly, you need to switch to another branch to fix something.

What happens to your unfinished work?

You could commit it, but what if it's not ready?

This is where `git stash` becomes useful.

## 1. What is Git Stash?

Git Stash temporarily saves your uncommitted changes and takes them out of your working directory.

Think of it as putting your unfinished work in a safe place so you can come back to it later.

The basic command is:

```bash
git stash
```

After running this command, your working directory becomes clean, allowing you to switch branches or work on something else.

## 2. How to Save Changes Using Git Stash

Let's say you've modified `app.py` and `README.md`, but you aren't ready to commit them.

First, check your changes:

```bash
git status
```

Now save them:

```bash
git stash
```

Git temporarily stores your changes.

You can check your status again:

```bash
git status
```

Your working directory should now be clean, provided there were no other changes that Git didn't stash.

## 3. How to Bring Your Changes Back

Finished with your other task? You can bring back your saved changes.

Use:

```bash
git stash pop
```

This restores your most recently stashed changes and removes that stash entry from the stash list.

## 4. What if You Don't Want to Remove the Stash?

Sometimes you may want to bring your changes back but also keep a copy in the stash.

Use:

```bash
git stash apply
```

The difference is simple:

- `git stash pop` → Restores changes and removes the stash entry if successfully applied.
- `git stash apply` → Restores changes but keeps the stash entry.

## 5. What if You Have Multiple Stashes?

You can save changes multiple times.

To see all your saved stashes:

```bash
git stash list
```

Example output:

```text
stash@{0}: WIP on main: Update README
stash@{1}: WIP on main: Modify app.py
stash@{2}: WIP on main: Add new feature
```

Each stash has its own reference.

To apply a particular stash:

```bash
git stash apply stash@{1}
```

To remove a particular stash:

```bash
git stash drop stash@{1}
```

## 6. Give Your Stash a Name

Instead of saving changes with a generic message, you can describe what you're working on.

Use:

```bash
git stash push -m "Your message"
```

Example:

```bash
git stash push -m "Work in progress on login page"
```

This makes it easier to identify your saved work later.

## 7. Delete All Saved Stashes

If you're sure you no longer need any of your saved stashes, use:

```bash
git stash clear
```

⚠️ Be careful! This removes all stash entries. You won't be able to recover them through Git's normal stash commands.

## 8. A Few Things to Remember

- `git stash` is useful when you aren't ready to commit.
- `git stash pop` brings back your latest saved changes.
- `git stash apply` restores changes without removing the stash entry.
- `git stash list` shows your saved stashes.
- `git stash drop` removes a particular stash.
- `git stash clear` removes all saved stashes.

By default, `git stash` saves changes to tracked files. Untracked files are not included unless you use:

```bash
git stash -u
```

## 🎯 Final Thought

You don't always have to commit every change immediately.

Sometimes you just need to put your work aside, finish something else, and come back later.

That's exactly what Git Stash is for!