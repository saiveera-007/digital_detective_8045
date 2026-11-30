# 1. MISSION 6 — ***Git and GitHub***

## 2. Task/Objective 

Mission objective: Understand version control, stage and commit changes, create a branch, open a Pull Request and explain the collaboration workflow.

## 3. Work Completed 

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

## 4. Commands / tools used

- `git status` — checked which files were changed or staged.
- `git log --oneline -5` — viewed my five most recent commits.
- `git add README.md` — staged the root README change.
- `git add mission-06-git-github/README.md` — staged Mission 6 notes.
- `git commit -m "..."` — saved staged changes as commits.
- `git switch -c update-about` — created and switched to a new branch.
- `git push -u origin update-about` — published the branch and linked it to GitHub.
- `git push` — uploaded later commits to the branch.
- GitHub — opened Pull Request #1 from `update-about` into `main`.

## 5. My understanding

Git records changes to a project over time. Staging selects changes for a commit, and a commit saves them as a checkpoint. A branch lets me work separately from `main`. A Pull Request lets people review branch changes before they are merged.

## 6. Difficulties faced

At first, I was unsure how to create a branch, which README file to update, and how a Pull Request works.

## 7. How I resolved them

I checked the file and branch names with `git status`, created and published the `update-about` branch, and opened a Pull Request to propose the changes for review.

## 8. Evidence / files

- Root `README.md`
- `mission-06-git-github/README.md`
- [Pull Request #1](https://github.com/saiveera-007/digital_detective_8045/pull/1), from `update-about` into `main`

## 9. Commit details

- `Document Git history and commit basics`
- `Add learning notes to root README`
- `Document Mission 6 branch and pull request`
- `Add Git glossary to Mission 6 notes`