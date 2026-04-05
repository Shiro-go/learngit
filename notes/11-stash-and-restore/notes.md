# Stash and Restore

## Concept Explanation
`git stash` temporarily stores uncommitted changes so you can switch context without committing unfinished work.

`git restore` helps discard or recover file contents from different states.

## Mental Model
Stash is a **temporary shelf**, not long-term storage.
Restore is a **state retrieval tool**.

Use stash when you need to pause.
Use restore when you need to reset or recover file content.

## Examples
Stash work:

````bash
git stash push -m "WIP parser cleanup"
````

List stashes:

````bash
git stash list
````

Apply latest stash:

````bash
git stash pop
````

Restore a file from HEAD:

````bash
git restore main.c
````

## Common Mistakes
- Using stash as permanent storage.
- Forgetting what a stash contains.
- Restoring files without checking what will be lost.
- Piling up anonymous stashes with no message.

## Mini Exercises
1. Make unfinished changes and stash them with a message.
2. Switch branches and return later.
3. Reapply the stash and confirm the files come back.
4. Modify a file and use `git restore` to discard the local change.
