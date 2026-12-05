---
name: tnn1t1s-mode
description: tnn1t1s's agent workflows. Use only for /tnn1t1s-mode.
disable-model-invocation: true
---

# tnn1t1s mode

Read the first word of the arguments. It names a playbook in `playbooks/<word>.md`, next to this file. Read that playbook in full and follow it for the rest of the arguments, which are the task.

With no arguments, or a word that names no playbook, say which playbooks exist and stop.

Playbooks:

- `genie`: delegation, model and skill-loading rules for any task.
