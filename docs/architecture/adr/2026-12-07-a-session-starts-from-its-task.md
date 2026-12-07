# A session starts from its task

## Status

Accepted

## Context

The skeleton's aim is that a session carries only what its task needs. v0.18.0
([no memory bank](2026-12-07-no-memory-bank.md)) replaced the memory bank's
up-front reads with two others: the roadmap and `git log -20`. Neither fits that
aim:

- `git log -20` prints whole messages; with bodies that record the work, that is
  hundreds of lines at the start of every session, most of them about work the
  task never touches. Once two people work at once, it interleaves both
  histories.
- A session starts with a task from the user. The roadmap matters to a task that
  plans or finishes an item, not to every task; the next step of the project is
  the user's to give.
- Claude Code already shows the last few commits in its own context, so the
  read was also a duplicate there.

## Decision

- Up front, a session has `AGENTS.md` and its task. Everything else is read
  when the task needs it, from the map in `docs/README.md`: the roadmap when the
  task plans or finishes an item, the history of the files it touches
  (`git log -- <path>`), the ADRs when it touches a past decision, the specs and
  docs of its part.
- The workshop follows the same rule: its session reads `AGENTS.md` up front.
- Rejected:
  - Keeping `git log -20` up front: costly and mostly unrelated to the task.
  - `git log --oneline -20` up front: cheap, but still about other work; a task
    that needs the history reads the history of its files.

## Consequences

- A session's context starts small and holds only its task's material.
- A session that needs "what changed lately" asks git for it, scoped to the
  files or the period it cares about.
- Amends [no memory bank](2026-12-07-no-memory-bank.md) and
  [ADR-0012](0012-one-home-per-fact.md) (the up-front reads).

---

> When a decision changes later, open a **new** ADR and mark this one
> `Superseded by <its file name>`. Never edit an accepted ADR silently.
