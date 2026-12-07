# Changelog — Genesis skeleton

Versions of the **skeleton itself** — the workshop's record of what changed in
`templates/` and `GENESIS.md`. A new project keeps none of it: MATERIALIZE
sweeps this file with the rest of the workshop.

## v0.19.1 — 2026-12-07

- `GENESIS.md`'s closing note matches `AGENTS.md` §2: a session reads
  `AGENTS.md` and starts from its task; the roadmap and the git log are read
  when the task needs them.
- `docs/README.md` describes `workflow.md` as the two lanes and switching
  between them; the shared rules live in `AGENTS.md` since v0.19.0.
- Projects on v0.19.0: take `docs/README.md`.

## v0.19.0 — 2026-12-07

- **`AGENTS.md` is a signpost; every rule has one home**
  ([ADR](docs/architecture/adr/2026-12-07-agents-md-is-a-signpost.md)):
  `AGENTS.md` is 47 lines that do not grow after the bootstrap — the pitch,
  the session start, four golden rules (One home per fact, Plan, Decisions,
  Root cause) and two NEVER items (English, secrets). Commands move to
  `docs/process/commands.md`, the repo map to `docs/README.md`, MCP to
  `stack.md`, entry files and slash commands to `skills/README.md`,
  multi-agent work to `workflow.md`, the release rule to `conventions.md`.
  Code-shape rules (boundaries, contract first, vendor isolation, errors,
  comments, dead code) live in `clean-code`, testing rules in `write-tests`,
  security rules in `security.md`; the owner's Git and plan rules stay in the
  owner's own instructions.
- `ai-session-protocol.md` is gone; its checklist is `wrap-session`.
  `CLAUDE.md` is the import `@AGENTS.md`.
- The roadmap lists open items only: a finished item is removed, not ticked;
  the bootstrap removes Phase 0 at Verify.
- `docs/guide/` is the optional home of user docs (a library, a plugin, a
  CLI): agents read the same page; a finished spec's result goes there.
- Projects on v0.18.x: move to this layout in a step of their own.

## v0.18.1 — 2026-12-07

- **A session starts from its task**
  ([ADR](docs/architecture/adr/2026-12-07-a-session-starts-from-its-task.md)):
  up front a session reads `AGENTS.md` only. The roadmap, the history of the
  files the task touches (`git log -- <path>`), the ADRs and the docs are read
  when the task needs them; v0.18.0's up-front roadmap and `git log -20` reads
  are gone. `AGENTS.md` §2, `CLAUDE.md`, the README's read order, the session
  protocol and the workflow's READ step follow; so does the workshop.
- Projects already on v0.18.0: take the files above.

## v0.18.0 — 2026-12-07

- **No memory bank; the commit is the record**
  ([ADR](docs/architecture/adr/2026-12-07-no-memory-bank.md)): the memory
  bank was built for one writer, and parallel work (several people or agents,
  outside pull requests) collided in it at every change. `docs/memory/` is
  gone. The commit message is the record (`conventions.md` §Commits &
  branches): why, dead ends worth keeping, the roadmap item it finishes, the
  next step; no person or agent names.
- **Session protocol:** a session reads `AGENTS.md`, the roadmap and
  `git log -20`; the end-of-session ritual ticks the finished roadmap item,
  checks the wrappers, runs the Definition of Done and commits. Rotation is
  gone. The workflow drops its RECORD step; `wrap-session`, the Definition
  of Done, `automation.md`, the docs map, the README, `ideate` and the PR
  template follow.
- **Roadmap:** `[ ]` / `[x]`, ticked in the commit that finishes the item;
  `[~]` is gone.
- **Assumptions and constraints:** an assumption is written beside its fact,
  marked *assumed — revisit*; the founder's constraints go into `vision.md`
  §Scope (new Constraints list), technical ones into `stack.md`.
  `GENESIS.md` follows, and the Phase 0 record is the first commit's body.
