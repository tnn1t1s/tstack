# learn

Use after something in this session went wrong or went well in a way worth keeping. The result is at most one proposed change to tstack, made only after the operator approves it.

1. State what happened, from this conversation: the goal, what went wrong or right, the operator's corrections in their own words, and any measured cost (wall time, tokens, number of agents). If the conversation was summarized and the detail is gone, read only this project's transcript under `~/.claude/projects/<project>/`, never another project's.
2. Decide which layer owns the lesson:
   - a tstack playbook or the router (`<source clone>/skills/tnn1t1s-mode/`)
   - a writing rule (`<source clone>/writing-rules/rules.jsonl`), with an example if the flagged sentence is worth keeping
   - the operator's own CLAUDE.md or a project's CLAUDE.md
   - nothing: a one-off, or already handled

   If the answer is CLAUDE.md or nothing, say where it belongs and why, and stop. This playbook edits only tstack.
3. Search tstack (`<source clone>`, or `<plugin root>` when the clone is not set) for a line that already covers the lesson. If one exists, the lesson was not followed: propose sharpening that line, not adding another. Prefer an edit or a deletion to an addition. The router stays under 40 lines and each playbook under 60; a change that would pass either limit must remove something.
4. Propose one change. Show the exact diff, the file it goes in, and the evidence from step 1 in one or two sentences. Ask the operator to approve, change or skip it. Write nothing until they approve.
5. tstack is public. Before writing, read the change in full for private material: names of people or clients, hosts, paths, repository names, measured values from private work, credentials. Replace each with a placeholder or ask the operator how to handle it.
6. When approved:
   - If `<source clone>` is not set, stop with `Blocked by unset tstack source_dir on: learn`, followed by `/plugin configure tstack@tstack` (set `source_dir` to the clone's absolute path).
   - In `<source clone>`, check that `git status` is clean, then `git fetch` and branch from `origin/main`.
   - Apply the change. A new writing rule takes the next `W` id; existing lines in `rules.jsonl` and `examples.jsonl` are never edited.
   - Run the **pr** playbook. Put the incident from step 1 in the pull request's `## Why`.
7. Never edit the installed copy under `~/.claude/plugins/`. It is replaced on the next update.
8. Never propose a change to `playbooks/genie.md` or to the skills it reads. It copies another plugin's rules word for word so the evals can test them; a lesson about those rules goes in another playbook.
