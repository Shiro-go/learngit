# Rewriting History and Recovery

## Concept Explanation
Git gives you powerful tools to fix mistakes:
- `git commit --amend`
- `git reset`
- `git revert`
- `git restore`
- `git reflog`

Some commands rewrite history. Others preserve history while undoing effects.

## Mental Model
You need two separate mental buckets:

1. **Rewrite history** when the history is still private or local.
2. **Recover safely** when the history is shared and should remain auditable.

`reflog` is your emergency trail. Even after moving branch pointers, it often remembers where they used to be.

## Examples
Amend the latest commit:

````bash
git commit --amend -m "Refine parser initialization"
````

Move branch pointer back one commit but keep changes staged:

````bash
git reset --soft HEAD~1
````

Create a reversing commit safely:

````bash
git revert HEAD
````

Inspect recent HEAD movement:

````bash
git reflog
````

## Common Mistakes
- Force-pushing rewritten shared history without coordination.
- Using `reset --hard` casually.
- Forgetting that `revert` adds a new commit instead of deleting history.
- Panicking before checking `git reflog`.

## Mini Exercises
1. Make a commit and amend its message.
2. Create two commits, then undo one with `git revert`.
3. Use `git reset --soft` and inspect the staging area.
4. Run `git reflog` and identify previous HEAD positions.
