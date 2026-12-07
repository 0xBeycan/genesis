# ADR-0012: One home per fact; AGENTS.md does not grow with the project

## Status

Accepted — amended by
[2026-12-07-no-memory-bank](2026-12-07-no-memory-bank.md) and
[2026-12-07-a-session-starts-from-its-task](2026-12-07-a-session-starts-from-its-task.md): the only up-front read
is `AGENTS.md`.

## Context

Projects started from the skeleton grew their always-read files the way the
old single-file instructions did. One had a 336-line `AGENTS.md`, a third of
it the gotchas list; a migration wrote a module inventory into its
architecture overview that already lived in the code and the parts' own docs.
The skeleton invited it: the repo map was to "extend as the structure grows",
`AGENTS.md` §11 asked for every gotcha "whenever you discover one", the
interview seeded §11 with prototype quirks and search findings, and every
session read `decisions.md`, a file that only grows. "Single source of truth"
guarded `AGENTS.md` against its wrappers only, not against facts written in
several places.

## Decision

- `AGENTS.md` §3 holds **One home per fact**: a fact is written once, where it
  belongs (what code does in the code, a part in its own doc, the shape in
  `overview.md`, a rejected alternative in an ADR); everything else links to
  it. `AGENTS.md` holds only what does not grow with the project: rules, the
  top-level map, commands.
- The repo map lists top-level folders only. §11 is gone: a gotcha is written
  where it applies (`stack.md`, the part's doc, a comment at the code).
- A session reads `AGENTS.md`, `context.md` and `progress.md` up front, and
  the rest of `docs/` (decisions and ADRs included) only when its task needs
  them.
- `overview.md` states the shape, its flows and principles, never an
  inventory.
- Rejected: keeping §11 with a size cap. A capped list still collects facts
  that belong elsewhere, and the cap only decides which ones get lost.

## Consequences

- What an agent loads at the start stays the same size as the project grows;
  the rest is reached through `docs/README.md` and the parts' docs.
- A gotcha is found where the work happens instead of in one long list, so a
  new one has to be placed, not appended.
