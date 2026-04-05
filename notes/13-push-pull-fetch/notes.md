# Push, Pull, Fetch

## Concept Explanation
These commands all talk to remotes, but they do different jobs.

- `git fetch` downloads remote changes without integrating them.
- `git pull` usually fetches and then merges or rebases.
- `git push` uploads your local commits to the remote.

## Mental Model
Think of them as separate transport actions:

- fetch = **download only**
- pull = **download + integrate**
- push = **upload**

This distinction matters because automatic integration can surprise you if you do not inspect incoming changes first.

## Examples
Download remote updates safely:

````bash
git fetch origin
````

Integrate remote branch updates:

````bash
git pull origin main
````

Publish your branch:

````bash
git push -u origin feature/login
````

## Common Mistakes
- Using `git pull` reflexively without understanding the merge or rebase result.
- Trying to push before committing.
- Forgetting `-u` on the first push of a new branch.
- Assuming fetch changed the current branch files.

## Mini Exercises
1. Run `git fetch` and inspect the remote-tracking branches.
2. Compare your branch to `origin/main` before pulling.
3. Push a new branch with upstream tracking.
4. Explain the difference between local branches and remote-tracking branches.
