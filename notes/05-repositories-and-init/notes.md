# Repositories and git init

## Concept Explanation
A Git repository is a project directory with a hidden `.git` folder that stores metadata, objects, refs, configuration, and commit history.

Running `git init` transforms a normal folder into a Git repository.

## Mental Model
A repository is **your project plus Git memory**.

- regular files = your working project
- `.git/` = Git’s tracking brain

If the working tree is the visible project, the `.git` directory is the internal state engine.

## Examples
Initialize a repository:

````bash
mkdir demo-repo
cd demo-repo
git init
````

Check repository state:

````bash
git status
````

## Common Mistakes
- Deleting `.git` by accident.
- Running `git init` in the wrong folder.
- Thinking a repository must already contain files.
- Tracking generated files too early before defining `.gitignore`.

## Mini Exercises
1. Create an empty repo and inspect the new `.git` directory.
2. Add a file and run `git status`.
3. Create a nested folder and think about which directory should be the repo root.
4. Initialize two separate repositories and explain why their histories are independent.
