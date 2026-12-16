## Git Diff & Stashing

### 1. Comparing Versions (`git diff`)
* **Purpose**: Compares the **same file** across different points in time, not two separate files.
* **Reading Symbols**: `---` marks the first version (File A) and `+++` marks the second version (File B). Reversing comparison order flips these symbols.
* **Common Commands**:
  * `git diff --staged` — Compares staged changes against the last commit.
  * `git diff <commit1>..<commit2>` — Compares a file between two specific commits.
  * `git diff <branch1>..<branch2>` — Compares a file across two branches.

### 2. Shelving Work Temporarily (`git stash`)
* **Purpose**: Saves uncommitted changes on a temporary shelf so you can switch branches without losing progress.
* **Common Commands**:
  * `git stash` — Saves current working changes and cleans the working directory.
  * `git stash list` — Displays all saved stashes with their index numbers.
  * `git stash pop` — Restores the most recent stash and removes it from the shelf (works on the current or a different branch).
  * `git stash apply stash@{n}` — Applies a specific stash without deleting it from the list.

### 3. Time-Traveling in History (`git checkout`)
* **Inspect Past States**: Run `git checkout <commit-hash>` or `git checkout HEAD~2` (to step back two commits) to view older versions of your project.
* **Return to Active Work**: Run `git checkout master` (or your active branch name) to move `HEAD` back to the latest commit, or use `git reflog` to trace previous `HEAD` positions.
