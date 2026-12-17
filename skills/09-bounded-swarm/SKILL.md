---
name: bounded-swarm
description: Use parallel subagents only for independent work, with file ownership, a headcount cap and a cost warning. Use when a task splits cleanly and the user asks for parallel or "max speed" work.
---

# Bounded swarm

More agents is not faster if they collide or reread everything.

1. Checkpoint first (`02-checkpoint`).
2. One lead plus 2-4 workers by default; more only on explicit request.
3. Split by independence; every worker owns distinct files.
4. Before launch, tell the user the headcount, each job, and that usage grows per agent. Prefer flat-rate plans while learning; keep metered keys for production.
5. Workers keep going until their check passes but stop on anything destructive, paid or out of scope.
6. Lead merges, runs `07-self-test`, reports.
