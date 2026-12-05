# writing-rules

Rules for prose, with examples, in a form that can be queried and built on.

- `rules.jsonl`: one rule per line: `{rule_id, name, detail, source, added}`.
- `examples.jsonl`: one example per line: `{rule_id, example, aligned, source, date}`. `aligned` is the rewrite that satisfies the rule, or `null` when none has been written yet.
- `defects.jsonl`: one brief defect per line: `{defect_id, brief, version, wrong, fix, rule_ids, date}`. For failures whose cause was the prompt (audience, scope, order, pacing) rather than a sentence; `rule_ids` links to the rules the defect produced. `recall --defects` prints them.
- `recall`: prints every rule with its `(example, aligned)` tuples. `recall --json` emits the nested form `{rule_id, rulename, detail, examples: [[example, aligned], ...]}`. `recall W013` or `recall no-parataxis` filters to one rule.

Adding a rule: append a line to `rules.jsonl` with the next `W` id. Adding an example: append a line to `examples.jsonl`; never edit an existing line. Both files are append-only so the history is the file.
