# Merge and Rebase

## Concept Explanation
Both merge and rebase integrate changes from one line of work into another.

- **Merge** combines histories and preserves the branching structure.
- **Rebase** rewrites commits so they appear on top of another base, producing a cleaner linear history.

## Mental Model
Merge says: “combine these two roads where they meet.”
Rebase says: “replay my road as if it started later.”

Neither is universally better. The choice depends on whether you value explicit branch structure or a linear history.

## Examples
Merge a feature branch:

````bash
git switch main
git merge feature/login
````

Rebase a feature branch onto main:

````bash
git switch feature/login
git rebase main
````

## Common Mistakes
- Rebasing shared public history carelessly.
- Thinking rebase changes file content magically instead of replaying commits.
- Avoiding merge conflicts instead of learning to resolve them.
- Mixing merge and rebase without understanding why.

## Mini Exercises
1. Create two branches that modify the same line and trigger a conflict.
2. Merge them and resolve the conflict.
3. Repeat with rebase and observe the different history.
4. Explain when rebasing local feature branches is safe.
