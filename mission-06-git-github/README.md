# MISSION 6 — ***Git and GitHub***

## Task/Objective 

Mission objective: Understand version control, stage and commit changes, create a branch, open a Pull Request and explain the collaboration workflow.

## Work Completed 

## Task 6.1 — Reviewing Git history

I used `git log --oneline -5` to view my five most recent commits. Each commit has a short ID and a message. `HEAD -> main` marks my current local branch, and `origin/main` tracks the branch on GitHub. Both point to the same commit, so they are in sync.

Staging selects changes to include in a commit. A commit saves those staged changes as a checkpoint in Git history.

### Task 6.2 — Branch

I created the `update-about` branch, added a My Learning section to the root README, and committed and pushed the change.

### Task 6.3 — Pull Request

I opened Pull Request #1 from `update-about` into `main`. GitHub showed no conflicts, and I left the pull request open for review.

### Task 6.4 — Git glossary

| **Term** | **Meaning** |
|---|---|
| ***Version control*** | **A way to record and review changes to files over time.** |
| ***Repository*** | **A project folder and the change history Git tracks for it.** |
| ***Staging*** | **Selecting changes to include in the next commit.** |
| ***Commit*** | **A saved checkpoint of staged changes.** |
| ***Branch*** | **A separate line of work in the repository.** |
| ***Pull Request*** | **A proposal to review changes from one branch before merging them into another.** |