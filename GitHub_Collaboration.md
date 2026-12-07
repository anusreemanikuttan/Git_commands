# 🤝 GitHub Collaboration

### Git becomes even more useful when you start working with others!

So far, we've explored how to use Git for our own projects.

But what happens when you want to contribute to someone else's project? Or when multiple developers work on the same repository?

That's where GitHub collaboration features become important.

Let's understand some common concepts.

## 1. What is Forking?

Imagine you find an interesting project on GitHub and want to make some changes.

You probably don't have permission to directly modify the original repository.

A fork solves this problem.

A fork is a copy of someone else's repository under your own GitHub account.

You can experiment, make changes, and work independently without affecting the original project.

**How to fork a repository:**

1. Open the GitHub repository.
2. Click the **Fork** button.
3. Choose your GitHub account.
4. GitHub creates a copy under your account.

## 2. Clone Your Fork

After forking, you can download your copy to your computer.

```bash
git clone repository_url
```

Move into the project folder:

```bash
cd project-folder
```

Now you can work on the project locally.

## 3. Create a New Branch

Before making changes, it's a good practice to create a separate branch.

```bash
git switch -c feature-name
```

For example:

```bash
git switch -c improve-readme
```

Make your changes and commit them:

```bash
git add .
git commit -m "Improve project README"
```

## 4. Push Your Changes

Upload your branch to your fork on GitHub:

```bash
git push -u origin improve-readme
```

Your changes are now available in your GitHub repository.

## 5. What is a Pull Request?

A Pull Request (PR) is a request to merge your changes into another branch or repository.

For example, after improving someone's README, you can create a Pull Request asking the original project owner to review your changes.

**How to create a Pull Request:**

1. Open your fork on GitHub.
2. Click **Compare & pull request**.
3. Select the original repository as the base repository.
4. Select your fork and branch as the head repository.
5. Add a title and explain your changes.
6. Click **Create pull request**.

The project owner can review your changes and decide whether to merge them.

## 6. What Happens After Creating a Pull Request?

A Pull Request doesn't automatically change the original repository.

The project owner or someone with permission can:

- Review your code.
- Leave comments.
- Request changes.
- Approve the changes.
- Merge the Pull Request.

You may need to make additional commits if changes are requested.

## 7. Fork vs Clone vs Pull Request

These three terms are often confusing when you're starting with GitHub.

| Term | Meaning |
|---|---|
| Fork | Creates a copy of a repository under your GitHub account. |
| Clone | Downloads a repository to your computer. |
| Pull Request | Requests that your changes be reviewed and merged. |

## 🎯 Final Thought

GitHub isn't just a place to store your projects.

It's also a place where developers learn from each other, contribute to open-source projects, review code, and collaborate.

Understanding these features is a great first step towards contributing to real-world projects!