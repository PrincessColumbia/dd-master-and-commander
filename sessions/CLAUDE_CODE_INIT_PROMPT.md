# Claude Code Prompt: Initialize dd-master-and-commander GitHub Repo

## What You're Doing

Setting up a new public GitHub repository called `dd-master-and-commander` and pushing an initial commit with all current project files. This is the design documentation repository for an independent game project -- Dragon's Daughter: Master and Commander.

## Prerequisites

Before running this, confirm:
- [ ] Git is installed and configured with your GitHub credentials
- [ ] You have a GitHub account and are logged in via CLI (`gh auth login`) or have SSH keys configured
- [ ] The zip file `dd-master-and-commander-repo.zip` has been extracted to a location you know

## Steps

### 1. Create the GitHub repo

Using GitHub CLI:
```bash
gh repo create dd-master-and-commander --public --description "Game design documentation for Dragon's Daughter: Master and Commander -- a 4X MMO strategy game set in the Dragon's Daughter universe" --clone
```

Or manually at github.com/new:
- Repository name: `dd-master-and-commander`
- Description: `Game design documentation for Dragon's Daughter: Master and Commander -- a 4X MMO strategy game set in the Dragon's Daughter universe`
- Visibility: Public
- Do NOT initialize with README (we have one already)

### 2. Copy project files into the cloned repo

Copy the contents of the extracted zip into the cloned repo folder. The structure should look like:

```
dd-master-and-commander/
├── README.md
├── CONTRIBUTING.md
├── .gitignore
├── obsidian-notes/
├── docs/
├── previews/
├── assets/
└── sessions/
```

### 3. Initial commit and push

```bash
cd dd-master-and-commander
git add .
git commit -m "Initial commit: design documentation session 01

- Complete ten-species playable roster with commander pathways
- Three-era server structure (Colonial, Post-War, Post-Overtures)
- Three secret organizations (Archivists, SAI Cabal, Hidden Matrons)
- Core mechanics documentation (seed stations, Station Compact/Threshold, dark path, game over conditions, ships, battle pass)
- Factions overview
- Obsidian vault notes with cross-linking
- Session 01 persistence file
- Species preview files (Satask, Tavesh)"

git push origin main
```

### 4. Verify

- Open the repo on GitHub and confirm all files are present
- Check the README renders correctly
- Confirm repo is public

## After Setup

Once the repo is live, add the GitHub URL to the project persistence file and note it in the next session's reconstruction state.

Suggested topics file for next Claude Code session with this repo:
- Set up branch protection on main
- Consider adding GitHub Issues templates for design threads
- Consider adding a GitHub Project board for tracking open design items

## Notes

- The `docs/` folders are currently empty placeholders -- they will be populated when the formal GDD draft session happens
- The `assets/` folder is empty -- art direction and concept notes go here when that work begins
- The `.obsidian/` config folder is gitignored for personal workspace files but shared config files are preserved
- The `sessions/` folder will accumulate persistence files from future design sessions
