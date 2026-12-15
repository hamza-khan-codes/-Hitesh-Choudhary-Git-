# The BIGGEST Git Mistake Every Intern Makes (And How to Fix It!)

## Summary
This tutorial demonstrates how to recover when you **accidentally commit code to the `master` (or `main`) branch instead of a feature branch**.

### Step-by-Step Recovery Workflow
1. **Inspect the History:** Run `git log --oneline -n` to view the misplaced commits on `master` and copy their commit hashes.
2. **Switch to the Feature Branch:** Move to your intended branch using `git checkout feature`.
3. **Copy the Commits Over:** Use `git cherry-pick <commit-hash>` to apply those commits onto the feature branch, strictly going from **oldest to newest**.
4. **Clean Up Master:** Switch back to `master` and run `git reset --hard HEAD~n` (where `n` is the number of accidental commits) to remove them and restore `master` to its original state.

---

## Git Commands Cheat Sheet

| Command | Description |
| :--- | :--- |
| `git init` | Initializes a new Git repository in the project folder. |
| `git add .` | Stages all newly created or modified files for the next commit. |
| `git commit -m "<message>"` | Saves staged changes to the repository history with a descriptive message. |
| `git checkout -b feature` | Creates a new branch named `feature` and switches to it. |
| `git checkout master` | Switches back to the `master` branch. |
| `git log --oneline --all --graph` | Displays a compact, visual graph of all branches and commit histories. |
| `git log --oneline -3` | Lists the last 3 commits in a single-line format to copy their commit hashes. |
| `git cherry-pick <commit-hash>` | Copies a specific commit into your current branch (apply **oldest-first**). |
| `git reset --hard HEAD~3` | Moves `HEAD` back by 3 commits and discards those changes from `master`. |

---

## Full English Transcript

### 00:00 – Introduction to Real-World Git Situations
Look, I only like making videos in two cases. First, when I’ve learned something very interesting and feel it would be great to simplify and present it. Second, when I get frustrated thinking, "Everyone should know this—how can you miss such a basic foundation?" This video is the second case. If you are doing an internship or starting your first job, how will you manage if your Git foundations are weak?

I’m not saying you don’t know the basics—you lack *situational* foundations. You’ve watched tutorials, mine or someone else's, and learned how `add` works, how `commit` works, how branches are created, and a bit of the internals, which is great. What you missed are the "mess-ups" (*kaand*). There isn't a single intern or developer who hasn't messed up in Git, and they learn a lot while fixing those mistakes. So that you don't make these mistakes at a company, I'm starting this series—or long-form videos, whatever you want to call it—to teach you how to mess up in Git and how to safely get out of it, including the utilities, tools, and workflows involved.

Welcome to this unique series born out of frustration, because I want more people to understand these Git situations and recover from them on their own while following good standards. Learning AI and other tools is great, but you will only stay in control of your codebase if you can manage things through Git and commits. This is very basic yet foundational, especially in India where people usually encounter these situations for the first time on the job. Before starting, the comment target for this video is just 100 comments. I built a personalized tool to easily scroll through, read, and reply to every single comment. Your comments will decide what future videos get made, so definitely let me know if you're enjoying this and what topics you want next.

### 02:34 – Setting Up the Workspace & Repository
Let's move to the screen. We are inside a new folder named `git-situation` where we will recreate common Git scenarios. First, let's create a folder for one of the most common mistakes almost everyone makes: the "wrong branch mess-up." It's not an official textbook term, just something you all do. I’ll name the folder `wrong-branch` and open the integrated terminal right here.

Inside, I'll create an `index` file—it doesn't matter what type—and write "Chai aur Code" inside. Now let's initialize the repository with `git init`, stage the file with `git add`, and make our initial commit. Great, the commit is done and our main branch is set up.

### 04:12 – The Mistake: Committing to the Master Branch
Now enters the intern. The intern is asked to build a login feature. Confident that they know Git, the intern immediately checks out and creates a new branch named `feature` (or `feature/login`). Then, the intern thinks, "Let me take a look at the main repository branch to see how things are structured." So, they run `git checkout master`. They study the patterns and coding style on `master`, and then start coding—forgetting they are still on `master`.

First, they create a new login page, add some text, run `git add`, and commit it with the message `"Add login page"`. Next, they work on API integration, stage it, and commit with `"Add API integration"`. Finally, they add authentication tokens, stage the file, and commit with `"Add auth token"`.

### 07:18 – Realizing the Error & Checking Git Logs
Thinking all their work is finished, the intern decides to check the repository status and logs—something people usually forget to run until the end. They run `git log --oneline --all --graph`. Suddenly, they see the disaster: the `feature` branch is sitting way back at the initial commit, while the login page, API integration, and auth token commits all went straight onto the `master` branch!

This is the number-one classic mistake. Usually, people panic, manually copy-paste their code into a temporary notepad file, reset the branch, and paste everything back. While that might work for brand-new files, if you modified existing code on the main page, extracting those changes manually is a huge headache.

Instead, this situation is very easy to handle properly. First, check how many commits ahead you went—here, it's three commits (it could be four or six). Run `git log --oneline -3` to get a clean list of just those three commits. Copy those three commit hashes and paste them into a temporary scratchpad file so you have them handy.

### 09:12 – Switching to the Correct Feature Branch
Next, switch to your `feature` branch—at least know which branch you're on now! This is why I prefer doing Git work in a customized terminal (like Zsh) that clearly displays the active branch name in the prompt. Run `git checkout feature` to move onto your feature branch.

### 10:14 – Using Git Cherry-Pick to Move Commits
Now, we need to cherry-pick those commits using `git cherry-pick`. A common mistake people make with cherry-picking is grabbing the commits from top to bottom as they appear in the log. **Never do that.** Cherry-picking must always be done in **reverse order—oldest commit first**.

While inside the `feature` branch, run `git cherry-pick <oldest-commit-hash>`. Then cherry-pick the second commit, and finally the newest commit. All three commits are now safely copied onto the `feature` branch.

### 11:06 – Cleaning Up Master with Git Reset Hard
Now let's switch back to `master` using `git checkout master`. If you check the log graph right now, `feature` has the commits, but `master` (`HEAD`) is still holding onto those three extra commits.

To clean up `master`, we just need to move `HEAD` back by three commits. You can do a soft or hard reset depending on your needs, but here we want a **hard reset** because we do not want those changes lingering in our `master` branch at all. Run `git reset --hard HEAD~3`.

### 12:54 – Final Verification & Conclusion
Now check the log graph again. Everything is clean: `master` is back at its original starting point, and your `feature` branch is three commits ahead, just as it should be. From here, you can safely push your branch and open a pull request.

Please learn these situational Git workflows—they are completely different from basic tutorials, though basics are important too. I'm creating these scenarios based on real issues interns face, so share this intern-focused series with your juniors and seniors. Don't forget to leave a comment—there's no negotiation on that! See you in the next video.