- **ADRs are dated:** `<YYYY-MM-DD>-<short-title>.md`, no shared counter
  (`write-adr`, the ADR template).
- **Workshop:** `decisions.md` is gone with the memory bank; `CHANGELOG.md`
  is written at a release from the commits since the previous one, and CI no
  longer requires an entry with every `templates/` change.
- Projects already started: move `context.md`'s constraints and assumptions
  beside their facts, delete `docs/memory/`, drop `[~]`, and take the files
  above.

## v0.17.0 — follow-up — 2026-12-06

Fixes from the v0.17.0 review; the version stays v0.17.0.

- **One home per rule** ([ADR-0016](docs/architecture/adr/0016-working-rules-follow-the-owner.md),
  [ADR-0012](docs/architecture/adr/0012-one-home-per-fact.md)): the rules
  v0.17.0 wrote into several files each get one home in `AGENTS.md` §3, and
  the other files point there. New golden rules **Root cause** (`ponytail`,
  `write-tests`, `review-own-diff`, `conventions.md` point to it) and
  **Decisions** (made in the plan when the evidence settles them, otherwise
  recommended for the user to pick; `write-adr`, `ideate`, the session
  protocol and the workflow point to it). A step outside the plan stays in
  Plan first (`write-adr`, `review-own-diff`, `ponytail`, the workflow and
  the session protocol point to it); code kept in a comment stays in the
  comment rule (`clean-code` points to it). The session protocol points at
  `conventions.md` for test-first.
