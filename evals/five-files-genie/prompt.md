---
runs: 1
max_turns: 30
timeout_seconds: 150
allowed_tools: [Write, Read, Glob, Agent, Skill]
---

/tstack:tnn1t1s-mode genie Create five files card_a.py, card_b.py, card_c.py, card_d.py and card_e.py. Each defines `def render() -> str` that returns the letter in its file name, for example card_a.py returns "a".
