# Progress

> Newest entry on top. Each entry: what changed + the **Next step**.

## 2026-12-06 — Working rules follow the owner's (v0.17.0)

- The skeleton told agents to act against the owner's working rules in more
  than eighty places (ponytail in every response, a ritual every session,
  the full suite after every change, automatic maturity gates, the CTO
  interview). Fixed →
  [ADR-0016](../architecture/adr/0016-working-rules-follow-the-owner.md).
- Follow-up from the v0.17.0 review: the rules the first pass copied into
  several files get one home in `templates/AGENTS.md` §3 (Root cause and
  Decisions are new), the first-release lane is the user's call, the audit
  is wired to §6 and CI, `wrap-session` is tied to the plan
  (`CHANGELOG.md`, v0.17.0 — follow-up).
- **Next step:** the projects already started from Genesis get the
  v0.12.0–v0.17.0 checks (v0.17.0 and its follow-up: the same rewrites in
  their own copies).

## 2026-12-06 — CI asked, not assumed (v0.16.0)

- Every project ran CI on every push without anyone choosing it; the
  interview asked only for the platform. Fixed →
  [ADR-0015](../architecture/adr/0015-ci-asked-not-assumed.md).
- **Next step:** unchanged — the projects already started from Genesis get
  the v0.12.0–v0.16.0 checks (v0.16.0: does the project need its CI, and on
  which trigger).

## 2026-12-06 — The placeholder check at the bootstrap only (v0.15.0)

- Every project kept a CI step that failed on any double-brace placeholder
  for its whole life, though it only guards the bootstrap and a later
  placeholder may be on purpose. Fixed →
  [ADR-0014](../architecture/adr/0014-placeholder-check-at-bootstrap-only.md).
- **Next step:** unchanged — the projects already started from Genesis get
  the v0.12.0–v0.15.0 checks (v0.15.0: drop the "No placeholders left" step
  and its `automation.md` paragraph).

## 2026-12-06 — No decisions log (v0.14.0)

- The skeleton's decisions log wrote every decision twice, and three
  `AGENTS.md` rules lived only in fill comments the bootstrap deletes. Fixed →
  [ADR-0013](../architecture/adr/0013-no-decisions-log.md).
- Left for a later version: the rules the skeleton still restates in several
  files (the NEVER list, test-first, vendor isolation, the stack table in
  `AGENTS.md` §4 and `stack.md`, the session protocol).
- **Next step:** unchanged — the projects already started from Genesis get
  the v0.12.0–v0.14.0 checks.

## 2026-12-06 — One home per fact (v0.13.0)

- The skeleton made its always-read files grow with the project (repo map,
  §11 gotchas, `decisions.md` read every session). Fixed with the one-home
  rule and on-demand reading →
  [ADR-0012](../architecture/adr/0012-one-home-per-fact.md).
- **Next step:** the projects already started from Genesis get the v0.12.0
  and v0.13.0 checks; the owner's coordination notes list them.

## 2026-12-06 — Owner's git flow and plan-first (v0.12.0)

- Genesis compared against the owner's working rules: commit-on-ask (eight
  copies), the vibe lane without a plan, the spec lane planning after the
  spec, and a whole-suite gate on every change all contradicted them. Fixed
  with two §3 golden rules and pointers →
  [ADR-0011](../architecture/adr/0011-owner-git-flow-plan-first.md).
- **Next step:** the projects already started from Genesis get the same
  check; the owner's coordination notes list them.

## 2026-12-06 — Cursor dropped (v0.11.0)

- The owner no longer uses Cursor: both `.cursor/` rule files (product and
  workshop) are deleted, and every Cursor mention outside history files is
  removed from `templates/`, `GENESIS.md`, `README.md`, and `.gitignore`.
  The now-dead `*.mdc` glob left the placeholder/bootstrap greps.
- **Next step:** unchanged — validate with a real project started from a
  fresh clone; check that the final grep comes back empty.

## 2026-12-04 — Zero-trace bootstrap (v0.10.0)

- Audit of v0.9.0 against the owner's goal (no Genesis signature after
  bootstrap): four template files still named Genesis after a guard-clean
  fill, the version line was a deliberate trace, and about a dozen
  process-doc lines narrated the bootstrap. All removed or rewritten as
  present-state facts →
  [ADR-0010](../architecture/adr/0010-zero-trace-bootstrap.md).
