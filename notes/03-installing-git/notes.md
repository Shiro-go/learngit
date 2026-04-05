# Installing Git

## Concept Explanation
Before using Git, you need the Git executable installed locally. Installation gives you the `git` command line tool that shells, editors, and GUI clients rely on.

On Linux, Git is often installed through the package manager. On macOS and Windows, installers are common.

## Mental Model
Installation is not the workflow itself. It is the **foundation layer**.

If the `git` command is not available, every later step breaks:
- no repository creation
- no commits
- no branching
- no remote sync

## Examples
Check whether Git is available:

````bash
git --version
````

Install on Debian/Ubuntu:

````bash
sudo apt update
sudo apt install git
````

Install on Arch:

````bash
sudo pacman -S git
````

## Common Mistakes
- Installing Git but not reopening the terminal.
- Confusing Git installation with GitHub Desktop installation.
- Forgetting to verify with `git --version`.
- Using very old system images with outdated Git versions.

## Mini Exercises
1. Install Git on your machine.
2. Verify the installed version.
3. Open a new terminal and verify the command still works.
4. Find where the Git binary is located using `which git` or `where git`.
