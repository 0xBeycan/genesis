# Commands

When the project has CI, `.github/workflows/ci.yml` runs the lint, typecheck,
full-suite test, audit and build commands below; when a command changes,
change both together.

<!-- GENESIS:FILL — filled at bootstrap (hello-world scaffold); the audit row
gets the ecosystem's current dependency-audit command; drop the typecheck row
if the stack is untyped, the audit row if there are no dependencies. -->

| Command     | What it does |
| ----------- | ------------ |
| `{{...}}`   | install      |
| `{{...}}`   | dev / run    |
| `{{...}}`   | lint         |
| `{{...}}`   | typecheck    |
| `{{...}}`   | test — affected (per change; the runner's affected-test mode) |
| `{{...}}`   | test — full suite (not per change; when: `definition-of-done.md`, Tests) |
| `{{...}}`   | audit — dependency vulnerabilities (not per change; when: `security.md`) |
| `{{...}}`   | build        |
