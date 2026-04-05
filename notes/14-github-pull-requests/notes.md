# GitHub Pull Requests

## Concept Explanation
A pull request is a GitHub collaboration layer for proposing changes from one branch into another. It is not a Git command. It combines branch comparison, discussion, review, status checks, and merge actions.

## Mental Model
A pull request is a **review conversation around a branch diff**.

It answers:
- What changed?
- Why was it changed?
- Has someone reviewed it?
- Did tests pass?
- Should it merge now?

## Examples
Typical branch workflow:

````bash
git switch -c feature/auth-form
git add .
git commit -m "Build authentication form"
git push -u origin feature/auth-form
````

Then open a pull request on GitHub from `feature/auth-form` into `main`.

## Common Mistakes
- Opening giant pull requests that are hard to review.
- Using vague titles and descriptions.
- Ignoring failing checks.
- Merging without reading reviewer comments carefully.

## Mini Exercises
1. Push a feature branch to GitHub.
2. Draft a pull request title and description.
3. Review a diff and write two useful review comments.
4. Explain the difference between a branch, a commit, and a pull request.