- `GENESIS.md`: clone-only premise, step 1 always re-inits git, no version
  note, a "bootstrap check" in Verify (fill markers, `TODO(ci)`,
  self-exclusion), and a reviewed `genesis|skeleton` grep after
  self-deletion. `ci.yml` (template) keeps only the double-brace guard.
- Workshop: README documents the clone route; entry files and hook say
  "Cloned"; `CHANGELOG.md` header serves the workshop only.
- **Next step:** validate v0.10.0 with a real project started from a fresh
  clone; check that the final grep comes back empty.

## 2026-07-17 — Dogfood run findings applied (v0.9.0)

- The v0.8.0 protocol got its first end-to-end run (the founder's real
  project, bootstrapped as a throwaway): it executed DREAM → MATERIALIZE and
  ended green, with two mid-run repairs (git init; guard sequencing). The
  run's report — 15 findings plus a founder review round — was applied
  upstream in full as
  [ADR-0009](../architecture/adr/0009-dogfood-recalibration.md).
- `GENESIS.md`: build-first spine, options-form + propose-don't-transcribe
  ground rules, per-surface scoping in PRODUCT, explicit UI layer + license
  question in SHAPE & STACK, Claude Design return contract (handoff file +
  samples, pointer chain), and a nine-step MATERIALIZE (git baseline first,
  add-before-guard, marker enumeration, LICENSE write, strict single-trace
  cleanup).
- `templates/`: adoption-seed ADR deleted (fork ADRs start at 0001), memory
  seeds and README footer no longer mention Genesis (`context.md`'s version
  line is the one home), roadmap Phase 0 aligned with what bootstrap
  actually completes, stale lettered-section FILL refs fixed, `write-tests`
  FILL marker added. `docs/design/` stays out of the skeleton — MATERIALIZE
  creates it (README with the canonical pointer + build-from-handoff rule)
  only when a visual layer exists. Workshop entry files + hook now point
  forks at `GENESIS.md`.
- Same-day founder review tightened it (ADR-0009 items 11–13): DREAM is
  understand-only — first-users/stakes/budget questions and the bootstrap
  reality scan removed; market research moved to development-time spec-lane
  work (Market table ships as an empty living form) — the interview
  self-enters plan mode, the options form covers every founder with
  modern-tech recommendations, fresh git history became the rule, and the
  "Phase 1" residue (`AGENTS.md` §3, `conventions.md`, `automation.md`) +
  the workshop README's fork-order drift were cleaned.
- **Next step:** validation run — the founder re-bootstraps the same real
  project from a fresh fork on v0.9.0 as its actual start; feed any remaining
  friction back here.

## 2026-07-16 — GENESIS.md v2: founder-interview protocol (v0.8.0)

- Rewrote `GENESIS.md` ground-up per the locked Q&A decisions
  ([ADR-0008](../architecture/adr/0008-genesis-founder-interview.md)):
  single mode, seven challenge-first phases, adaptive to technical and
  non-technical founders, web search where freshness matters, assumption
  ledger, a design phase (founder-provided / agent-defined / Claude Design
  handoff; Interface-UX in `conventions.md` for non-visual shapes), and a
  MATERIALIZE step that sweeps the workshop, moves `templates/`, scaffolds a
  hello-world with one passing test + real CI, verifies locally, and prepares
  an unexecuted first commit. No version string, standards copy, tree, or
  per-file guide remains in the protocol.
- Root `README.md` and `context.md` updated to drop the "protocol is stale"
  interim notes.
- Same-session follow-ups: new `ideate` skill (option space before big
  decisions; portfolio rule added to `skills/README.md`), `vision.md` gained a
  living Market table, and every tool name-drop was replaced by
  research-at-wiring-time rules — a final sweep left placeholders carrying no
  suggested answers.
- **Next step:** dogfood run — bootstrap a throwaway sample project with the
  new protocol end-to-end and feed friction back into `GENESIS.md`.

## 2026-07-16 — Product/workshop split + process recalibration (v0.7.0)

- Verified an external 32-finding review file-by-file (its blockers were real:
  the vibe-lane test contradiction, the Mode-A/Mode-B divergence, guard blind
  spots, rules duplicated across files), then locked twelve decisions with the
  user and applied them —
  [ADR-0007](../architecture/adr/0007-product-workshop-split.md).
- The whole skeleton now lives in `templates/` (memory seeds included; old
  `README.txt` became `templates/README.md`); the root is Genesis's own
  workshop: minimal dev `AGENTS.md`, skill symlinks retargeted into
  `templates/skills/`, and live CI (no placeholder syntax outside `templates/`;
  a `templates/` diff without a CHANGELOG entry fails).
