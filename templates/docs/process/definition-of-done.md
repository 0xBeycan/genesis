# Definition of Done

A change is **not done** until every applicable box is checked. This is a gate,
not a wish list.

- [ ] **Spec** — spec-lane work has its `docs/features/<name>.md`, current;
      vibe-lane work is recorded in its commit message.
- [ ] **Code** — follows `skills/clean-code` and `skills/ponytail`; every
      changed line traces to the request, the gate or the cause fixed.
- [ ] **Lint**, **typecheck** (if the stack is typed) and **format** pass.
- [ ] **Tests** — per `skills/write-tests`: the tests the change affects pass
      (`commands.md`). The full suite, with the dependency audit, runs when
      `alpha` goes into `main` (before the first release: when a version is
      released) and in CI where the project has one — not after every change.
- [ ] **Security** — `security.md` holds for the change.
- [ ] **Design** — respects the design system (if there is a UI).
- [ ] **ADR** — one for every rejected alternative (`skills/write-adr`).
