# ADR-0013: No decisions log in the skeleton; rules outside fill comments

## Status

Accepted

## Context

The skeleton's `docs/memory/decisions.md` wrote every locked decision a second
time: a one-line summary beside the ADR that already records it, kept in step
by hand. The ADR folder's descriptive file names already index the decisions.
Separately, three `templates/AGENTS.md` rules lived only inside fill comments
(the repo map's top-level-only rule, the commands mirroring `ci.yml`, entry
files for other tools once in use), and the bootstrap deletes fill comments, so
every project lost them. The title and opening note still carried the "Single
Source of Truth" slogan that ADR-0012 replaced.

## Decision

- `templates/docs/memory/decisions.md` is removed. An ADR records a decision
  with a rejected alternative; the ADR file names are the index; every other
  decision is written where it applies. `GENESIS.md` writes the interview's
  objections and overrules as ADRs at MATERIALIZE.
- The three rules move out of the fill comments into their sections' bodies.
- `templates/AGENTS.md` is titled `AGENTS.md`; its opening note is gone (§3,
  One home per fact, holds it).
- Rejected: keeping `decisions.md` as a summary log. A summary is a second copy
  of the ADR and drifts from it.

## Consequences

- A decision is written once. Finding one means listing `docs/architecture/adr/`.
- The rules a project runs under survive the bootstrap.