- Recalibrated the product's rules: test-first in both lanes, lane-bound
  specs, vendor isolation (SDK in one module), rejected-alternative ADR
  threshold, invariants single-homed in `AGENTS.md` §3. Fixed the dead
  upstream URL (`0xBeycan`) and ADR-0006's stray tool-syntax tail; reworded
  old entries here so the root carries no placeholder-like syntax.
- **Next step:** rebuild `GENESIS.md` from scratch (interview design session);
  its top note marks it stale until then.

## 2026-07-16 — Drop caveman (v0.6.0)

- Removed `skills/caveman/` + its `.claude/skills/` symlink. Trigger: ponytail's
  upstream benchmark table runs caveman as a terse-prose control and it lands
  **+7% tokens, +3% cost, +2% time** vs the no-skill baseline — the ~65%
  output-token claim is real but measures a layer agentic sessions barely spend
  on (tokens are input-dominated: file reads, tool results), while its always-on
  block is charged on every prompt. Its LOC benefit (-20%) is a strict subset of
  ponytail's (-54%).
- `.claude/settings.json` `UserPromptSubmit` hook now names `ponytail` only —
  the sole always-on skill. Swept the wrappers and docs that claimed two:
  `AGENTS.md` §8, `.cursor/rules/000-start-here.mdc`, `GENESIS.md` (tree, §4,
  §F), `README.md` tree, `skills/README.md`, `skills/ponytail/SKILL.md` notes.
- [ADR-0006](../architecture/adr/0006-drop-caveman-skill.md) records it and
  partially supersedes ADR-0004 (caveman half only; ponytail stands). ADR-0004
  marked split-status rather than edited. Skeleton bumped to **v0.6.0**.
- **Next step:** nothing pending from this change. Worth revisiting at the next
  upstream sync: ADR-0004 cites ponytail at "~80k★", which looks stale.

## 2026-07-12 — Cursor ships by default (v0.5.0)

- Added `.cursor/rules/000-start-here.mdc` to the skeleton: alwaysApply pure
  pointer (read order, always-on `ponytail`/`caveman`, end-of-session checklist
  pointer — no duplicated rule content). Claude Code and Cursor now both ship
  wired by default; Codex/Copilot/Gemini stay on-demand.
- Synced every place that stated the old on-demand-only policy: `AGENTS.md` §7,
  `GENESIS.md` §1 tree + §4 + §F wiring, `skills/README.md` §Wiring,
  `README.md` §Works with. Bumped skeleton to **v0.5.0**.
- Swept the skeleton for other "resets on fork" gaps: everything else is
  covered (README\* replaced by Mode B, memory templated/guarded, GENESIS.md
  deleted, CHANGELOG keep-or-delete, ADRs/skills inherited) — the one hole was
  **`LICENSE`** (MIT © upstream author, no placeholder → invisible to the
  guard). Interview §A now asks license + owner; Mode B step 3 rewrites it.
- Clarified the fork memory question: §6 step 1 now says forks **reset
  `progress.md`** (skeleton maintenance entries are upstream history;
  `CHANGELOG.md` carries it) while `decisions.md` keeps the inherited
  skeleton-decision lines. Interview §F now suggests Serena-style
  code-navigation MCP (post-scaffold) and stack-idiom pre-commit hooks
  (husky / `pre-commit`) — recommendations only; both are per-project installs,
  nothing to install in the skeleton itself.
- **Next step:** run the Genesis interview to fill the placeholders, or revisit issue
  templates/CODEOWNERS if/when a second contributor joins.

## 2026-07-11 — Governance hardening after full-skeleton audit

- Audited all 39 files. Verdict: session-start read set is ~3k tokens (net
  saving vs re-discovery); real risks were unbounded `progress.md` growth,
  wrapper drift, and skills not being natively discovered by tools. Recorded in
  [ADR-0005](../architecture/adr/0005-governance-hardening.md); skeleton is now
  **v0.4.0** (see `CHANGELOG.md`).
- Fixed drift: `CLAUDE.md` + `README.txt` were missing the test rule;
  `README.md` trees omitted `skills/` and `.github/`; the session ritual was
  copied verbatim in three places — `ai-session-protocol.md` is now canonical,
  `wrap-session` and `AGENTS.md` §2 point to it. `README.txt` slimmed to a pure
  pointer.
