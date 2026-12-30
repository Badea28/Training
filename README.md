# Day 1: Terminal & Git Notes

## Terminal Commands
- `pwd` — Print working directory: shows the full path of the current folder.
- `ls` — list: shows the files and folders inside the current folder
- `cd` — change directory: move into a different folder
- `mkdir` — make directory: creates a new empty folder
- `touch` — creates a new empty file(or updates its timestamp if it already exists)
- `mv` — Move: moves a file/folder to a new location, or renames it when staying in the same folder
- `rm` — remove: deletes a file immediately without sending it to the recycle bin (`rm -r` deletes a folder and everything inside it).

## Git Commands
- `git status` — shows which branch and which files are modified, deleted, untracked, or staged to commit
- `git add` — moves the changes into the **staging area** so they are queued up for the next commit.
- `git commit -m "..."` - saves the staged changes as a permanent snapshot in your local Git history with a short description.
- `git diff` — shows the exact line-by-line edits made compared to the last staged/committed version.
- `git log --oneline` — displays past commits as a compact list (one commit ID and message per line).
- `git push` — uploads local commits from the computer to the remote repository on GitHub.