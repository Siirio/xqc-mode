# Install (pick yours)

| Tool | How |
| --- | --- |
| Claude Code | Copy `skills/*` into `~/.claude/skills/` (or `.claude/skills/` per project). |
| Codex / any AGENTS.md tool | Put `AGENTS.md` in the project root and keep `skills/` next to it. |
| Cursor / Windsurf / Copilot | Paste `prompts/paste-anywhere.md` into the rules / custom instructions. |
| ChatGPT / Gemini / any chat | Paste `prompts/paste-anywhere.md` as the first message. |

PowerShell, Claude Code, all skills:
```powershell
Copy-Item -Recurse .\skills\* $HOME\.claude\skills\
```
