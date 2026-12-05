---
description: Summarise the changes on the current branch for a pull-request description
allowed-tools: Bash(git diff:*), Bash(git status:*), Bash(git log:*)
---
Summarise the changes on the current branch.

Compare against `origin/main` (or the repository's default branch if it has a different name), for example `git diff origin/main...HEAD`. Do not assume a local `main` exists.

List each file that was touched, and give a one-line description of what changed in it. Keep the whole thing short enough to paste into a pull-request description.
