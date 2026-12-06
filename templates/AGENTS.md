# AGENTS.md — Single Source of Truth

> This is the **canonical** rules file for this repository. Every other agent
> entry file (`CLAUDE.md`, etc.) is a thin pointer to this
> one. **If a rule changes, change it here** — others reference it, never
> duplicate.

## 0. Language policy (mandatory)

The repository is written in **{{REPO_LANGUAGE}}** _(default: English)_. All
code, comments, docs, commit messages, and UI copy use this single language.
Conversation with the user may be in any language.

## 1. Project in one sentence

{{ONE_SENTENCE_PITCH}}

## 2. Session protocol

**At the start of every session**, read in this order:

1. This file (`AGENTS.md`)
2. `docs/memory/context.md` — current working state
3. `docs/memory/progress.md` — done / in progress / next

Everything else is read when a task needs it, starting from the map in
`docs/README.md`; `docs/memory/decisions.md` and the ADRs when a task touches
a past decision.

**At the end of every session**, update `docs/memory/progress.md` (and
`context.md` / `decisions.md` / `docs/product/roadmap.md` when relevant).
Full ritual in `docs/process/ai-session-protocol.md`.

## 3. Golden rules

- **One home per fact:** a fact is written once, where it belongs, and every
  other place links to it: what code does in the code, a part of the project
  in that part's own doc, the system's shape in
  `docs/architecture/overview.md`, a rejected alternative in an ADR. This file
  holds only what does not grow with the project (rules, the top-level map,
  commands); other agent entry files are thin wrappers that point here.
- **Plan first, both lanes:** before changing anything, state how you read the
  request, each step with its check, and the files it touches; then wait for
  the user's go. Follow the agreed steps; a step outside them needs the user's
  go first.
- **Git:** work and commit on the checked-out branch; no new branch or worktree
  unless the user asks. After each verified commit, push when the branch
  already tracks a remote; a branch with no remote is pushed only when the user
  says so. Never force-push; open a PR only when asked. The default branch is
  `main`: work happens there until the user calls a version the first release,
  then on `alpha` (opened from `main`), which goes into `main` only when the
  user says so. A release comes last: everything that names or describes the
  version is updated and committed before it.
- **Spec in the spec lane:** spec-lane work starts from `docs/features/<name>.md`;
  vibe-lane work records intent and outcome in `docs/memory/progress.md`.
- **ADR when an alternative was rejected** (or the decision will tempt a future
  undo): `docs/architecture/adr/`. Every locked decision still gets one line in
  `docs/memory/decisions.md`.
- **Vendor isolation:** each external vendor's SDK is imported in exactly one
  module. Interface/adapter + contract test arrive with the second
  implementation, not before.
- **Module boundaries:** domains don't import each other; shared contracts live
  in one place. Small, single-responsibility files.
- **Test-first, both lanes:** the stack-appropriate test runner is configured
  from day one and stays green. Behavior-changing code starts from a failing
  test — in every lane. Details: `docs/process/conventions.md` §Testing.
- **Definition of Done is a gate:** `docs/process/definition-of-done.md`.
- **Two lanes, shared invariants:** work runs in a **vibe** or a **spec** lane
  (`docs/process/workflow.md`). Every golden rule and NEVER item here holds in
  **both** — the lanes differ only in upfront ceremony (spec,
  ADR-before-code, PR review), never in the rules.
- **Comments explain "why", not "what"** — in the repo language only.

### NEVER

- Write a language other than {{REPO_LANGUAGE}} into the repo.
- Commit secrets (`.env`, keys) or large binaries / build artifacts.
- Import a vendor SDK from more than one module.
- Build a contract-dependent part before its contract exists.
- Break module boundaries.
- Write behavior-changing code before its failing test.

## 4. Tech stack

<!-- GENESIS:FILL — the interview writes one `| Layer | Choice | Notes |` row
per layer this project actually has. Nothing is pre-listed on purpose: a web
app, a CLI, a mobile app, and an embedded target have different layers.
Detailed companion: docs/architecture/stack.md -->

## 5. Repo map

<!-- GENESIS:FILL — written at bootstrap from the hello-world scaffold: the
top-level folders only, one line each. What a folder holds lives in its own
doc; this map changes only when a top-level folder is added or removed. -->

## 6. Commands

<!-- GENESIS:FILL — filled at bootstrap (hello-world scaffold). These mirror
.github/workflows/ci.yml — when a command changes, change both together. -->

| Command     | What it does |
| ----------- | ------------ |
| `{{...}}`   | install      |
| `{{...}}`   | dev / run    |
| `{{...}}`   | test         |
| `{{...}}`   | lint         |
| `{{...}}`   | build        |

## 7. Tool-specific entry files & commands

- `CLAUDE.md` → points here (Claude Code; ships by default).

<!-- GENESIS:FILL — add Codex / Copilot / Gemini entries as used -->

**Slash commands** are optional, **tool-specific** wrappers (Claude Code:
`.claude/commands/`, other tools: their own format) that user-trigger a ritual —
e.g. `/wrap`, `/adr`, `/feature` — usually mapping to a skill in `skills/`. They
are **not** pre-generated. The agent **asks the user**, based on the tool
currently in use, whether to create them, and generates only what the user wants.
This stays the user's standing decision — they can ask for (or drop) commands for
any tool at any time later.

## 8. Skills

Portable, tool-agnostic capabilities live in `skills/` (see `skills/README.md`).
Built-in general skills: `wrap-session`, `write-adr`, `review-own-diff`,
`clean-code`, `write-tests`, `ideate` (option space before big decisions),
`ponytail` (minimal code — always on).
Project-specific skills are researched and added based on the stack/project
type.

Skills are also **wired natively per tool in use** so descriptions load lazily
instead of depending on this section being read — pre-wired for Claude Code
(§7), added on demand for any other tool. Per-tool mechanism:
`skills/README.md` §Wiring.

## 9. MCP & external tools

<!-- GENESIS:FILL — which MCP servers / external tools this repo wires up -->

| Tool / MCP server | Purpose | Notes |
| ----------------- | ------- | ----- |
| `{{...}}`         |         |       |

> The same MCP server serves every agent, but **each tool reads its own config
> file** (Claude Code: root `.mcp.json` · others:
> their own) — wire it per tool in use, and keep this table as the one place
> that lists them.

## 10. Agent orchestration

<!-- GENESIS:FILL — only if multi-agent work is used. Sub-agent definition files
are tool-specific and generated on demand like slash commands (§7), never
pre-generated (Claude Code: `.claude/agents/` · others: their own). -->

- **When to fan out:** broad read-only search / independent parallel subtasks.
- **Roles:** {{e.g. planner vs builder vs reviewer — define if used}}.
- **Boundaries:** sub-agents obey the same invariants (§3); results are merged by
  the lead agent, which owns the memory-bank update.
