---
name: checkpoint
description: Make every change reversible with git commits and throwaway branches, explained in plain language. Use before the first edit of a session, before any risky change, and when a working state appears.
---

# Checkpoint

Goal: any mistake can be undone in seconds.

Vocabulary for the user: commit = a named snapshot; branch = a side copy where experiments can't hurt the main one; remote = an online backup of the snapshots.

1. No repository? `git init`, then snapshot the current state.
2. Working state reached? Commit `checkpoint: <what works>`.
3. Before a risky or sweeping change: new branch `try/<name>`.
4. On failure: tell the user what will be lost, then return to the last good snapshot.
5. On success: merge, commit again.
6. Never push, publish or force-anything without a yes. Never add AI attribution to commits.
