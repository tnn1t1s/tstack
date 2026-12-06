---
name: tnn1t1s-mode
description: tnn1t1s's agent workflows. Use only for /tnn1t1s-mode.
disable-model-invocation: true
---

# tnn1t1s mode

The plugin root is `${CLAUDE_PLUGIN_ROOT}`; playbooks write it as `<plugin root>`. Playbooks are in `${CLAUDE_SKILL_DIR}/playbooks/`.

Read the first word of the arguments. It names a playbook, `playbooks/<word>.md`. Read that playbook in full and follow it for the rest of the arguments, which are the task.

With no arguments, or a word that names no playbook, say which playbooks exist and stop.

Playbooks:

- `genie`: delegation, model and skill-loading rules for any task.
- `write`: prose a person will read, checked against the writing rules.
