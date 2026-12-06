# ADR-0014: The placeholder check runs once, at the bootstrap

## Status

Accepted

## Context

The skeleton's `ci.yml` shipped a "No placeholders left" step, and
`automation.md` described it, so every project kept failing its CI on a
double-brace placeholder for its whole life. What the step guards is the
bootstrap: no placeholder of the skeleton may survive MATERIALIZE. A
placeholder a project writes later may be there on purpose. And the step never
ran during the bootstrap itself: the project has no remote, so its CI first
runs after hand-over. `GENESIS.md` step 6 already runs the same grep, with the
fill markers and unwired CI steps, before the first commit.

## Decision

- The step leaves the skeleton's `ci.yml`, and its paragraph leaves
  `automation.md`.
- `GENESIS.md` step 6 owns the check: it runs once, before the first commit,
  and the project ships no placeholder check.
- Rejected: keeping the step in the project's CI. It outlives the bootstrap it
  guards and fails on a placeholder kept on purpose.
- Rejected: shipping the step and deleting it at MATERIALIZE. It adds a step
  for a check `GENESIS.md` already runs.

## Consequences

- A project's CI and docs carry nothing about the skeleton's placeholders.
- The workshop's own CI keeps its guard: no placeholder syntax outside
  `templates/`.
