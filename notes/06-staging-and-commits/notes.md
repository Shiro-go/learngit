# Staging and Commits

## Concept Explanation
Git separates your work into three major states:
- working directory
- staging area (index)
- commit history

The staging area lets you choose exactly what goes into the next commit.

## Mental Model
Think of it like packing a shipment.

- working directory = everything on your desk
- staging area = items selected for the box
- commit = sealed shipment with a label

This is why Git does not commit every modified file automatically.

## Examples
Stage one file:

````bash
git add main.c
````

Stage everything:

````bash
git add .
````

Commit staged changes:

````bash
git commit -m "Implement file parser"
````

See state clearly:

````bash
git status
````

## Common Mistakes
- Using `git add .` without understanding what got staged.
- Committing unrelated changes together.
- Forgetting that modified files are not committed until staged.
- Treating commit messages as an afterthought.

## Mini Exercises
1. Modify two files but stage only one.
2. Commit the staged file and inspect what remains unstaged.
3. Create two focused commits instead of one large commit.
4. Rewrite a vague commit message into a precise one.
