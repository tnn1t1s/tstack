---
name: tnn1t1s-mode
description: tnn1t1s's agent workflows. Use only for /tnn1t1s-mode.
disable-model-invocation: true
---

# tnn1t1s mode

The plugin root is `${CLAUDE_PLUGIN_ROOT}`; playbooks write it as `<plugin root>`. Playbooks are in `${CLAUDE_SKILL_DIR}/playbooks/`.

The tstack source clone is `${user_config.source_dir}`; playbooks write it as `<source clone>`. If that path is empty or does not start with `/`, it is not set.

Read the first word of the arguments. It names a playbook, `playbooks/<word>.md`. Read that playbook in full and follow it for the rest of the arguments, which are the task.

With no arguments, or a word that names no playbook, say which playbooks exist and stop.

Playbooks:

- `genie`: delegation, model and skill-loading rules for any task.
- `write`: prose a person will read, checked against the writing rules.
- `learn`: turn what just happened in this session into one proposed change to tstack, opened as a pull request after the operator approves it.
- `pr`: commit, push and open a pull request, then stop; merge only on the operator's word for that pull request.
