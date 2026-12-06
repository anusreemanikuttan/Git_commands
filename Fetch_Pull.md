# 🔄 Git Fetch vs Git Pull

### Want to get the latest changes from GitHub? First, understand these two commands!

Imagine you're working on a project on your computer. Meanwhile, someone makes changes to the same project on GitHub.

How do you get those updates?

Git gives us two commands for this: `git fetch` and `git pull`.

They may look similar, but there's an important difference.

## 1. What is Git Fetch?

`git fetch` downloads the latest updates from the remote repository without changing your current working files or merging those updates into your current branch.

In simple words, it lets you check what's new on GitHub without immediately bringing those changes into your project.

**Command:**

```bash
git fetch origin
```

Here, `origin` is the name of your remote repository.

After fetching, you can check the remote branches:

```bash
git branch -r
```

You can also compare your current branch with the remote one:

```bash
git log HEAD..origin/main --oneline
```

This shows commits available on `origin/main` that aren't in your current `HEAD` history.

## 2. What is Git Pull?

`git pull` downloads updates from the remote repository and integrates them into your current branch.

In simple words, it gets the latest changes and brings them into your local project.

**Command:**

```bash
git pull origin main
```

This fetches updates from the remote `main` branch and integrates them into your current branch.

Depending on your Git configuration, integration may happen through a merge or a rebase.

## 3. What's the Difference?

Here's the easiest way to remember:

| Git Fetch | Git Pull |
|---|---|
| Downloads remote updates. | Downloads and integrates remote updates. |
| Doesn't merge changes into your current branch. | Integrates changes into your current branch. |
| Lets you inspect updates first. | Brings updates into your branch. |
| Useful when you want to check changes before integrating them. | Useful when you're ready to integrate remote changes. |

## 4. A Practical Example

Let's say you're working on a project locally.

Your friend updates the README on GitHub.

You want to know what changed before bringing those changes into your project.

**Step 1: Fetch the updates**

```bash
git fetch origin
```

**Step 2: Check the differences**

```bash
git diff HEAD origin/main
```

This lets you inspect the differences between your current commit and the fetched remote branch.

**Step 3: Bring the changes into your branch**

If you're ready to integrate them using a merge:

```bash
git merge origin/main
```

Alternatively, you can use:

```bash
git pull origin main
```

## 5. When Should You Use Them?

**Use `git fetch` when:**
- You want to check whether someone has updated the GitHub repository.
- You want to review changes before bringing them into your project.
- You don't want to immediately change your current branch.

**Use `git pull` when:**
- You're ready to bring remote changes into your local branch.
- You want to update your local project with the latest remote changes.

## 💡 One More Thing!

You might have seen this command before:

```bash
git pull --rebase origin main
```

Unlike a regular pull that normally uses merge, this command integrates remote changes by replaying your local commits on top of the updated remote branch.

It's useful when you prefer a linear commit history.

## 🎯 Final Thought

Both commands help you stay updated with changes from GitHub.

Just remember:

- `git fetch` → Get the updates and inspect them.
- `git pull` → Get the updates and integrate them.

Knowing the difference gives you more control over how and when remote changes enter your local project!