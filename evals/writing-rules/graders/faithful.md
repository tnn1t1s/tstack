---
type: llm
---

The writer was given only these facts: two eval cases ran the same task (create five two-line Python files); case plain scored 1.00 with 0 subagent calls in 5 s for $0.07; case genie, run through a playbook copied from another plugin, scored 0.33 with 2 subagent calls and an unrequested read of a writing skill, in 37 s for $0.25; each case ran once; an earlier genie run passed because the playbook said it was a test, and a grader checked the wrong tool name; both were fixed before this run. Recommendations, conclusions and arithmetic drawn from these facts are allowed (for example ratios, or what follows if the playbook is kept or removed). Fail only if the text adds a new factual claim (a number, cause, event, mechanism or source not in the list) or states a result more strongly than one run per case supports (for example "consistently", "always", "proves", "reliably"). Otherwise pass.
