# Version Control

## Concept Explanation
Version control is a system for tracking changes to files over time. In software work, it lets you record meaningful snapshots, compare what changed, go back to older states, and collaborate without overwriting each other.

Git is a **distributed version control system**, which means every clone of a repository has the full history, not just the latest copy.

## Mental Model
Think of version control as a **time machine with labels**.

- Your project is the evolving object.
- Each commit is a named checkpoint.
- History is not just backup; it is explanation.
- Good history tells you **what changed, why it changed, and when it changed**.

Without version control, a project quickly turns into:
- `final.c`
- `final_real.c`
- `final_real_v2.c`
- `final_real_v2_fixed.c`

With Git, you keep one project and let history carry the evolution.

## Examples
````bash
git init
git add main.c
git commit -m "Add initial program"
````

Check history:

````bash
git log --oneline
````

## Common Mistakes
- Treating Git as only a backup system.
- Making giant commits that mix unrelated changes.
- Writing useless commit messages like `update` or `fix stuff`.
- Waiting too long before committing.

## Mini Exercises
1. Create a folder called `git-lab` and initialize it as a repository.
2. Create a file, commit it, modify it, then commit again.
3. Run `git log --oneline` and explain the history in one sentence.
4. Write one bad commit message and then rewrite it with a clearer one.
