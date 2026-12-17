---
name: relay-note
description: Write a compact continuation note so a fresh session or different model can take over when a thread is long, looping, or switching tools. Use after two failed attempts at the same problem, or before changing agents.
---

# Relay note

Long threads accumulate dead ends that bias later decisions. Reset with a short note.

Write `RELAY.md`:
1. Goal and the loop (2 lines).
2. Current state and last good commit.
3. Changes made, with reasons.
4. Attempts that failed and why.
5. Next action and the exact check that proves it.
6. Questions waiting on the user.

The next agent reads it, reruns the check first, then continues.
