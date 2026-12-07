# Automation — make the gate enforce itself

The Definition of Done is only real if something checks it. Its per-change
gate (lint, typecheck, the tests the change affects) runs locally on every
change; the full suite runs where `definition-of-done.md` (Tests) says.
Further automation (CI, hooks) is added when the user chooses it, so the gate
doesn't depend on anyone remembering.

## CI

A project has CI only when the user chooses it: asked at the bootstrap, or
later at the user's word (a team, branches merged by others and outside pull
requests are the usual reasons to propose it). Then
`.github/workflows/ci.yml` defines the quality gate (install · lint ·
typecheck · test · audit · build) on the trigger the user chose; its
commands mirror `AGENTS.md` §6. Replace with your platform's CI if not GitHub.

## Local / pre-commit (when the user wants one)

A git pre-commit (or pre-push) hook runs the per-change gate before code
leaves the machine: lint, format, typecheck and the tests the change affects
(the runner's affected-test mode). Use the stack's current idiom and verify it
with a quick search when wiring it — hook managers change faster than this
file. The full suite stays out of hooks; it runs where
`definition-of-done.md` (Tests) says.

## Cost hygiene (agent sessions)

- **Model routing:** where the tool allows it, run mechanical vibe-lane tasks
  (renames, doc edits) on a cheaper/faster model and keep the strong model
  for architecture, debugging, every fix (its root cause comes first), and
  spec-lane work.
- **Fan out broad read-only searches** to sub-agents (`AGENTS.md` §10) instead
  of filling the main context with file dumps. Once the codebase outgrows
  grep, a symbol-level code-navigation MCP becomes worth wiring — research
  the current options at that moment, not from memory, and never on day one.
- **Prompt-cache stability:** see `ai-session-protocol.md` — keep `AGENTS.md`
  churn-free; session state belongs in commit messages.

## Maturity gates

- **Before the first release:** the vibe lane is the default; CI only if the
  user chose one.
- **From the first release** (work moves to `alpha`, `AGENTS.md` §3): the
  user decides whether the spec lane becomes the default for load-bearing
  work (`workflow.md`). CI, PR review or a required check on the default
  branch is proposed to the user and added only at the user's word. Nothing
  switches on its own.

> Automation enforces the invariants from `workflow.md`; it never replaces the
> end-of-session wrap-up and the commit that records the work
> (`skills/wrap-session`).
