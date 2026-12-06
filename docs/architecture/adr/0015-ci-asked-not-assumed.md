# ADR-0015: CI is asked at the bootstrap, never assumed

## Status

Accepted — amended by [ADR-0016](0016-working-rules-follow-the-owner.md):
CI is added later only at the user's word; no maturity gate adds it.

## Context

The skeleton's `ci.yml` came with `on: [push, pull_request]`, and the
interview asked only for the CI platform. Every project ran its whole gate on
every push without anyone choosing it. A solo project runs its tests locally on
every change, so that second run adds nothing; CI pays off once others merge
into the project: a team, branches merged by others, outside pull requests.

## Decision

- SHAPE & STACK asks whether the project needs CI yet and when it runs, as an
  option set with the recommendation for that project: none for now when it
  is solo, on pull requests into the default branch when it is a team or takes
  outside pull requests.
- The skeleton's `ci.yml` ships no trigger, only a fill marker, so the
  bootstrap check fails until the answer is written. With no CI for now,
  MATERIALIZE deletes `.github/workflows/`.
- The skeleton's docs speak of CI only where the project has one; the maturity
  gate adds it if there is none.
- Rejected: CI on every push by default. It repeats the local run for a solo
  project and nobody chose it.
- Rejected: a fixed pull-request trigger by default. It is still a choice made
  for the project instead of with it.

## Consequences

- A project gets the CI its user chose, or none, and its docs say which.
- Adding CI later is a project decision, prompted by the maturity gate.
