# Remotes and Origin

## Concept Explanation
A remote is a named reference to another repository location, often hosted on GitHub. The name `origin` is only a convention, not a special Git keyword.

Remotes let you exchange commits between local and hosted repositories.

## Mental Model
A remote is an **address book entry** for another copy of the same project.

- local repository = your current working copy and full history
- remote = another repository endpoint
- `origin` = the default nickname people commonly use for the primary remote

## Examples
View remotes:

````bash
git remote -v
````

Add origin:

````bash
git remote add origin https://github.com/username/project.git
````

Rename a remote:

````bash
git remote rename origin upstream
````

## Common Mistakes
- Thinking `origin` is built into Git.
- Forgetting which remote is fork source vs personal repository.
- Assuming adding a remote automatically uploads commits.
- Not verifying remote URLs before pushing.

## Mini Exercises
1. Add a remote called `origin` to a test repository.
2. Add another remote called `upstream`.
3. Run `git remote -v` and explain what each line means.
4. Rename one remote and verify the change.
