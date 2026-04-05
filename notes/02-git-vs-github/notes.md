# Git vs GitHub

## Concept Explanation
Git and GitHub are related, but they are not the same thing.

- **Git** is the version control tool installed on your machine.
- **GitHub** is a hosting and collaboration platform built around Git repositories.

You can use Git entirely offline without GitHub.

## Mental Model
Think of Git as the **engine** and GitHub as the **garage + collaboration platform**.

- Git handles commits, branches, merges, diffs, and history.
- GitHub handles hosted repositories, pull requests, code review, issues, and sharing.

If Git disappeared, GitHub would have no engine.
If GitHub disappeared, Git would still work locally.

## Examples
Create a local repository:

````bash
git init
````

Add a remote hosted on GitHub:

````bash
git remote add origin https://github.com/username/project.git
````

## Common Mistakes
- Saying “GitHub command” for a Git command.
- Believing a project only exists after it is on GitHub.
- Confusing pull requests with Git itself.
- Assuming GitLab or Bitbucket require different Git knowledge.

## Mini Exercises
1. Write three things Git does locally.
2. Write three things GitHub adds on top.
3. Explain why `git commit` works without internet.
4. Add a fake `origin` remote to a test repository.
