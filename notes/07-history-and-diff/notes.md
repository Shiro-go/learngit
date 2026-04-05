# History and Diff

## Concept Explanation
Git history shows how a project evolved. Diff tools show exactly what changed between versions, branches, files, or working states.

This is essential for debugging, review, and understanding cause and effect.

## Mental Model
History answers **when and why**.
Diff answers **exactly what**.

Together they let you investigate change instead of guessing.

## Examples
Compact history view:

````bash
git log --oneline --graph --decorate
````

Show unstaged changes:

````bash
git diff
````

Show staged changes:

````bash
git diff --cached
````

Compare two commits:

````bash
git diff HEAD~1 HEAD
````

## Common Mistakes
- Only using `git status` and never reading `git diff`.
- Forgetting the difference between staged and unstaged diffs.
- Reading commit history without good commit messages.
- Treating history as decoration instead of a debugging tool.

## Mini Exercises
1. Make a change and inspect it with `git diff`.
2. Stage the change and inspect it with `git diff --cached`.
3. Create three commits and visualize them with `git log --oneline --graph`.
4. Compare the latest two commits and describe the difference.
