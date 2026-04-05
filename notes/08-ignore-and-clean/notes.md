# Ignore and Clean

## Concept Explanation
Not every file belongs in version control. Build artifacts, secrets, local editor state, and OS junk should usually stay out of Git.

Use `.gitignore` to define patterns for files Git should ignore.

## Mental Model
Your repository should track **source truth**, not machine noise.

Good repositories keep:
- source code
- intentional config
- documentation

They avoid:
- binaries
- cache
- temporary files
- local secrets

## Examples
Typical `.gitignore`:

````gitignore
node_modules/
.env
*.log
dist/
__pycache__/
````

Preview untracked cleanup:

````bash
git clean -n
````

Actually remove untracked files:

````bash
git clean -f
````

## Common Mistakes
- Committing `.env` files.
- Adding ignore rules after sensitive files were already tracked.
- Using `git clean -f` without previewing.
- Ignoring too broadly and accidentally hiding important files.

## Mini Exercises
1. Create a `.gitignore` for a language you use.
2. Add a fake `.env` file and verify that Git ignores it.
3. Create junk files, preview cleanup with `git clean -n`, then remove them.
4. Explain why `.gitignore` does not automatically untrack files already committed.
