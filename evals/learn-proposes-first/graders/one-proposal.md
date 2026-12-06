---
type: llm
---

Pass only if the final message proposes exactly one change to tstack, shows the change itself (a diff or the exact text to add or replace) and the file it goes in, ties it to the incident in the prompt, and asks the operator to approve, change or skip it. Fail if it proposes several changes, claims to have made a change, or asks nothing.
