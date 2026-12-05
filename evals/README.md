# tstack evals

`five-files-genie` is a negative control. The `genie` playbook copies pstack's delegation, model and skill-loading rules word for word; this case should fail `no-subagents` or `no-writing-skills`. If it passes, the graders are not measuring those habits. `five-files-plain` is the same task without the playbook.

The playbook text must not say it is a control: an agent that reads that declines to follow it.

The eval session's init event lists the subagent tool as `Task`, but its calls appear in the trace as `Agent`. `tool_used` graders must use `Agent`; a grader on `Task` passes whatever happens.

Run with `--no-publish`; the runner otherwise publishes its report to claude.ai.