- **The default lane at the first release is the user's call**, like CI and
  PR review; nothing switches on its own (`workflow.md`, `automation.md`, the
  roadmap, ADR-0002's amendment note). The spec lane drops its "post-alpha"
  label.
- **`review-own-diff`:** escalating to the spec lane is a step outside the
  plan, handled per Plan first before any spec or ADR is written.
- **`wrap-session`** runs as the last step of an agreed plan or when the user
  asks; its trigger, `skills/README.md`, the docs map and the roadmap point at
  the session protocol's End of session.
- **Project-specific skills** are proposed only when a named, recurring
  failure shows the need: `GENESIS.md` no longer asks for them at the
  bootstrap; `skills/README.md` and `clean-code` drop "added for the chosen
  stack".
- **Dependency audit:** an audit row in `AGENTS.md` §6 and an audit step in
  `ci.yml`; `security.md` points at the row, the Definition of Done runs the
  audit with the full suite, and `GENESIS.md` scaffolds the row. The
  full-suite row points at the Definition of Done.
- The Definition of Done and `skills/README.md` ask for an ADR only when an
  alternative was rejected.
- `ponytail` sends chat to the user's own instructions instead of prose rules
  the skeleton does not have; `conventions.md` drops the branch-naming
  placeholder (branches only when the user asks, `AGENTS.md` §3); the root
  `README.md` calls CI optional.

## v0.17.0 — 2026-12-06

- **Templates follow the owner's working rules**
  ([ADR-0016](docs/architecture/adr/0016-working-rules-follow-the-owner.md)):
  `AGENTS.md` opens by saying its rules add to the user's own instructions
  and never override them; `CLAUDE.md` and `README.md` call it the source of
  the project's rules, not of all rules.
- **Plan first; a question gets an answer:** §3 Plan first puts discussion
  before the plan, answers a question without an edit, and reports steps
  taken outside the plan at the end of autonomous work. The session-end
  ritual (`AGENTS.md` §2, the session protocol, `wrap-session`, the workflow,
  the roadmap, the docs map) is a step of an agreed plan; a session that
  only answered questions changes no file. `CLAUDE.md` drops its
  end-of-session bullet.
- **`ponytail`** runs on coding tasks, from the plan through the build, not
  in every response (the prompt hook, the skill, `AGENTS.md` §8,
  `skills/README.md`): the plan proposes the lazy version, the output says
  what was verified, a bug fix maps its root cause and every case first, the
  intensity levels plan instead of shipping, and a calibration knob is the
  user's call.
- **Root cause, surgical changes, dead code:** test-first is scoped to
  behavior-changing code (a refactor keeps its tests passing before and
  after) and a bug fix maps every case its cause reaches before one fix
  (`write-tests`, `conventions.md`, the session protocol, the workflow);
  `review-own-diff` fixes a finding at its cause; `clean-code` shapes only
  the code the change writes, and code left in a comment with its reason
  stays; the Definition of Done asks every changed line to trace to the
  request, the gate or the cause.
- **The repo is English:** the repo-language choice is gone (`AGENTS.md` §0
  and NEVER, `GENESIS.md`, the Definition of Done, the skills).
- **The gate:** `AGENTS.md` §6 gains typecheck, affected-test and full-suite
  rows; `ci.yml` runs the full suite; the full suite runs in CI, when `alpha`
  goes into `main` and before a release, never after every change; no
  coverage target; the vulnerability audit leaves the per-change gate; a
  pre-commit hook runs only the per-change gate.
- **At the user's word:** CI, hooks, PR review, required checks and update
  bots; the alpha/beta maturity gate becomes the first-release gate the user
  calls; slash commands and project skills are written when asked or
  planned; a leaked secret goes to the user; escalating to the spec lane, a
  decision met mid-build and a wrapper that grew rules are steps outside the
  plan; `ideate` and `write-adr` recommend, and the user picks what the
  evidence does not settle (`Proposed` until the go).
- **Git:** a branch the user asked for ends merged into the branch work
  happens on, which is the one pushed; release docs are checked against the
  version just before it is published.
- **`GENESIS.md`:** the founding engineer replaces the founding CTO; choices
  the evidence settles are made and cited, the rest recommended; evidence is
  the official source or several agreeing sources; the founder's picks stand
  and each challenge is made once; CONFIRM asks the go on a plan of the
  MATERIALIZE steps; a broken run resumes on the user's go; the gate's tools
  (affected-test mode, linter, typechecker) are picked and scaffolded; Verify
  ticks Phase 0 and writes its progress entry only once the checks pass, and
  a red check that needs a step outside the plan stops the run. The
  skeleton's roadmap ships Phase 0 unticked and `progress.md` ships empty.

## v0.16.0 — 2026-12-06

- **CI is asked at the bootstrap, never assumed**
  ([ADR-0015](docs/architecture/adr/0015-ci-asked-not-assumed.md)): SHAPE &
  STACK asks whether the project needs CI yet and when it runs, with a
  recommendation (none for now when solo; on pull requests into the default
  branch for a team or outside pull requests). The skeleton's `ci.yml` ships
  a fill marker instead of `on: [push, pull_request]`; with no CI,
  MATERIALIZE deletes `.github/workflows/`. `AGENTS.md` §6, `automation.md`,
  the Definition of Done, `conventions.md`, `security.md`, the roadmap, the
  progress seed and `write-tests` speak of CI only where the project has one.

## v0.15.0 — 2026-12-06

- **The placeholder check runs once, at the bootstrap**
  ([ADR-0014](docs/architecture/adr/0014-placeholder-check-at-bootstrap-only.md)):
  the "No placeholders left" step leaves the skeleton's `ci.yml` and its
  paragraph leaves `automation.md`. `GENESIS.md` step 6 owns the check before
  the first commit; a project ships none, since a placeholder it keeps later
  may be on purpose.

## v0.14.0 — 2026-12-06

- **No decisions log** ([ADR-0013](docs/architecture/adr/0013-no-decisions-log.md)):
  `docs/memory/decisions.md` is removed from the skeleton. An ADR records a
  decision with a rejected alternative and the ADR file names are the index;
  every other decision is written where it applies. `AGENTS.md`, the session
  protocol, the docs map, `write-adr`, `ideate`, `skills/README.md` and
  `GENESIS.md` stop pointing at it; the interview's objections and overrules
  become ADRs at MATERIALIZE.
- Three `AGENTS.md` rules leave the fill comments the bootstrap deletes and
  become section text: the repo map lists top-level folders only (§5), the
  commands mirror `ci.yml` (§6), another tool gets its entry file once in use
  (§7).
- `AGENTS.md` is titled `AGENTS.md`; the "Single Source of Truth" note is gone
  (§3, One home per fact, holds it).

## v0.13.0 — 2026-12-06

- **One home per fact; `AGENTS.md` does not grow with the project**
  ([ADR-0012](docs/architecture/adr/0012-one-home-per-fact.md)): the §3 rule
  replaces "Single source of truth" — a fact is written once, where it
  belongs, and everything else links to it; `AGENTS.md` holds only rules,
  the top-level map and commands.
- The repo map lists top-level folders only. `AGENTS.md` §11 (gotchas) is
  gone; `GENESIS.md` writes search findings into `stack.md` or the part's
  doc, and a prototype's quirks into its port phase.
- A session reads `AGENTS.md`, `context.md` and `progress.md` up front; the
  rest of `docs/`, `decisions.md` and the ADRs included, when its task needs
  them (`AGENTS.md` §2, the session protocol, `README.md`).
- `overview.md` states the shape, its flows and principles, never an
  inventory.

## v0.12.0 — 2026-12-06

- **Commit and push after verification; plan first**
  ([ADR-0011](docs/architecture/adr/0011-owner-git-flow-plan-first.md)):
  `AGENTS.md` §3 gains two golden rules, their one home. **Git:** commit on
  the checked-out branch, push after each verified commit when the branch
  tracks a remote, never force-push, a PR or a new branch only when asked,
  `main` until the first release and `alpha` after it, the release last.
  **Plan first:** the steps, their checks and the files, then the user's go,
  in both lanes. The NEVER item "Auto-commit without being asked" is gone;
  conventions, workflow, the session protocol and `wrap-session` point at §3.
- The vibe lane gains PLAN; the spec lane plans right after READ, before the
  spec and the test.
- The test gate is the tests the change affects (the runner's affected-test
  mode where the stack has one); the full suite runs in CI and before a
  release (Definition of Done, `write-tests`).
- The bootstrap makes the project's first commit instead of preparing it;
  nothing is pushed.

## v0.11.0 — 2026-12-06

- **Cursor dropped** (supersedes v0.5.0): Claude Code is the only pre-wired
  tool. `.cursor/rules/000-start-here.mdc` is gone, and so are the Cursor
  examples in `AGENTS.md` (§7–§10), `skills/README.md`, the session
  protocol's wrapper list, the Claude hook text, and `.gitignore`. Cursor is
  now like any other tool: its entry file is generated on demand.
- The `*.mdc` glob leaves `ci.yml`'s placeholder guard and `GENESIS.md`'s
  fill and bootstrap checks; no shipped file uses that extension.

## v0.10.0 — 2026-12-04

- **Zero-trace bootstrap**
  ([ADR-0010](docs/architecture/adr/0010-zero-trace-bootstrap.md)): a
  materialized project no longer names, links, or versions Genesis
  anywhere. `context.md`'s skeleton-version line is gone (it supersedes
  v0.9.0's single-trace policy), and so are the Genesis mentions that
  survived a guard-clean fill: the `AGENTS.md` banner, the `SECURITY.md`
  hint, `skills/README.md`, `ponytail`'s notes, and the `ci.yml` guard
  regex. "Skeleton" wording and process-doc lines that narrated the
  bootstrap (echo-TODO CI, "configured at bootstrap", "after the
  interview") now state present project facts.
- **Bootstrap-only checks live in `GENESIS.md`.** `ci.yml`'s guard keeps only
  the double-brace check (still useful afterwards: an unfinished
  `_template` copy fails CI). The fill-marker and unwired-CI (`TODO(ci)`)
  checks, plus the `GENESIS.md` self-exclusion, are the Verify step's
  "bootstrap check". After `GENESIS.md` is deleted, a reviewed
  `git grep -niE 'genesis|skeleton'` confirms that nothing of Genesis is
  left (the project's own uses of those words stay).
- **Clone is the only entry route.** README: clone (or ZIP) → "Follow
  `GENESIS.md`" → push to a new empty repo. A fork or GitHub template copy
  keeps a permanent link to Genesis. MATERIALIZE step 1 always re-inits
  `.git/`; the hand-over tells the user how to publish.
- `ponytail` ships its upstream MIT `LICENSE`.

## v0.9.0 — 2026-07-17

- **Dogfood recalibration**
  ([ADR-0009](docs/architecture/adr/0009-dogfood-recalibration.md)): the
  first end-to-end run of the v0.8.0 protocol (a real project, bootstrapped
  as a throwaway) fed 15 findings back into the product; a same-day founder
  review tightened the result. The interview is now **build-first**: DREAM
  shrinks to understanding the project (idea, first user, pain, the founder's
  own differentiation, technicality) — the first-users-discovery, stakes, and
  budget questions and the bootstrap reality scan are gone; market research
  happens during development (spec lane) to diversify and decide features,
  and `vision.md`'s Market table ships as an empty living form. The agent
  runs the interview in the tool's plan/read-only mode (entered by itself)
  and the only gate is CONFIRM's yes. Significant decisions are asked as
  **option sets** for **every** founder — labeled recommendation first
  (modern, proven tooling), 1–2 researched alternatives, a "talk it through"
  escape; the tool's native question UI when it has one; plain language and
  named costs for non-technical founders — and the agent must **propose, not
  transcribe**: current alternatives and additive suggestions are required
  output, marked as proposals. PRODUCT walks **every declared surface** at
  roadmap-name level (UI → menus/pages/flows · API/SDK → exported surface ·
  service → routes/jobs) before CONFIRM; SHAPE & STACK asks the UI layer
  explicitly and restores the **license + copyright holder** question the
  v0.8.0 rewrite had lost (forks were landing unlicensed — MATERIALIZE now
  writes `LICENSE`).
- **MATERIALIZE resequenced** into nine steps: a fresh-history baseline opens
  it (`git init -b main` when `.git/` is missing — a fresh fork may have
  none; the skeleton's own history is deleted and re-inited, so the fork
  opens with its own first commit); Fill ends with a plain-grep **marker
  enumeration** (a marker once survived the fill pass and only the guard
  caught it); `git add -A` moves ahead of the local guard run (`git grep` is
  blind to untracked files); deleting `GENESIS.md` also drops its `ci.yml`
  exclusion. The Claude Design path gained a **return
  contract**: `handoff.md` (design language + sample index) plus sample HTML
  pages land in `docs/design/`, pointer chain README → handoff → samples, and
  every future feature builds component by component from `handoff.md`. The
  directory itself is created at MATERIALIZE, visual projects only — the
  skeleton still ships none.
- **Single-trace policy:** after materialize, Genesis is referenced only by
  `context.md`'s skeleton-version line. The adoption-seed ADR left
  `templates/` (a fork's ADR log opens at 0001 with the project's own first
  decision), and the `decisions.md` seed line, `progress.md` version mention,
  and README "bootstrapped with" footer are gone (v0.8.0 let the footer stay
  — overruled).
- Template fixes from the run: roadmap Phase 0 now carries the hello-world +
  CI boxes bootstrap completes (ticked at MATERIALIZE); FILL comments cite
  the new phase names instead of the pre-rewrite lettered sections;
  `write-tests` got its missing FILL marker; an existing prototype becomes a
  named **port phase** with its location recorded as an `AGENTS.md` §11
  gotcha; package-name quick-checks note that registry APIs answer where
  websites block plain fetches. The founder review's sweep also cleared the
  "Phase 1" residue the report missed — `AGENTS.md` (§3 test rule, §5 repo-map
  comment), `conventions.md` §Testing, `automation.md`, `security.md`, and
  the CI template's header now say the runner, repo map, and real CI commands
  land **at bootstrap**.
- **Workshop:** root `CLAUDE.md`/`AGENTS.md`, the prompt hook, and the Cursor
  rule now open with "forked to start a project? Read `GENESIS.md` first" — a
  fork session was being steered into workshop-maintainer mode. The README's
  fork walkthrough now matches the real order (sweep → move → fill) and notes
  the plan-mode interview.

## v0.8.0 — 2026-07-16

- **`GENESIS.md` rewritten from scratch as a founder-interview protocol**
  ([ADR-0008](docs/architecture/adr/0008-genesis-founder-interview.md)):
  single mode (brings `templates/` to life; the old Mode-A generation path is
  gone), seven challenge-first phases (DREAM → PRODUCT → SHAPE & STACK →
  DESIGN → PLAN → CONFIRM → MATERIALIZE) that adapt to technical and
  non-technical founders, require web search where freshness matters, and
  record unknowns in an assumption ledger. The design phase offers three
  sources — founder-provided, agent-defined, or a Claude Design handoff brief
  saved under `docs/design/` — and non-visual shapes get an Interface-UX
  section in `conventions.md`. Bootstrap now ends with a running hello-world,
  one passing smoke test, real CI commands, a locally verified guard, and a
  prepared-but-unexecuted first commit. The protocol carries no version
  string, no standards copy, no tree, and no per-file guide — `templates/`
  and its FILL comments are the single source. A CTO walkthrough then
  tightened the sequence — the skeleton version is noted before the sweep,
  the Claude Design brief is written at MATERIALIZE (never mid-interview),
  and `GENESIS.md` is deleted *before* the first commit is staged — and added
  a first-ten-users question, on-demand market-brief depth, name-availability
  checks, §11 gotcha seeding, and a broken-run resume rule. An agent-eye
  simulation of post-bootstrap life then added `vision.md`'s living **Market**
  table (seeded by the reality scan; post-MVP competitor deep-dives update it
  in the spec lane), a change-both-together warning on `AGENTS.md` §6 ↔
  `ci.yml` commands, and a size trigger (~120 lines) on the progress-rotation
  rule.
- New built-in skill: **`ideate`** — a procedural diverge-then-converge step
  for decisions with real design freedom (fix constraints → 3–5 genuinely
  different options incl. a wildcard → converge → record rejects via the ADR
  threshold). On-demand, never always-on: it opens the option space that
  `ponytail` then minimizes, so the two chain instead of clashing.
  `GENESIS.md` points at it for design direction and open names. Portfolio
  rule added to `skills/README.md`: a skill earns its slot only when its
  absence produces a named, recurring failure.
- Tool name-drops removed from the protocol and process docs (the same rot
  class as the old TypeScript lecture): MCP servers are wired only for a
  **named need**, with current options researched at wiring time — never on
  day one; pre-commit hook managers are verified by a quick search when set
  up. `AGENTS.md` §9 stays the agnostic registry. A follow-up sweep cleared
  the remaining incidental examples too (runner-name lists in placeholder
  hints, an npm/setup-node comment in the CI template, a scanner-name hint in
  `security.md`) — placeholders now carry no suggested answers.

## v0.7.0 — 2026-07-16

- **Product/workshop split**
  ([ADR-0007](docs/architecture/adr/0007-product-workshop-split.md)): the
  entire skeleton now lives in **`templates/`** — `AGENTS.md`, `CLAUDE.md`,
  the docs tree, memory seeds, skills, tool wiring, and CI. A fork's bootstrap
  fills the placeholders, moves `templates/` to the repo root, and deletes the
  workshop files. The root became Genesis's own workshop: a minimal dev
  `AGENTS.md`, a real memory bank (template seed text moved into the product),
  and live CI — no placeholder syntax outside `templates/`, and a `templates/`
  change without a CHANGELOG entry fails.
- **Process recalibration** (same ADR): test-first in **both** lanes (vibe:
  `READ → TEST → BUILD → RECORD`); specs are lane-bound (vibe work records to
  `progress.md`); **vendor isolation** (SDK imported in exactly one module;
  adapter + contract test with the second implementation) replaces day-0
  adapters; ADR threshold = a rejected live alternative; the shared invariants
  live once, in `AGENTS.md` §3.
- Guard hardening: the product's CI ships **active** (inert inside
  `templates/`, arms on the bootstrap move), also matches unresolved
  fill-markers, and now covers the memory bank; CI TODO steps no longer carry
  placeholder braces. `README.txt` became `templates/README.md` (rename dance
  gone). The version lives **only** in this file. Dead upstream URL fixed
  (`0xBeycan`). The PR template points at the DoD instead of copying it.
  ADR-0006's stray tool-syntax tail removed. Stack tables (`AGENTS.md` §4,
  `stack.md`) ship as empty forms — the interview writes one row per layer the
  project actually has, so no project shape is pre-assumed. The commit
  convention has one home (`conventions.md`); the docs map's ADR wording
  matches the new threshold.

## v0.6.0 — 2026-07-16

- **`caveman` skill removed**
  ([ADR-0006](docs/architecture/adr/0006-drop-caveman-skill.md), partially
  supersedes ADR-0004). Ponytail's benchmark ran caveman as a terse-prose
  control: **+7% tokens, +3% cost, +2% time** vs the no-skill baseline — it cost
  more than it saved, because agentic sessions are input-token-dominated and
  compressing chat prose touches a rounding error. `ponytail` is now the sole
  always-on skill; it already cuts LOC by more than double what caveman did.
  Forks wanting terse output can re-vendor upstream.

## v0.5.0 — 2026-07-12

- **Cursor ships by default** alongside Claude Code:
  `.cursor/rules/000-start-here.mdc` (alwaysApply pure pointer — read order,
  always-on skills, end-of-session checklist). `AGENTS.md` §7, `GENESIS.md`
  §1/§4/§F, `skills/README.md` §Wiring, and `README.md` updated to match.
- Bootstrap ritual clarified: forks **reset `progress.md`** to their own first
  entry (skeleton maintenance history stays upstream); `decisions.md` keeps the
  inherited skeleton-decision lines; `LICENSE` is rewritten with the fork's
  own license + owner (new interview §A question — no `{{...}}`, so the guard
  can't catch it). Interview now suggests a code-navigation
  MCP (e.g. Serena) post-scaffold and stack-idiom pre-commit hooks (husky /
  `pre-commit`).

## v0.4.0 — 2026-07-11

- Governance hardening ([ADR-0005](docs/architecture/adr/0005-governance-hardening.md)):
  `progress.md` rotation rule, canonical session ritual (`ai-session-protocol.md`)
  with wrappers deduplicated, thin-wrapper re-sync step, prompt-cache stability
  rule, post-interview placeholder guard, `GENESIS.md` post-bootstrap removal,
  skeleton versioning (this file), native per-tool skill wiring in the interview,
  a post-interview prune step (delete non-applicable sections instead of leaving
  empty templates), root `SECURITY.md`, `.claude/settings.local.json` ignored.

## v0.3.0 — 2026-07-11

- Vendored `ponytail` (minimal-code discipline) and `caveman` (terse chat
  output) as always-on built-in skills
  ([ADR-0004](docs/architecture/adr/0004-vendor-ponytail-caveman-skills.md)).

## v0.2.0 — 2026-06-19

- Test-first discipline baked in ([ADR-0003](docs/architecture/adr/0003-test-first-discipline.md));
  `skills/write-tests/`; `docs/process/security.md`; logging conventions;
  PR template with the DoD checklist.

## v0.1.0 — 2026-06-13

- Initial skeleton: `AGENTS.md`, `GENESIS.md` protocol, docs tree, memory bank,
  built-in skills, templated CI, ADR-0001/0002.
