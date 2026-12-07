# No memory bank: the commit is the record

## Status

Accepted — amended by
[2026-12-07-a-session-starts-from-its-task](2026-12-07-a-session-starts-from-its-task.md): a session reads only
`AGENTS.md` up front; amended by
[2026-12-07-agents-md-is-a-signpost](2026-12-07-agents-md-is-a-signpost.md): a finished roadmap item is
removed, not ticked.

## Context

The skeleton's memory bank (`docs/memory/`) was built for one writer. Every
finished plan prepended an entry to `progress.md`, rewrote the single-valued
fields of `context.md` (stage, hint for the next agent) and moved a roadmap
item through `[ ]` → `[~]` → `[x]`. Once several people, or several agents,
work at once — teammates on one branch, outside pull requests — every pair of
parallel changes edits the same top lines: git conflicts every time, and
where it merges, two "next steps" and two hints contradict each other.
Rotation moved whole blocks and made it worse. `[~]` looked like a lock but
nobody sees it before a merge. ADR numbers were a shared counter: two branches
took the same number without any conflict to show it. The workshop added two
more: `decisions.md` (a second copy of the ADRs, the reason ADR-0013 removed it
from the skeleton) and a `CHANGELOG.md` entry, with its version, required at
the top of the file for every `templates/` change.

What the memory held already has a home: what changed and why is the commit
message, the plan and what is done is the roadmap, a decision is its ADR, a
constraint or an assumption belongs beside the fact it concerns.

## Decision

- `docs/memory/` is removed from the skeleton and the workshop. The commit
  message is the record (`templates/docs/process/conventions.md` §Commits &
  branches): why, any dead end worth keeping, the roadmap item it finishes,
  the next step when there is one. It names no person and no agent; git
  records the author.
- A session reads `AGENTS.md`, the roadmap and `git log -20` up front.
- The roadmap is `[ ]` / `[x]`, ticked in the commit that finishes the item;
  `[~]` is gone.
- Assumptions are written beside their fact, marked *assumed — revisit*;
  the founder's constraints go into `vision.md` §Scope, technical ones into
  `stack.md`.
- ADR files are named `<YYYY-MM-DD>-<short-title>.md`: no counter. The
  workshop's numbered ADRs keep their names.
- Workshop: `CHANGELOG.md` is written at a release, from the commits since
  the previous one; CI no longer requires an entry with every `templates/`
  change. GitLab (changelog from commit trailers) and release-please
  (changelog from Conventional Commits) build changelogs the same way.
- Rejected:
  - A `progress/` folder with one file per finished plan: conflict-free, but
    a second copy of the commit message that drifts from it.
  - Keeping the single files with `merge=union`: git keeps both sides' lines
    in random order, so the text conflict disappears and the contradicting
    next steps stay.
  - One memory file per person or agent: it puts identities in the repo, and
    one agent's two sessions still collide in it.
  - Changelog fragments (towncrier, Changesets): conflict-free, but each one
    repeats its commit message.

## Consequences

- No step that ends a plan writes a shared log, so parallel work does not
  collide in one, locally or in git. Two people changing the same file — the
  roadmap, a doc, code — still conflict, as in any project; that is a real
  overlap, and coordinating who does what (PRs, issues) stays the user's
  first-release decision.
- The record is only as good as the commit messages; their body is part of
  the Definition of Done's record.
- Projects already started from Genesis migrate by hand: move `context.md`'s
  constraints and assumptions beside their facts, delete `docs/memory/`,
  drop `[~]`, and take the rewritten session protocol, conventions, workflow,
  Definition of Done, `wrap-session` and `write-adr`.
- Amends ADR-0001 (the memory bank), ADR-0005 (rotation), ADR-0007 (the
  CHANGELOG guard, the vibe lane's record) and ADR-0012 (the up-front reads).
