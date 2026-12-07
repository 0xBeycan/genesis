# Conventions

Keep only what applies to this project's stack; fill the stack-specific parts
as they are decided. Code-shape rules live in `skills/clean-code`, testing
rules in `skills/write-tests`, security rules in `security.md`.

## Naming & structure

- {{stack-specific naming rules}}

## API shape (if applicable)

- Consistent success/error envelopes.
- {{realtime event naming, if any}}

## Logging & observability

How anyone (agent or human) understands what the running system did and why it
failed. The runner/library is stack-specific; the rules are not.

- **Structured logs** (key-value / JSON), not bare strings — machine-greppable.
- **Use levels deliberately:** `debug` (dev detail) · `info` (notable events) ·
  `warn` (recoverable) · `error` (needs attention). No `info`-spam in hot paths.
- **No secret or PII in a log** (`security.md`).
- **Correlate** related work with a request/trace id so one operation is
  followable end to end.
- **Errors carry context** — what was being done, with which inputs (redacted),
  and the cause.
- **Surface failures** — metrics/health/traces ({{tooling, if any}}) arrive
  when the user puts them on the roadmap; nothing is built for them before.

## Commits & branches

- Convention: {{COMMIT_CONVENTION}} _(default: Conventional Commits)_.
- **The commit message is the project's record** — there is no separate
  progress log, so parallel work never collides in one. Its body says why the
  change was made, any dead end worth keeping, the roadmap item it finishes,
  and the next step when the work leaves one. It names no person and no
  agent: git records the author.
- Commit, push, branch and PR flow: the user's own instructions.
- **A release comes last:** everything that names or describes the version is
  updated and committed before it, and checked against that version just
  before it is published — never publish and fix the docs after.
