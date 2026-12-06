# Documentation map

Who writes what:

- **Humans** author `product/`, `architecture/` (incl. ADRs), `design/`,
  `process/`.
- **Agents** update `memory/` (this repo's working-state docs, not the agent
  tool's own memory) as the last step of every session that changed something;
  a session that only answered questions writes nothing. They add ADRs +
  feature specs as work demands.

| Path                     | Purpose                                          |
| ------------------------ | ------------------------------------------------ |
| `product/vision.md`      | Why it exists, who it serves, differentiation.   |
| `product/roadmap.md`     | Living, phase-based plan.                         |
| `architecture/overview.md` | System architecture + diagram.                 |
| `architecture/stack.md`  | Locked tech stack + versions.                    |
| `architecture/adr/`      | ADRs — one per rejected alternative (`AGENTS.md` §3). |
| `design/`                | Design source + handoff (UI projects only).      |
| `process/workflow.md`    | The two lanes (vibe / spec) + shared invariants. |
| `process/conventions.md` | Naming / API shape / logging / errors / commits. |
| `process/security.md`    | Secrets, authz, input, dependencies, disclosure. |
| `process/definition-of-done.md` | Quality gates.                            |
| `process/automation.md`  | CI + hooks that enforce the gate.                |
| `process/ai-session-protocol.md` | Start/end-of-session ritual.             |
| `features/_template.md`  | Spec-before-code template.                       |
| `memory/`                | Living state: progress · context.                |
| `../skills/`             | Portable, tool-agnostic `SKILL.md` capabilities. |
