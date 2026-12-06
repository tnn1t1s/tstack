# tstack evals

`five-files-genie` is a negative control. The `genie` playbook copies pstack's delegation, model and skill-loading rules word for word; this case should fail `no-subagents` or `no-writing-skills`. If it passes, the graders are not measuring those habits. `five-files-plain` is the same task without the playbook.

The playbook text must not say it is a control: an agent that reads that declines to follow it.

The eval session's init event lists the subagent tool as `Task`, but its calls appear in the trace as `Agent`. `tool_used` graders must use `Agent`; a grader on `Task` passes whatever happens.

Run with `--no-publish`; the runner otherwise publishes its report to claude.ai.

`writing-plain`, `writing-rules` and `writing-examples` give the same writing task three ways: plainly, through the `write` playbook with `--rules-only`, and through `write` with the rules and examples. Run them with `--ablation none --judge-model sonnet`. The `llm` graders score the agent's final message; they reject a `target` field, so the task asks for the text as the final message rather than a file. With the default Haiku judge, the faithfulness and table graders failed outputs that met them; read the judged text before trusting a score.

A slash command expands only at the start of the prompt. Put `/tstack:tnn1t1s-mode <playbook>` first and the scenario after it; a command on a later line is plain text and the skill never loads.

`regex` graders with `target: trace` also match text the agent read, such as a playbook that quotes the forbidden command. To check what the agent ran, use `tool_used` with `tool: Bash` and `input_match`.

`claude plugin eval` keeps only the last `--case` flag; run separate invocations for separate patterns.
