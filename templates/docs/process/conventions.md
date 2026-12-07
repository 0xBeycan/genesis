# Conventions

Keep only what applies to this project's stack; fill the stack-specific parts
as they are decided.

## Naming & structure

- Small, single-responsibility files. No god classes.
- Domains don't import each other directly; shared contracts live in one place.
- {{stack-specific naming rules}}

## API shape (if applicable)

- Consistent success/error envelopes.
- Errors are typed and logged with context; never swallow them silently.
- {{realtime event naming, if any}}

## Logging & observability

How anyone (agent or human) understands what the running system did and why it
failed. The runner/library is stack-specific; the rules are not.

- **Structured logs** (key-value / JSON), not bare strings — machine-greppable.
- **Use levels deliberately:** `debug` (dev detail) · `info` (notable events) ·
  `warn` (recoverable) · `error` (needs attention). No `info`-spam in hot paths.
- **Never log secrets or PII** — no tokens, passwords, full payloads, emails.
  Redact at the boundary.
- **Correlate** related work with a request/trace id so one operation is followable
  end to end.
- **Errors carry context** — what was being done, with which inputs (redacted),
  and the cause. Never swallow an error silently.
- **Surface failures** — metrics/health/traces ({{tooling, if any}}) arrive
  when the user puts them on the roadmap; nothing is built for them before.

## Authorization

- **Deny by default.** Grant explicitly. Details: `security.md`.

## Validation & config

- Validate input at boundaries. Configuration via env; never commit secrets.

## Testing

Tests are mandatory, not optional. The runner is stack-specific; the discipline
is not.

- **The runner** — `{{TEST_RUNNER}}`, chosen for the stack, with its
  affected-test mode where the stack has one. Both commands live in
  `AGENTS.md` §6 (and the full-suite one in `.github/workflows/ci.yml` when
  the project has CI): the affected tests run on every change, the full
  suite where `definition-of-done.md` (Tests) says.
- **Test-first, both lanes.** Behavior-changing code starts from a failing
  test (or executable acceptance check) — in the vibe lane too. An agent has
  no gut feeling for regressions; the failing test is its feedback loop. A
  refactor or a rebuild that keeps the job the same starts with the existing
  tests passing and ends with them still passing.
- **Behavior-changing code ships with a test.** Bug fix → a test that fails
  before the fix for every case its cause reaches (`AGENTS.md` §3, Root
  cause), then one fix for all. New behavior → a test that pins it.
- **Levels** _(use what applies to the stack)_:
  - **Unit** — pure logic / single module, no I/O. The bulk of the suite.
  - **Integration** — module-to-module and real adapters (db, queue, HTTP).
  - **End-to-end / contract** — user-visible flows and public contracts.
- **Test behavior, not implementation.** Assert on observable outcomes and
  contracts so refactors don't break the suite.
- **Vendor isolation, contract-tested at two.** A vendor SDK is imported in
  exactly one module; when a second implementation arrives, every implementation
  is verified against the same contract test.
- **No coverage target.** Every behavior the change adds or fixes has a test
  that pins it; tests are never written to raise a percentage.
- **Keep the suite green and fast.** A red main branch blocks merges; no skipped
  or flaky tests left in.

## Commits & branches

- Convention: {{COMMIT_CONVENTION}} _(default: Conventional Commits)_.
- **The commit message is the project's record** — there is no separate
  progress log, so parallel work never collides in one. Its body says why the
  change was made, any dead end worth keeping, the roadmap item it finishes,
  and the next step when the work leaves one. It names no person and no
  agent: git records the author.
- Commit, push, branch and PR flow: `AGENTS.md` §3 (Git).
