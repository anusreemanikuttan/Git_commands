# 🏷️ Git Tags and Releases

### Give your important project versions a name!

Imagine you've been working on a project for weeks. You've finally completed the first version, and everything is working as expected.

A few months later, you add new features and release another version.

How do you identify these important milestones?

That's where Git Tags and GitHub Releases come in!

## 1. What are Git Tags?

A Git tag is a label attached to a specific commit.

It helps you mark important points in your project's history, such as:

- First working version
- Major updates
- Bug fixes
- Final project submission

For example, you might use `v1.0` for your first stable version.

## 2. How to Create a Tag

To create a simple tag:

```bash
git tag v1.0
```

This creates a tag for your current commit.

To see all your tags:

```bash
git tag
```

## 3. What is an Annotated Tag?

Git supports two common types of tags:

**Lightweight tag:** A simple label pointing to a commit.

```bash
git tag v1.0
```

**Annotated tag:** Stores additional information such as the tag creator, date, and a message.

```bash
git tag -a v1.0 -m "First stable release"
```

Annotated tags are generally useful for marking releases.

## 4. How to Push Tags to GitHub

Creating a tag locally doesn't automatically upload it to GitHub.

To push a particular tag:

```bash
git push origin v1.0
```

To push all your local tags:

```bash
git push origin --tags
```

## 5. How to Delete a Tag

Delete a local tag:

```bash
git tag -d v1.0
```

Delete a tag from GitHub:

```bash
git push origin --delete v1.0
```

## 6. What are GitHub Releases?

GitHub Releases provide a way to present important versions of your project to other people.

For example, you can create a release for:

- Version 1.0 – Initial project release
- Version 1.1 – Added new features
- Version 2.0 – Major improvements

You can also include release notes explaining what changed.

To create one:

1. Open your GitHub repository.
2. Find the Releases section.
3. Select **Create a new release**.
4. Choose or create a tag.
5. Add a release title and description.
6. Publish the release.

## 7. Git Tags vs GitHub Releases

| Git Tags | GitHub Releases |
|---|---|
| Labels for specific commits. | Announcements for project versions. |
| Created using Git commands. | Created through GitHub. |
| Mark important points in history. | Explain and share what changed. |

## 🎯 Final Thought

Tags help you identify important versions of your project, while GitHub Releases make those versions easier to share with others.

You don't need to create a new release for every small change. Save them for meaningful milestones!