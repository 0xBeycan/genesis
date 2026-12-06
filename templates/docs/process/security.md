# Security

Baseline security expectations for every change; the principles below hold
from day one. The detailed companion to the
**Security** line in `definition-of-done.md` and the **deny-by-default** rule in
`conventions.md`.

## Secrets

- **Never commit secrets.** No keys, tokens, passwords, or `.env` files in git
  (`.gitignore` already blocks `.env*`, `*.pem`, `*.key`). Provide a
  `.env.example` with empty/placeholder values when env vars exist.
- **Secrets come from the environment / a secret manager,** never from source.
- **Never log a secret or PII** — see `conventions.md` §Logging & observability.
- If a secret leaks, **tell the user at once**: the fix is to rotate it
  first, then scrub history. Both are the user's call — rotating acts on an
  outside service, and scrubbing pushed history needs a force-push, which
  the agent never does.

## Authorization & input

- **Deny by default.** Grant access explicitly; the absence of a rule means "no".
- **Validate and sanitize everything crossing a boundary** — request input, file
  contents, env, third-party responses. Trust nothing from the edge.
- **Parameterize queries / escape output;** never build queries or markup by
  string concatenation of untrusted input.
- **Least privilege** for tokens, DB roles, and service accounts.

## Dependencies & supply chain

- **Commit the lockfile** so builds are reproducible.
- **Pin / constrain versions;** review what a new dependency pulls in before
  adding it. Prefer fewer, well-maintained deps.
- **Vulnerability audit** (the audit command in `AGENTS.md` §6) runs when a
  dependency is added or changed, and wherever the full suite runs
  (`definition-of-done.md`, Tests; the audit step in `.github/workflows/ci.yml`
  when the project has CI); it is not part of the per-change gate. Update
  bots that open pull requests are added only when the user asks.
- **License check** — confirm new deps' licenses are compatible with the project.

## Reporting a vulnerability

- The reporting channel lives in the root `SECURITY.md` (the file GitHub's
  Security tab surfaces) — that is its single home; don't duplicate it here.
  Do **not** open a public issue for an unpatched vulnerability.

## Review

- Security-sensitive changes (auth, crypto, input handling, new dependency,
  anything touching secrets) are named as such in the plan, which then
  carries the **spec-lane** steps and an extra pass (`skills/review-own-diff`);
  work that turns security-sensitive mid-way is a step outside the plan
  (`AGENTS.md` §3).
