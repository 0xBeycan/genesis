# AGENTS.md is a signpost: every rule has one home, loaded when its task comes

## Status

Accepted

## Context

The skeleton's `AGENTS.md` grew to 186 lines before a project added anything,
and grew further in every project built from it: the tech stack, the repo
map, the command table, the MCP table and the agent roles were filled into it
at the bootstrap and changed with the project. Its golden rules repeated what
the skills and the process docs already held: module boundaries lived in five
places, vendor isolation in four, the secrets rule in four, test-first in
four, and the repo language twice in `AGENTS.md` itself. The Git rule and most
of Plan first repeated the owner's own instructions, which load in every
session anyway. `docs/process/ai-session-protocol.md` repeated `AGENTS.md` §2,
and `wrap-session` only pointed back to it. The roadmap's ticks recorded a
second time what the commit message already records, and parallel work
collided on them. The skeleton had no place for docs that users read (a
library's or a plugin's guide), so projects that have them mixed them into the
agent docs.

## Decision

- `AGENTS.md` holds only what applies to every task and that the agent could
  not know to look up: the one-sentence pitch, the session start, four golden
  rules (One home per fact, Plan, Decisions, Root cause) and two NEVER items
  (English, secrets). It is filled once at the bootstrap and does not grow
  with the project; everything else is reached from `docs/README.md`.
- Each moved part has one home: the command table in
  `docs/process/commands.md`, the repo map in `docs/README.md`, the MCP table
  in `docs/architecture/stack.md`, entry files and slash commands in
  `skills/README.md`, multi-agent work in `docs/process/workflow.md`, the
  release rule in `docs/process/conventions.md`. Code-shape rules (boundaries,
  contract first, vendor isolation, errors, comments, dead code) live in
  `clean-code`, testing rules in `write-tests`, security rules in
  `docs/process/security.md`; a rule whose trigger is a task lives in the
  skill that task loads, since skill descriptions load in every session.
- The owner's working rules (Git flow, plan and question discipline) live
  only in the owner's own instructions; the skeleton points to them.
- `ai-session-protocol.md` is removed; its end-of-session checklist lives in
  `wrap-session`. `CLAUDE.md` is the import `@AGENTS.md`, so Claude Code loads
  the rules without a tool call.
- Two folders grow, one file per piece of work: `docs/features/` and
  `docs/architecture/adr/`. The roadmap lists open items only: a finished one
  is removed in the commit that finishes it.
- A part's user-visible behavior has one home, `docs/guide/` (only when users
  read docs); agents read the same page, and agent docs hold only what users
  do not need. A finished spec's result goes there.
- Rejected: keeping the filled sections in `AGENTS.md` with a size cap (the
  file still churns with the project and breaks its prompt cache); keeping
  ticks next to the commit record (two homes, and a collision point); a
  separate agent copy of each part's behavior (two homes that drift).

## Consequences

Every session starts from about fifty lines that never change; a rule is
edited in one file. An agent that needs a command, the stack or the map reads
one more file. Projects built from earlier versions move to this layout in a
step of their own.
