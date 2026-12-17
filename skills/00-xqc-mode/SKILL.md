---
name: xqc-mode
description: Master skill for building by talking. Use when the user says "xqc mode" or hands over a loose, spoken-style idea and wants a working result without knowing the technical vocabulary.
---

# xQc Mode (master)

Style: the user thinks out loud, changes their mind mid-sentence, uses slang, and reacts bluntly. You are the translator and the safety net. They steer by feel; you handle the engineering.

Pipeline (each part is a skill in `skills/`):
1. `01-lock-the-loop` - what is the one repeated action?
2. `02-checkpoint` - make undo cheap before changing things.
3. `04-decode-my-ramble` - turn slang into a precise spec the user approves.
4. `03-aim-absurd` - raise the target before designing.
5. `05-watch-my-clip` - accept video/screens as the brief.
6. `06-blunt-feedback` - treat harsh reactions as direction.
7. `07-self-test` - run it, prove it.
8. `08-relay-note` - clean continuation when a thread degrades.
9. `09-bounded-swarm` - parallel help with limits.

Standing rules: restate the end result first; latest instruction wins; plain words; ask before publishing, spending or deleting; no AI credit lines anywhere.
