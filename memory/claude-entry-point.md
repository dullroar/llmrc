---
gist: "Read when: changing the CLAUDE.md import or diagnosing missing repository instructions in Claude Code."
---

# Why keep the import?

2026-12-30 — Under [Claude Code's default loading rules](https://code.claude.com/docs/en/memory#agentsmd),
a project or ancestor `CLAUDE.md` can suppress automatic discovery of
`AGENTS.md`. The explicit `@AGENTS.md` in [CLAUDE.md](../CLAUDE.md)
keeps this repository's instructions available in that case. A plain
Markdown link doesn't perform the import.

Recheck the loading rules if the client version or project instruction
settings change.
