# Branches and HEAD

## Concept Explanation
A branch is a movable pointer to a commit. `HEAD` tells Git what you currently have checked out.

Branches let you work on isolated lines of development without damaging the stable main line.

## Mental Model
A branch is not a whole copy of the project. It is more like a **named pointer** into history.

- `main` points to one commit
- `feature/login` points to another
- `HEAD` points to the branch or commit you are currently on

## Examples
Create and switch to a branch:

````bash
git switch -c feature/login
````

List branches:

````bash
git branch
````

Switch back:

````bash
git switch main
````

## Common Mistakes
- Thinking branches are expensive full copies.
- Working directly on `main` for everything.
- Confusing detached HEAD state with a normal branch checkout.
- Creating vague branch names that explain nothing.

## Mini Exercises
1. Create a feature branch and make one commit on it.
2. Switch back to `main` and verify the commit is not there yet.
3. Run `git branch` and identify the current branch.
4. Enter a detached HEAD state by checking out a commit, then explain what happened.
