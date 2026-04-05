# Tags and Releases

## Concept Explanation
Tags mark important commits, usually version milestones like `v1.0.0`. Git tags are part of Git itself. Releases are usually a GitHub platform layer built around those tags, often with notes and downloadable assets.

## Mental Model
A tag is a **named milestone marker** in history.
A release is a **published package story** built around that marker.

## Examples
Create an annotated tag:

````bash
git tag -a v1.0.0 -m "Release version 1.0.0"
````

List tags:

````bash
git tag
````

Push tags:

````bash
git push origin --tags
````

## Common Mistakes
- Using lightweight tags without understanding the difference.
- Forgetting to push tags after creating them locally.
- Treating releases and tags as the same feature.
- Tagging unstable commits carelessly.

## Mini Exercises
1. Create a test tag on a repository.
2. Inspect its details with `git show <tag>`.
3. Create a second version tag after another commit.
4. Explain why tags are useful for deployments and changelogs.
