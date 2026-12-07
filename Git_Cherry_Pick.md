# 🍒 Git Cherry-Pick

### Sometimes you don't need the whole branch. You just need one commit!

Imagine you're working on two branches:

- `main`
- `feature`

You've made several commits in the `feature` branch.

One of those commits fixes an important bug, and you want that particular fix in `main`.

But you don't want to merge the entire feature branch.

What can you do?

Use `git cherry-pick`!

## 1. What is Git Cherry-Pick?

Cherry-pick allows you to take a specific commit from one branch and apply its changes to another branch.

In simple words, you can select the commit you need instead of merging everything.

## 2. How Does It Work?

Imagine your commit history looks like this:

```text
main:
A --- B

feature:
A --- B --- C --- D
```

Suppose commit `C` contains a bug fix that you need in `main`.

You can cherry-pick commit `C` without merging the entire feature branch.

After cherry-picking:

```text
main:
A --- B --- C'

feature:
A --- B --- C --- D
```

Notice that `C'` is a new commit containing the changes from `C`. It has a different commit ID.

## 3. How to Use Git Cherry-Pick

First, switch to the branch where you want the changes.

For example:

```bash
git switch main
```

Find the commit ID:

```bash
git log --oneline feature
```

Example:

```text
a1b2c3d Add login page
e4f5g6h Fix navigation bug
i7j8k9l Update styling
```

Suppose you want the navigation bug fix.

Run:

```bash
git cherry-pick e4f5g6h
```

Git applies that commit's changes to your current branch and creates a new commit.

## 4. What if a Conflict Occurs?

Sometimes the changes in the selected commit may conflict with your current branch.

If that happens:

1. Open the conflicting files.
2. Resolve the conflicts.
3. Save the files.
4. Stage the resolved files.

```bash
git add filename
```

Continue the cherry-pick:

```bash
git cherry-pick --continue
```

If you decide not to continue, you can cancel the operation:

```bash
git cherry-pick --abort
```

## 5. When Should You Use It?

Cherry-pick is useful when:

- You need a specific bug fix from another branch.
- You want to move a small improvement without merging an entire branch.
- You need to apply a particular commit to multiple branches.

## 6. Cherry-Pick vs Merge

| Cherry-Pick | Merge |
|---|---|
| Applies selected commits. | Integrates the histories of branches. |
| Useful when you need specific changes. | Useful when you want to bring a branch's work together. |
| Creates new commits for the selected changes. | Combines branch histories. |

## 🎯 Final Thought

You don't always need to merge an entire branch to get something useful from it.

Sometimes, picking just one commit is enough. That's exactly what cherry-pick does!