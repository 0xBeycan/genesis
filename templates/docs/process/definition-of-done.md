# Definition of Done

A change is **not done** until every applicable box is checked. This is a gate,
not a wish list.

- [ ] **Spec** — spec-lane work has an up-to-date `docs/features/<name>.md`;
      vibe-lane work is recorded in its commit message
      (`conventions.md` §Commits & branches).
- [ ] **Code** — within module boundaries; every changed line traces to the
      request, the gate or the cause fixed; nothing the change made unused
      is left behind; comments explain "why"; English.
- [ ] **Contracts** — schemas/types exist before the code that depends on them.
- [ ] **Lint** passes.
- [ ] **Typecheck** passes (if the stack is typed).
- [ ] **Tests** — a stack-appropriate runner is configured; new/changed behavior
      started from a failing test (both lanes); the tests the change affects
      pass (through the runner's affected-test mode where the stack has one);
      the full suite, with the dependency audit (`docs/process/security.md`),
      runs when `alpha` goes into `main` (before the first release: when a
      version is released) and in CI where the project has one — not after
      every change.
- [ ] **Format** applied.
- [ ] **Security** — no secrets/PII committed or logged; authorization is
      deny-by-default; new deps vetted (`docs/process/security.md`).
- [ ] **Design** — respects the design system (if there is a UI).
- [ ] **Docs** — the roadmap item the work finishes is ticked; ADR added if an
      alternative was rejected (`AGENTS.md` §3).
