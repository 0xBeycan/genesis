# AGENTS.md

These are this project's rules. They add to the user's own instructions for
the agent (the tool's user-level file, such as `~/.claude/CLAUDE.md`) and
never override them: where the two disagree, the user's instructions win.

## 0. Language policy (mandatory)

The repository is written in **English**: code, identifiers, comments, docs,
commit messages, logs, error strings and UI copy. No exceptions.
Conversation with the user may be in any language.

## 1. Project in one sentence

{{ONE_SENTENCE_PITCH}}

## 2. Session protocol

**At the start of every session**, read in this order:

1. This file (`AGENTS.md`)
2. `docs/product/roadmap.md` — the plan and what is done
3. `git log -20` — the recent work: what changed, why, and the next step

Everything else is read when a task needs it, starting from the map in
`docs/README.md`; the ADRs when a task touches a past decision.

**When agreed work is finished**, the last step of its plan ticks the roadmap
item it finishes and commits the work; the commit message is the record
(`docs/process/conventions.md` §Commits & branches). Checklist in
`docs/process/ai-session-protocol.md`. A session that only answered questions
or discussed changes no file.

## 3. Golden rules

- **One home per fact:** a fact is written once, where it belongs, and every
  other place links to it: what code does in the code, a part of the project
  in that part's own doc, the system's shape in
  `docs/architecture/overview.md`, a rejected alternative in an ADR. This file
  holds only what does not grow with the project (rules, the top-level map,
  commands); other agent entry files are thin wrappers that point here.
- **Plan first, both lanes:** discussion comes before the plan: while a point
  is open, messages discuss it and carry no plan. Then write the plan once: how
  you read the request, each step with its check, and the files it touches;
  then wait for the user's go. A question, a doubt or a complaint gets an
  answer, never an edit or a command. Follow the agreed steps; a step outside
  them is stated with its reason and waits for the user's go, unless the user
  has said to work autonomously: then make it and report it, with its reason,
  at the end.
- **Git:** work and commit on the checked-out branch; no new branch or worktree
  unless the user asks. After each verified commit, push when the branch
  already tracks a remote; a branch with no remote is pushed only when the user
  says so. Never force-push; open a PR only when asked. The default branch is
  `main`: work happens there until the user calls a version the first release,
  then on `alpha` (opened from `main`), which goes into `main` only when the
  user says so. A separate branch the user asked for ends merged into the
  branch work happens on (`main`, or `alpha` once it exists); that branch is
  the one pushed, never the work branch. A release comes last: everything that
  names or describes the version is updated and committed before it, and
  checked against that version just before it is published — never publish
  and fix the docs after.
- **Spec in the spec lane:** spec-lane work starts from `docs/features/<name>.md`;
  vibe-lane work records intent and outcome in its commit message.
- **Decisions:** a technical choice the evidence settles (the official docs or
  code, or several independent sources that agree) is made in the plan, with
  its source. A goal, scope, priority or spending choice, and a technical
  choice the evidence leaves open, goes to the user as a recommendation — or
  as a test proposal when a test can settle it — and the user picks.
- **ADR when an alternative was rejected** (or the decision will tempt a future
  undo): `docs/architecture/adr/`; the descriptive file names are the index.
- **Vendor isolation:** each external vendor's SDK is imported in exactly one
  module. Interface/adapter + contract test arrive with the second
  implementation, not before.
- **Module boundaries:** domains don't import each other; shared contracts live
  in one place. Small, single-responsibility files.
- **Test-first, both lanes:** the stack-appropriate test runner is configured
  from day one and stays green. Behavior-changing code starts from a failing
  test — in every lane. Details: `docs/process/conventions.md` §Testing.
- **Root cause, both lanes:** a bug, a review finding or a failing test is a
  symptom. Before the fix, find its cause, the design that let it happen and
  every other place the same cause shows; map every case the code has to
  handle (for behavior users rely on, every input shape against the accepted
  version's results), then fix them all in one pass, at the cause. When the
  design is the cause, rebuild it instead of patching around it; a fix that
  brings a new finding is the sign.
- **Definition of Done is a gate:** `docs/process/definition-of-done.md`.
- **Two lanes, shared invariants:** work runs in a **vibe** or a **spec** lane
  (`docs/process/workflow.md`). Every golden rule and NEVER item here holds in
  **both** — the lanes differ only in upfront ceremony (spec,
  ADR-before-code), never in the rules.
- **Comments explain "why", not "what"** — in English. Code kept in a comment
  on purpose, with its reason beside it (the old version and why it changed, or
  what turns it back on), is a "why" and stays; commented-out code with no
  reason is removed.

### NEVER

- Write a language other than English into the repo.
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

Top-level folders only, one line each; what a folder holds lives in its own
doc. This map changes only when a top-level folder is added or removed.

<!-- GENESIS:FILL — written at bootstrap from the hello-world scaffold. -->

## 6. Commands

When the project has CI, `.github/workflows/ci.yml` runs the lint, typecheck,
full-suite test, audit and build commands below; when a command changes,
change both together.

<!-- GENESIS:FILL — filled at bootstrap (hello-world scaffold); the audit row
gets the ecosystem's current dependency-audit command; drop the typecheck row
if the stack is untyped, the audit row if there are no dependencies. -->

| Command     | What it does |
| ----------- | ------------ |
| `{{...}}`   | install      |
| `{{...}}`   | dev / run    |
| `{{...}}`   | lint         |
| `{{...}}`   | typecheck    |
| `{{...}}`   | test — affected (per change; the runner's affected-test mode) |
| `{{...}}`   | test — full suite (not per change; when: `docs/process/definition-of-done.md`, Tests) |
| `{{...}}`   | audit — dependency vulnerabilities (not per change; when: `docs/process/security.md`) |
| `{{...}}`   | build        |

## 7. Tool-specific entry files & commands

- `CLAUDE.md` → points here (Claude Code; ships by default). Any other tool
  gets its entry file once it is in use.

<!-- GENESIS:FILL — add Codex / Copilot / Gemini entries as used -->

**Slash commands** are optional, **tool-specific** wrappers (Claude Code:
`.claude/commands/`, other tools: their own format) that user-trigger a ritual —
e.g. `/wrap`, `/adr`, `/feature` — usually mapping to a skill in `skills/`. They
are **not** pre-generated: one is written when the user asks for it, and
dropped when the user says so.

## 8. Skills

Portable, tool-agnostic capabilities live in `skills/` (see `skills/README.md`).
Built-in general skills: `wrap-session`, `write-adr`, `review-own-diff`,
`clean-code`, `write-tests`, `ideate` (option space before big decisions),
`ponytail` (minimal code — whenever code is written).
A project-specific skill is added like any other change: as a step of an
agreed plan.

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
  the lead agent, which makes the commit.
