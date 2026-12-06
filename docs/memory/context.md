# Context

> Current working state and tribal knowledge for the next agent working on
> Genesis itself.

- **Stage:** v0.17.0 — zero-trace bootstrap; Claude Code is the only
  pre-wired tool; commit and push after verification, plan first; one home
  per fact, `AGENTS.md` does not grow with the project; the placeholder check
  runs only at the bootstrap; CI is asked, never assumed; the skeleton's
  working rules follow the owner's and add to the user's own instructions,
  never override them. The product skeleton lives in
  `templates/`; the root is Genesis's own workshop; `GENESIS.md` is the
  build-first founder-interview protocol. Version: `CHANGELOG.md`.
- **Active constraints:** root files carry no placeholder syntax (CI-guarded);
  any `templates/` change ships with a `CHANGELOG.md` entry; no test runner
  here (docs-only repo) — verify guard/CI changes by running their commands
  locally.
- **Open questions:** v0.10.0 has not been validated end-to-end — the next
  real project started from a fresh clone is its validation run; any
  remaining friction (or a surviving Genesis trace) flows back here.
- **Hint for the next agent:** every rule has exactly one home — root
  `AGENTS.md` for the workshop, `templates/AGENTS.md` §3 for the product,
  `GENESIS.md` only for the interview/bootstrap process. Anything that only
  serves the bootstrap belongs in `GENESIS.md`, never in `templates/`: after
  materialize a project references Genesis nowhere (ADR-0010). Don't restate
  rules; point at them.
