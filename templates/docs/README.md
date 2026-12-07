# Documentation map

Two folders grow with the project, one file per piece of work: `features/` (a
spec per feature, spec lane) and `architecture/adr/` (a record per rejected
alternative). The roadmap changes when the plan does. Everything else changes
only when the project changes shape: its version, its stack, a top-level
folder.

What a part of the project does for its users has one home: its page in
`guide/`. Agents read the same page; agent docs hold only what users don't
need (why it is built this way, the internal design, the process). A spec is a
record of the work: when it is done, its user-visible result goes into
`guide/`.

| Path                     | Purpose                                          |
| ------------------------ | ------------------------------------------------ |
| `guide/`                 | User docs: what each part does and how to use it (only when users read docs: a library, a plugin, a CLI). |
| `product/vision.md`      | Why it exists, who it serves, differentiation.   |
| `product/roadmap.md`     | The plan: open items only; a finished item is removed (git log keeps it). |
| `architecture/overview.md` | System architecture + diagram.                 |
| `architecture/stack.md`  | Locked tech stack + versions.                    |
| `architecture/adr/`      | ADRs — one per rejected alternative.             |
| `design/`                | Design source + handoff (UI projects only).      |
| `process/workflow.md`    | The two lanes (vibe / spec) and switching between them. |
| `process/conventions.md` | Naming / API shape / logging / errors / commits. |
| `process/commands.md`    | Install, run, lint, typecheck, test, audit, build. |
| `process/security.md`    | Secrets, authz, input, dependencies, disclosure. |
| `process/definition-of-done.md` | Quality gates.                            |
| `process/automation.md`  | CI + hooks that enforce the gate.                |
| `features/_template.md`  | Spec-before-code template.                       |
| `../skills/`             | Portable, tool-agnostic `SKILL.md` capabilities. |

## Repo map

Top-level folders only, one line each; what a folder holds lives in its own
doc. This map changes only when a top-level folder is added or removed.

<!-- GENESIS:FILL — written at bootstrap from the hello-world scaffold. -->
