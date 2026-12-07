# ADR-0011: Commit and push after verification; plan first in both lanes

## Status

Accepted — amended by
[2026-12-07-agents-md-is-a-signpost](2026-12-07-agents-md-is-a-signpost.md): the Git rule and Plan first
live in the owner's own instructions; `AGENTS.md` keeps the plan's format.

## Context

The skeleton told agents to commit only when asked, in eight places (the
product's NEVER list, conventions, workflow, session protocol, wrap-session,
`GENESIS.md` twice, the workshop's `AGENTS.md`), and the bootstrap ended with a
prepared, unexecuted first commit. The owner's working rules, which every
project started from Genesis runs under, say the opposite: work and commit on
the checked-out branch, push after each verified commit when the branch tracks
a remote, never force-push, open a PR or a branch only when asked, `main` until
the first release and `alpha` after it, the release last. The two sets
contradicted each other in every project.

The same comparison found three more conflicts: the vibe lane skipped the plan
(the owner's rule is a plan and the user's go before any change, in all
work), the spec lane planned only after writing the spec and the test, and the
Definition of Done and `write-tests` ran the whole suite on every change (the
owner's gate is lint, typecheck and the tests the change affects; the full
suite runs in CI and before a release).

## Decision

- `templates/AGENTS.md` §3 holds two new golden rules, their one home:
  **Plan first, both lanes** and **Git** (the flow above). The NEVER item
  "Auto-commit without being asked" is gone; every other copy points at §3.
- Rejected: keeping commit-on-ask. It contradicted the rules the skeleton's
  projects actually run under, so every session had to resolve the conflict
  by hand.
- The vibe lane is READ → PLAN → TEST → BUILD → RECORD; the spec lane plans
  right after READ.
- The test gate is the tests the change affects (the runner's affected-test
  mode where the stack has one); the full suite runs in CI and before a
  release.
- The bootstrap makes the project's first commit; nothing is pushed, since the
  project has no remote yet.

## Consequences

- Verified work lands in git without a round trip; a pushed branch is always
  the verified state.
- An agent that skips verification now commits unverified work: the
  Definition of Done gate carries the whole weight.
- A project that prefers commit-on-ask has to change §3 itself.
