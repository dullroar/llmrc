# llmrc

[LLMRC.md](LLMRC.md) is my `.vimrc` for working with language models. It
describes how I like to think through a problem, get feedback, and pick up
a conversation days later.

## Use it

Fork or copy the file and edit it to sound like you. A good starting point
is a correction you keep making across unrelated tasks.

- **Chat or desktop app** — Paste the text into personal instructions, or
  attach the file to a conversation and ask the model to use it.
- **Coding agent** — Add the text to your personal instructions, such as
  [Codex's `~/.codex/AGENTS.md`](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
  or [Claude Code's `~/.claude/CLAUDE.md`](https://code.claude.com/docs/en/memory).
- **API** — Include the text with your application instructions.

Keep project conventions and task details with the work. This repository's
[AGENTS.md](AGENTS.md) is for maintaining llmrc itself.

## Changes

**v0.4** combines the original and Lite preferences in one file. If you used
either version, replace the old text wherever you saved it, including in
memory. Point any imports at `LLMRC.md`.

[Design notes](docs/design/README.md) explain what belongs in the file.
Jerry Gamblin's [Pretty Good Prompts](https://github.com/jgamblin/PGP)
helped inspire the project.
