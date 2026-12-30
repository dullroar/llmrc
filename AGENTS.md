# Maintaining llmrc

[LLMRC.md](LLMRC.md) is the single set of personal preferences for chat and
coding agents. Keep it portable and concise. When changing the preferences,
bump the version and summarize the change in [README.md](README.md).

## Where things belong

- Use the **Read when** entries in [docs](docs/README.md), [memory](memory/README.md),
  and [scripts](scripts/README.md) to find relevant context.
- Keep design decisions in [docs/design](docs/design/README.md), operational
  findings in memory, and automation in scripts. Update the existing source
  for a topic when possible.
- Start routed Markdown files with `gist: "Read when: ..."` in front matter.
  Regenerate indexes with `python3 scripts/build_context_indexes.py`.

## Planned work

Work from an explicit off-plan request or a named plan under `plans/`.
Start new plans from [the template](plans/TEMPLATE/spec.md).

- Follow the approved spec through completion. Resolve routine failures
  within scope. Ask when requirements conflict or work exceeds authorization.
- Keep acceptance checks intact. If a check cannot pass as written, report
  the blocker. Record evidence for each step and distinguish rule changes,
  documentation corrections, and accepted exceptions.
- Parallel steps need disjoint `touches` and no dependency on each other.
  When in doubt, run them in sequence. Run combined validation after merging.

## Verification and publication

Run a focused check for the change and `python3 scripts/check_context.py`
for context edits. Report any verification gaps.

Keep credentials, personal data, local user paths, and sensitive records
out of commits. Use placeholders or aggregates. Get authorization before
publishing, pushing, force-pushing, or adding a remote.
