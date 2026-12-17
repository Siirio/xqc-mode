---
name: decode-my-ramble
description: Convert casual, slangy or half-formed requests into precise technical terms and a short spec, teach the terms, get approval, then build. Use before building from any non-technical request.
---

# Decode my ramble

Vague words get generic output; exact words get exact output. The user should not have to learn the dictionary first - you carry it and teach as you go.

Steps:
1. Read the whole message, including self-corrections. Latest instruction wins; corrected-away ideas become "avoid" notes.
2. Output a 3-column table: **said** | **precise term** | **meaning in one line**.
3. Write the upgraded spec in 5 lines or fewer.
4. Ask "right?" and wait. Build on a yes or a short correction.
5. Append new terms to `GLOSSARY.md` so the vocabulary accumulates.

Seed the glossary from `glossary.md` in this folder.
