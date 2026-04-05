# Configuring Git

## Concept Explanation
Git configuration defines who you are and how Git behaves. The most important early settings are your name, email, default editor, and default branch naming.

Configurations can live at different levels:
- system
- global (your user account)
- local (inside one repository)

## Mental Model
Configuration is your **environment contract** with Git.

It answers:
- Who is making commits?
- Which text editor opens for messages?
- Which defaults should apply everywhere?
- Which rules should only apply in one repository?

## Examples
Set your identity globally:

````bash
git config --global user.name "Shiro"
git config --global user.email "you@example.com"
````

Set default branch name:

````bash
git config --global init.defaultBranch main
````

List current settings:

````bash
git config --list
````

## Common Mistakes
- Forgetting to set `user.name` and `user.email`.
- Setting a local config when you meant to set a global one.
- Not knowing why commit authorship looks wrong.
- Forgetting that local repo settings override global settings.

## Mini Exercises
1. Set your name and email globally.
2. Change your default branch name to `main`.
3. Configure your preferred editor.
4. Compare `git config --list` before and after your changes.
