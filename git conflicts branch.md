# Git Branches, Merging, and Resolving Conflicts

## 1. Core Concepts
* **Branches as Timelines:** A branch acts like an independent timeline, allowing multiple developers to work on different features (e.g., `navbar`, `footer`) simultaneously without affecting the main codebase (`master` or `main`).
* **The `HEAD` Pointer:** `HEAD` is a reference pointer inside the `.git` folder that indicates which branch and commit you are currently viewing or working on.

---

## 2. Branching Commands
* **Check status & list branches:**
  ```bash
  git status
  git branch
  ```
  *(An asterisk `*` indicates the currently active branch.)*

* **Create a new branch:**
  ```bash
  git branch <branch-name>
  ```
* **Switch to an existing branch:**
  ```bash
  git checkout <branch-name>
  # OR (modern alternative)
  git switch <branch-name>
  ```
* **Create and switch to a new branch in one step (Shortcuts):**
  ```bash
  git checkout -b <branch-name>
  # OR
  git switch -c <branch-name>
  ```
* **Delete a branch (after merging):**
  ```bash
  git branch -d <branch-name>
  ```
* **View compact commit & branch history:**
  ```bash
  git log --oneline
  ```

---

## 3. Merging Branches
To combine changes from a feature branch into your main branch, **first switch to the receiving branch** (e.g., `master`):

```bash
git checkout master
git merge <branch-name>
```
* **Fast-Forward Merge:** Occurs when the main branch has no new commits since the feature branch was created.
* **Three-Way (Non-Fast-Forward) Merge:** Occurs when both the main branch and the feature branch have new commits. If changes are in different files, Git merges them automatically and prompts for a merge commit message.

---

## 4. Resolving Merge Conflicts
A **merge conflict** happens when two branches modify the **exact same lines in the same file** and Git cannot automatically decide which version to keep.

### Conflict Markers in Code
```text
<<<<<<< HEAD
Code from your current branch (e.g., master)
=======
Code from the incoming branch (e.g., footer)
>>>>>>> footer
```

### Step-by-Step Resolution
1. **Open the conflicted file** in your editor (VS Code offers quick buttons: *Accept Current Change*, *Accept Incoming Change*, *Accept Both*, or *Resolve in Merge Editor*).
2. **Edit the code** to keep the desired changes and **delete all conflict markers** (`<<<<<<<`, `=======`, `>>>>>>>`).
3. **Stage and commit** the resolved file to complete the merge:
   ```bash
   git add <file-name>
   git commit -m "Resolved merge conflict"
   ```
   cammands