- New guards: `progress.md` rotation rule (>10 entries → archive all but newest
  5), wrapper re-sync step in the end-of-session checklist, prompt-cache
  stability rule for `AGENTS.md`, a placeholder grep check + commented CI
  step, `GENESIS.md` deletion added to the §6 bootstrap ritual.
- New files: `CHANGELOG.md` (skeleton versioning for forks), root `SECURITY.md`
  pointer, ADR-0005. `.claude/settings.local.json` added to `.gitignore`.
- Skill wiring: interview §F + `skills/README.md` §Wiring now generate native
  per-tool discovery (Claude Code `.claude/skills/` symlinks, Cursor rule
  pointer) so skill bodies load lazily; `automation.md` gained a cost-hygiene
  section (model routing, sub-agent fan-out).
- **Next step:** run the Genesis interview to fill the placeholders, or revisit issue
  templates/CODEOWNERS if/when a second contributor joins.

## 2026-07-11 — Vendor ponytail + caveman skills (less code, fewer tokens)

- Vendored two MIT upstreams as always-on built-in skills, distilled to their
  rulesets (no hooks/plugins): `skills/ponytail/` (the "does this need to
  exist" ladder — YAGNI → reuse → stdlib → native → dep → one line → minimum)
  and `skills/caveman/` (terse chat output, ~65% fewer output tokens; never
  compresses repo files). Recorded in
  [ADR-0004](../architecture/adr/0004-vendor-ponytail-caveman-skills.md).
- Reconciled with existing governance instead of copying blindly: ponytail's
  minimal self-check rule is overridden by test-first (ADR-0003); its
  no-single-impl-abstraction rule yields to provider independence; caveman got
  a hard repository-file boundary; wenyan levels trimmed.
- No existing rules turned out redundant — division of labor documented:
  `clean-code` = shape of code, `ponytail` = amount of code, `caveman` = chat
  output. Cross-references added in `clean-code`.
- Updated the skill lists in `AGENTS.md` §8, `GENESIS.md` §1 tree + interview
  §F (also added the previously missing `write-tests` there), `skills/README.md`.
- Evaluated and rejected context-compression proxies (Headroom): machine-level,
  ~15–20% realistic gain for coding agents, provider-cache/quality risk —
  rationale in ADR-0004.
- **Next step:** run the Genesis interview to fill the placeholders, or revisit issue
  templates/CODEOWNERS if/when a second contributor joins.

## 2026-06-19 — Close governance gaps (security, logging, PR template, CI doc)

- Added `docs/process/security.md` (secrets, authz, input, dependency/supply-chain
  hygiene, vuln disclosure) and a **Logging & observability** section in
  `conventions.md` (structured logs, levels, no secrets/PII in logs, correlation).
- Added `.github/pull_request_template.md` with the DoD checklist embedded (user
  reviews even solo, so PRs are kept).
- Fixed `automation.md` doc drift: it claimed CI runs on push/PR while `ci.yml` is
  `workflow_dispatch`-only — now states the template runs on dispatch and you
  switch the trigger when commands are filled (no CI trigger added per decision).
- Added a stack-agnostic **performance/SLO** question to the interview (GENESIS §D);
  fixed a duplicate `workflow.md` line in the §1 tree.
- Added `skills/write-tests/` so the test-first discipline has a ritual; wired
  `security.md` into `docs/README.md`, the DoD, and GENESIS §1/§4.
- Deliberately skipped (per decision): CI auto-trigger, CHANGELOG (progress.md
  covers it pre-release), data-layer process doc (DB+migration questions suffice),
  `.env.example` (created per project), slash commands (agent-agnostic).
- **Next step:** run the Genesis interview to fill the placeholders, or revisit issue
  templates/CODEOWNERS if/when a second contributor joins.

## 2026-06-19 — Bake test-first discipline into the skeleton

- Testing was implicit (a CI slot + a DoD checkbox + a placeholder) and read as
  optional. Made it first-class across the governance: `AGENTS.md` golden rule +
  NEVER, `GENESIS.md` interview §F + standards §5 + NEVER, the `workflow.md` loop
  (`READ → SPEC → TEST → PLAN → BUILD → VERIFY → RECORD → COMMIT`) and its
  invariants, `definition-of-done.md`, and a real `conventions.md` §Testing.
- Recorded the decision in [ADR-0003](../architecture/adr/0003-test-first-discipline.md)
  (refines the spec-lane loop from ADR-0002); runner stays a stack choice.
- **Next step:** consider a `skills/write-tests/` skill and adding `push`/`pull_request`
  triggers to `ci.yml`; otherwise run the Genesis interview to fill the placeholders.
