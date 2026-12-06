# Automation — make the gate enforce itself

The Definition of Done is only real if something checks it. The tests run
locally on every change; add the rest as the project solidifies, so the gate
doesn't depend on anyone remembering.

## CI

A project has CI once it needs a second run of its gate: a team, branches
merged by others, outside pull requests. Then `.github/workflows/ci.yml`
defines the quality gate (install · lint · typecheck · test · build) on the
trigger chosen for it; its commands mirror `AGENTS.md` §6. Replace with your
platform's CI if not GitHub.

## Local / pre-commit (optional)

A git pre-commit (or pre-push) hook can run lint + format + tests before code
leaves the machine. Use the stack's current idiom and verify it with a quick
search when wiring it — hook managers change faster than this file. Keep
hooks fast; leave the slow checks to CI where the project has one.

## Cost hygiene (agent sessions)

- **Model routing:** where the tool allows it, run trivial vibe-lane tasks
  (renames, small fixes, doc edits) on a cheaper/faster model and keep the
  strong model for architecture, debugging, and spec-lane work.
- **Fan out broad read-only searches** to sub-agents (`AGENTS.md` §10) instead
  of filling the main context with file dumps. Once the codebase outgrows
  grep, a symbol-level code-navigation MCP becomes worth wiring — research
  the current options at that moment, not from memory, and never on day one.
- **Prompt-cache stability:** see `ai-session-protocol.md` — keep `AGENTS.md`
  churn-free; session state belongs in the memory bank.

## Maturity gates

- **Pre-alpha:** vibe lane is the default; CI only if the project chose one.
- **Alpha/beta and after:** spec lane + **PR review** become the default; CI
  (added now if there is none) is a required, blocking gate on the default
  branch.

> Automation enforces the invariants from `workflow.md`; it never replaces the
> end-of-session memory update (`skills/wrap-session`).
