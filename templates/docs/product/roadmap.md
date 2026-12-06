# Roadmap

Legend: `[ ]` todo · `[~]` in progress · `[x]` done

## Phase 0 — Foundation

<!-- GENESIS:FILL — tick every box below at MATERIALIZE (bootstrap itself does
this work), then delete this comment. -->

- [ ] Governance in place: rules, docs tree, memory bank
- [ ] Vision, stack and roadmap recorded; `LICENSE` written
- [ ] Hello-world scaffold with one passing smoke test
- [ ] CI as chosen at the bootstrap: the trigger and real commands in
      `.github/workflows/ci.yml` (↔ `AGENTS.md` §6), or none for now

## Phase 1+ — Features (vibe lane default)

<!-- GENESIS:FILL — one phase per feature cluster, named from the PRODUCT
surface scoping; each phase says what "done" means. An existing prototype
becomes its own named port phase, with its location and quirks in that
phase's entry. -->

- [ ] {{...}}

## Maturity gate — at alpha/beta

- [ ] Switch the **default lane to spec** + adopt **PR review** ceremony
- [ ] CI (added now if there is none) becomes a required, blocking gate on
      the default branch

---

> **Continuous (every phase):** pick a lane (`docs/process/workflow.md`) · obey
> the shared invariants · record decisions (ADR when an alternative was
> rejected) · DoD gate · update the memory bank every session.
