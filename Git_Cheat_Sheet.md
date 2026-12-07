# 📚 Git Cheat Sheet

### The Git commands you'll probably use again and again!

Don't remember every Git command? That's okay!

This cheat sheet brings together commonly used commands in one place, so you can quickly find what you need.

## 1. Getting Started

| Command | Purpose |
|---|---|
| `git --version` | Check Git version. |
| `git config --global user.name "Name"` | Set your username. |
| `git config --global user.email "email"` | Set your email. |
| `git init` | Initialize a repository. |
| `git clone repository_url` | Clone a repository. |

## 2. Working with Files

| Command | Purpose |
|---|---|
| `git status` | Check repository status. |
| `git add filename` | Stage a particular file. |
| `git add .` | Stage changes in the current directory. |
| `git diff` | View unstaged changes. |
| `git diff --staged` | View staged changes. |
| `git restore filename` | Discard unstaged changes in a file. |
| `git restore --staged filename` | Unstage a file. |

## 3. Committing Changes

| Command | Purpose |
|---|---|
| `git commit -m "message"` | Create a commit. |
| `git log` | View commit history. |
| `git log --oneline` | View compact commit history. |
| `git commit --amend` | Modify the most recent commit. |

## 4. Working with Branches

| Command | Purpose |
|---|---|
| `git branch` | List local branches. |
| `git branch branch-name` | Create a branch. |
| `git switch branch-name` | Switch branches. |
| `git switch -c branch-name` | Create and switch to a branch. |
| `git merge branch-name` | Merge another branch into the current branch. |
| `git branch -d branch-name` | Delete a merged local branch. |

## 5. Working with GitHub

| Command | Purpose |
|---|---|
| `git remote -v` | View remote repositories. |
| `git remote add origin URL` | Add a remote repository. |
| `git fetch origin` | Fetch remote updates. |
| `git pull origin main` | Pull updates from main. |
| `git push origin main` | Push local commits to main. |
| `git push -u origin branch-name` | Push a branch and set upstream. |
| `git remote set-url origin URL` | Change the remote URL. |

## 6. Undoing Changes

| Command | Purpose |
|---|---|
| `git restore filename` | Discard unstaged changes. |
| `git restore --staged filename` | Unstage changes. |
| `git reset --soft HEAD~1` | Undo the last commit but keep changes staged. |
| `git reset HEAD~1` | Undo the last commit but keep changes unstaged. |
| `git revert commit_id` | Create a commit that reverses another commit. |

## 7. Git Stash

| Command | Purpose |
|---|---|
| `git stash` | Temporarily save tracked changes. |
| `git stash -u` | Save tracked and untracked changes. |
| `git stash list` | View saved stashes. |
| `git stash pop` | Restore and remove the latest stash entry. |
| `git stash apply` | Restore without removing the stash entry. |
| `git stash drop` | Remove a stash entry. |
| `git stash clear` | Remove all stash entries. |

## 8. Tags

| Command | Purpose |
|---|---|
| `git tag` | List tags. |
| `git tag v1.0` | Create a lightweight tag. |
| `git tag -a v1.0 -m "message"` | Create an annotated tag. |
| `git push origin v1.0` | Push a particular tag. |
| `git push origin --tags` | Push all tags. |

## 9. Useful Troubleshooting Commands

| Command | Purpose |
|---|---|
| `git status` | Check what is happening. |
| `git fetch` | Check for remote updates. |
| `git log --oneline --all --graph` | View branch history. |
| `git stash list` | Check saved changes. |
| `git branch -vv` | View branches and tracking information. |
| `git check-ignore -v filename` | Find which rule ignores a file. |

---

## 💡 A Final Reminder

You don't have to memorize all these commands.

Start with the basics, practise them in your own repositories, and refer to this sheet whenever you need a quick reminder.

The more you use Git, the more familiar these commands will become.

Happy coding!