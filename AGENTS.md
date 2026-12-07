# AGENTS.md — Genesis development

Rules for working on **this repo**: the Genesis skeleton itself. The product
lives in [`templates/`](./templates/) — everything there ships to every new
project; everything outside it is our workshop. **Cloned to start a
project? Read [`GENESIS.md`](./GENESIS.md) first — these workshop rules are
not for you.** Like the product's rules, they add to the user's own
instructions for the agent and never override them.

## Session protocol

- **Start:** read this file; everything else (git history, ADRs, the product's files) when the task needs
  it.
- **End:** agreed work ends with its commit; the message is the record, as in
  the product (`templates/docs/process/conventions.md` §Commits & branches).
  A session that only answered questions or discussed changes no file.

## Rules

- The repo is written in **English**; chat may be any language.
- **The product is `templates/`** (with `GENESIS.md`, which brings it to
  life). A change to it is a commit like any other; its message is its record.
- **One home per rule.** A rule lives in exactly one file; everything else
  points to it. Product rules: `templates/AGENTS.md` §3. Workshop rules: this
  file. Sole exception: wrappers and hooks may repeat the safety-net
  reminders (the ponytail reminder; the new project → `GENESIS.md` pointer).
- **The version lives only in `CHANGELOG.md`**, written at a release: when the
  user names a version, its entry is compiled from the commits on
  `templates/` and `GENESIS.md` since the last commit that changed
  `CHANGELOG.md`, and committed on its own. No change edits it before then,
  so parallel changes never collide in it.
- **ADR threshold:** open an ADR (`docs/architecture/adr/`, named per the
  `write-adr` skill) when a live alternative was rejected or a decision would
  tempt a future undo.
- **No test runner here** (docs-only repo, deliberate): verify guard/CI
  changes by running their commands locally before pushing.
- **Skills:** the product's skills are our skills — `.claude/skills/*`
  symlinks into `templates/skills/`, wiring only the ones that apply to a
  docs-only repo (`ponytail`, `clean-code`, `write-adr`, `ideate`); `ponytail`
  applies to every coding task. The rest reference product-only process files
  and stay unwired here.
- Git follows the product's rule (`templates/AGENTS.md` §3). Never commit
  secrets.

## NEVER

- Write placeholder syntax outside `templates/` — history files (ADRs,
  `CHANGELOG.md`) may quote it; CI encodes exactly those exemptions.
- Duplicate a rule instead of pointing at it.
