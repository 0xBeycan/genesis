# Decisions

> One short line per locked decision, newest on top, linking its ADR.

- The skeleton's working rules follow the owner's (v0.17.0): `AGENTS.md`
  adds to the user's instructions, never overrides them; every conflicting
  rule, skill, hook and process doc is rewritten to the owner's rule →
  [ADR-0016](../architecture/adr/0016-working-rules-follow-the-owner.md)
- CI is asked at the bootstrap, never assumed (v0.16.0): no default trigger;
  none for now is a valid answer →
  [ADR-0015](../architecture/adr/0015-ci-asked-not-assumed.md)
- The placeholder check runs once, at the bootstrap (v0.15.0): the skeleton's
  `ci.yml` ships none; `GENESIS.md` step 6 owns it →
  [ADR-0014](../architecture/adr/0014-placeholder-check-at-bootstrap-only.md)
- No decisions log in the skeleton (v0.14.0): the ADR file names are the
  index; rules leave the fill comments the bootstrap deletes →
  [ADR-0013](../architecture/adr/0013-no-decisions-log.md)
- One home per fact (v0.13.0): `AGENTS.md` holds only what does not grow
  with the project; repo map top-level only; §11 gotchas removed; a session
  reads `AGENTS.md`, `context.md`, `progress.md` up front, the rest on demand;
  `overview.md` is shape, not inventory →
  [ADR-0012](../architecture/adr/0012-one-home-per-fact.md)
- Git and plan-first (v0.12.0): commit and push after verification (the
  owner's git flow) replaces commit-on-ask; a plan and the user's go in both
  lanes; the test gate is the affected tests, the full suite in CI and before
  a release; the bootstrap makes the first commit →
  [ADR-0011](../architecture/adr/0011-owner-git-flow-plan-first.md)
- Cursor dropped (v0.11.0): Claude Code is the only pre-wired tool; Cursor
  joins the on-demand tools (supersedes the v0.5.0 line below) →
  `CHANGELOG.md` v0.11.0
- Zero-trace bootstrap (v0.10.0): a materialized project names, links, or
  versions Genesis nowhere (version line dropped, supersedes single-trace);
  bootstrap-only checks live in `GENESIS.md`, `ci.yml` keeps only the
  double-brace guard; clone is the only entry route (template and fork
  rejected: both keep a permanent link); `ponytail` ships its MIT `LICENSE` →
  [ADR-0010](../architecture/adr/0010-zero-trace-bootstrap.md)
- Dogfood recalibration (v0.9.0): build-first spine, understand-don't-vet
  DREAM (market research deferred to development), plan-mode interview,
  options-form questions for every founder, propose-don't-transcribe,
  per-surface scoping before CONFIRM, Claude Design return contract,
  fresh-history + guard resequencing, LICENSE restored, Genesis single-trace
  in forks (adoption-seed ADR killed; fork ADRs start at 0001) →
  [ADR-0009](../architecture/adr/0009-dogfood-recalibration.md)
- GENESIS.md v2: single-mode, seven-phase, challenge-first founder interview;
  design phase with Claude Design handoff option; bootstrap ends with a green
  hello-world and a prepared first commit →
  [ADR-0008](../architecture/adr/0008-genesis-founder-interview.md)
- Product/workshop split: the skeleton lives in `templates/` (root = Genesis
  workshop); test-first both lanes; lane-bound specs; vendor isolation (SDK in
  one module); ADR threshold = rejected alternative; version single-sourced in
  `CHANGELOG.md` →
  [ADR-0007](../architecture/adr/0007-product-workshop-split.md)
- Dropped `caveman`: benchmarked +7% tokens / +3% cost vs baseline, so it cost
  more than it saved; `ponytail` is the sole always-on skill →
  [ADR-0006](../architecture/adr/0006-drop-caveman-skill.md)
- Cursor entry file + skill pointer ship by default (like Claude Code); other
  tools stay on-demand → `CHANGELOG.md` v0.5.0
- Governance hardening: progress rotation, canonical session ritual, skeleton
  versioning (`CHANGELOG.md`), native per-tool skill wiring, bootstrap
  placeholder guard, post-bootstrap `GENESIS.md` removal →
  [ADR-0005](../architecture/adr/0005-governance-hardening.md)
- Vendored `ponytail` (minimal-code discipline) + `caveman` (terse chat output)
  as always-on built-in skills; context-compression proxies (Headroom) rejected →
  [ADR-0004](../architecture/adr/0004-vendor-ponytail-caveman-skills.md)
- Test-first discipline with a stack-appropriate runner; tests are first-class,
  not optional →
  [ADR-0003](../architecture/adr/0003-test-first-discipline.md)
- Two-lane workflow (strict vibe + spec) with shared invariants; full SDD/PR
  ceremony deferred to post-alpha/beta →
  [ADR-0002](../architecture/adr/0002-two-lane-workflow.md)
- Adopted the Genesis agent-first governance model →
  [ADR-0001](../architecture/adr/0001-adopt-genesis-governance.md)
