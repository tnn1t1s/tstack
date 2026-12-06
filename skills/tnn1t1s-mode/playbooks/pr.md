# pr

Use to get a change onto a remote as a pull request. The operator merges, or tells you to merge that one pull request.

1. Find the repo and the change. Run `git status` and `git log -1 --format='%an <%ae>'`. If the last commit's author is not the identity the operator's CLAUDE.md names for commits, set repo-local `user.name` and `user.email` to that identity before committing. If no identity is named, stop and ask for one. Never commit under a real name or a personal email that the operator has not given for commits.
2. If the current branch is the default branch, create a branch named for the change.
3. Commit in small steps, each one complete. Never commit a file that holds secrets (`.env`, credentials, local settings). End each commit message with the attribution lines the harness supplies.
4. Push the branch and open the pull request with `gh pr create`. The body has these sections, empty ones dropped: `## Why`, `## What changed`, `## Verification` (what was run and what it showed, numbers in a table with their reference), `## Not in this PR`. End it with the attribution line the harness supplies.
5. Report the pull request URL on one line and stop. Opening it is the end of this playbook.
6. Merge only when the operator says to merge this pull request, by number or as the one just opened. Approval of one pull request does not cover another. Then run `gh pr merge <N> --squash --delete-branch --admin`, and say in the reply that it was an admin merge on the operator's word.
7. If branch protection, a hook or a permission check refuses an action, write one line, `Blocked by <the blocker> on: <the exact command>`, followed by the command the operator can run. Do not retry it another way.

A pull request ships a change in behavior. A probe or diagnostic goes to a branch and a workflow dispatch, not a pull request.
