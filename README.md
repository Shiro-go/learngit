# Git / GitHub Learning Roadmap Project

A structured documentation-style learning website for Git and GitHub.

## Goal

This project turns the Git and GitHub learning path into a reusable system with:

- an index page
- dedicated section pages
- one folder per concept
- one `notes.md` lesson per concept
- a reusable glassmorphism + neon glow interface

The roadmap inspiration comes from roadmap.sh's Git and GitHub roadmap, which highlights foundational topics such as version control, repositories, commits, branching, remotes, and collaboration. citeturn616674search0

## Project Structure

````text
.
├── index.html
├── style.css
├── script.js
├── sections/
│   ├── 01-foundations.html
│   ├── 02-local-workflow.html
│   ├── 03-branching-collaboration.html
│   └── 04-remotes-advanced.html
├── notes/
│   ├── 01-version-control/
│   │   └── notes.md
│   ├── 02-git-vs-github/
│   │   └── notes.md
│   ├── 03-installing-git/
│   │   └── notes.md
│   ├── 04-configuring-git/
│   │   └── notes.md
│   ├── 05-repositories-and-init/
│   │   └── notes.md
│   ├── 06-staging-and-commits/
│   │   └── notes.md
│   ├── 07-history-and-diff/
│   │   └── notes.md
│   ├── 08-ignore-and-clean/
│   │   └── notes.md
│   ├── 09-branches-and-head/
│   │   └── notes.md
│   ├── 10-merge-and-rebase/
│   │   └── notes.md
│   ├── 11-stash-and-restore/
│   │   └── notes.md
│   ├── 12-remotes-and-origin/
│   │   └── notes.md
│   ├── 13-push-pull-fetch/
│   │   └── notes.md
│   ├── 14-github-pull-requests/
│   │   └── notes.md
│   ├── 15-tags-and-releases/
│   │   └── notes.md
│   └── 16-rewriting-history-and-recovery/
│       └── notes.md
└── README.md
````

## Learning Sections

### 01. Foundations
- Version control
- Git vs GitHub
- Installing Git
- Configuring Git
- Repositories and `git init`

### 02. Local Workflow
- Staging and commits
- History and diff
- Ignore and clean

### 03. Branching and Collaboration
- Branches and HEAD
- Merge and rebase
- Stash and restore
- GitHub pull requests

### 04. Remotes and Advanced Use
- Remotes and origin
- Push / pull / fetch
- Tags and releases
- Rewriting history and recovery

## Design Philosophy

### Background
The page uses layered gradients:
- radial gradients for glow spots
- a linear gradient for the dark base

### Glassmorphism
The main glass surface system is based on:

````css
background: rgba(8, 24, 46, 0.58);
backdrop-filter: blur(14px);
border: 1px solid rgba(120, 200, 255, 0.22);
box-shadow: 0 0 20px rgba(24, 200, 255, 0.15);
````

### Color Logic
- `#63d6ff` = primary accent
- `#18c8ff` = stronger neon accent
- `#e8f7ff` = main readable text
- `#9ec6db` = muted supporting text
- `#06111f` and `#030a13` = dark foundation

Use **HEX** when you need a solid color.
Use **RGBA** when you need transparency, glow, or layered glass depth.

## JavaScript Features

- smooth scrolling for anchor navigation
- Intersection Observer for reveal-on-scroll animations
- hover glow enhancement for cards
- active navigation highlighting

## Reuse for Another Subject

To adapt this project for another roadmap:

1. keep the same `index.html`, `style.css`, and `script.js` structure
2. replace the section titles and concept links
3. create new `notes/<concept>/notes.md` folders
4. update hero text and learning path copy
5. preserve the glass design system for consistency across topics

## Suggested Next Improvement

Good next upgrades:
- render markdown notes into HTML pages automatically
- add a progress tracker using local storage
- add search across all concept pages
- add keyboard navigation between sections
