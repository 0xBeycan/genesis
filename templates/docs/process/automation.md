# Automation — make the gate enforce itself

The Definition of Done is only real if something checks it. Its per-change
gate (lint, typecheck, the tests the change affects) runs locally on every
change; the full suite runs where `definition-of-done.md` (Tests) says.
Further automation (CI, hooks) is added when the user chooses it.

## CI

A project has CI only when the user chooses it: asked at the bootstrap, or
later at the user's word (a team, branches merged by others and outside pull
requests are the usual reasons to propose it). Then
`.github/workflows/ci.yml` defines the quality gate (install · lint ·
typecheck · test · audit · build) on the trigger the user chose; its
commands mirror `commands.md`. Replace with your platform's CI if not GitHub.
From the first release, PR review or a required check on the default branch
may be proposed too; each is added only at the user's word.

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
- **Fan out broad read-only searches** to sub-agents (`workflow.md`,
  Multi-agent work) instead of filling the main context with file dumps. Once
  the codebase outgrows grep, a symbol-level code-navigation MCP becomes worth
  wiring — research the current options at that moment, not from memory, and
  never on day one.
