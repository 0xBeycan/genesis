# ADR-0016: The skeleton's working rules follow the owner's

## Status

Accepted — amended by
[2026-12-07-agents-md-is-a-signpost](2026-12-07-agents-md-is-a-signpost.md): the owner's rules are
pointed to, not copied into the skeleton.

## Context

Every project started from Genesis runs under its owner's global working
rules (the agent tool's user-level instructions): plan first and wait for the
go, a question gets an answer and no action, root cause and the whole problem
mapped before the first fix, surgical changes, dead code removed but code kept
in a comment with its reason left alone, the per-change gate (lint, typecheck,
the affected tests) with the full suite in CI and before a release, never
report unverified work as working, the git flow, an English repo, and spending
or outside actions only with the owner's approval. A line-by-line comparison
found the skeleton telling agents to act against those rules in more than
eighty places, and the cause behind most of them: the skeleton's `AGENTS.md` never
said where it stands next to the user's own instructions, while `CLAUDE.md`
and `README.md` called it the single source of truth holding all rules.

The largest groups:

- `ponytail` was on in every response through the prompt hook, with "ship the
  lazy version and question it in the same response", "code first" and "the
  shortest path to done", so questions and plans got code, and a patch could
  pass for a root-cause fix.
- The end-of-session ritual edited the memory bank and committed after every
  session, one that only answered questions included.
- `clean-code` deleted commented-out code even with its reason beside it.
- The repo language was a choice; the command table had one `test` row, so
  the full suite ran after every change; a ≥80% coverage default added a gate;
  scanners joined the per-change gate.
- CI, PR review and a required check switched on by themselves at "alpha/beta",
  a stage the agent judged.
- `GENESIS.md` cast the agent as the founding CTO who picks the tools, asked
  the go on decisions instead of a plan, treated the founder's picks as
  candidates and pushed back without limit, accepted one search hit as
  evidence, ticked Phase 0's boxes and wrote its "verified" progress entry
  before anything was verified, and resumed a broken run without a new go.
- `ideate` converged on a product angle, name or design direction itself.

## Decision

- The owner's working rules come first. `templates/AGENTS.md` opens by saying
  its rules add to the user's own instructions and never override them; the
  wrappers call it the single source of the project's rules, not of all rules.
- Every place found is rewritten to the owner's rule, in its own file's
  voice: `ponytail` runs on coding tasks inside Plan first; the session-end
  ritual is a step of an agreed plan; dead code and comments follow the
  owner's rule; the repo is English; the gate is per change, the full suite
  in CI, when `alpha` goes into `main` and before a release, with an
  affected-test row and a full-suite row in `AGENTS.md` §6; no coverage
  target; CI, PR review and required checks only at the user's word; the
  interview asks the go on a plan, makes the choices the evidence settles
  and recommends the rest, challenges once, and ticks Phase 0 only after the
  checks pass; `ideate` recommends and the user picks.
- This amends [ADR-0002](0002-two-lane-workflow.md) (PR review after
  alpha/beta), [ADR-0003](0003-test-first-discipline.md) (the coverage floor),
  [ADR-0004](0004-vendor-ponytail-caveman-skills.md) (`ponytail` always on),
  [ADR-0008](0008-genesis-founder-interview.md) (the founding-CTO framing and
  unbounded push-back) and [ADR-0015](0015-ci-asked-not-assumed.md) (the
  maturity gate adding CI).
- v0.17.0 follow-up: the default lane after the first release is the user's
  call too, like CI and PR review. The rules the first pass wrote into
  several files (a step outside the plan, decisions, root cause, code kept in
  a comment) each get one home in `templates/AGENTS.md` §3, and every other
  file points there ([ADR-0012](0012-one-home-per-fact.md)). The dependency
  audit gets an `AGENTS.md` §6 row and a CI step, so it runs with the full
  suite.
- Rejected: keeping Genesis's own looser rules (ship first and ask after, a
  ritual every session, automatic maturity gates) beside the owner's. Every
  session of every project had to settle the conflict by hand, and an agent
  that read only the project file broke the owner's rules.
- Rejected: copying the owner's rules into the skeleton. Genesis is public and
  generic; it states its own rules so they never contradict the owner's, and
  points at the user's instructions for the rest.

## Consequences

- An agent in a project started from Genesis gets one set of working rules;
  where the project file is silent or disagrees, the user's instructions
  decide.
- Agents ask more and act less on their own: plans wait for the go, decisions
  the evidence leaves open go to the user, CI and PR review wait for the
  user's word.
- Projects already started from Genesis need the same changes in their own
  copies.
