# Roadmap

Legend: `[ ]` todo · `[x]` done — ticked in the commit that finishes the item

## Phase 0 — Foundation

- [ ] Governance in place: rules, docs tree, skills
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

## First release — when the user calls it

- [ ] The user decides whether the default lane changes, whether changes are
      reviewed through PRs, and whether CI runs and on which trigger
      (`docs/process/workflow.md`, `docs/process/automation.md`). Nothing
      switches on its own; a PR is
      opened only when the user asks.

---

> **Continuous (every phase):** pick a lane (`docs/process/workflow.md`) · obey
> the shared invariants · record decisions (ADR when an alternative was
> rejected) · DoD gate · tick the finished item and commit as the last step
> of each agreed plan (`docs/process/ai-session-protocol.md`, End of session).
