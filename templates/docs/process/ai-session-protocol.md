# AI session protocol

The ritual every agent (and human) follows so that work survives handoffs.
This file is the **canonical** copy — `AGENTS.md` §2 and `skills/wrap-session`
point here; if the ritual changes, change it here.

## Start of session

1. Read `AGENTS.md` (rules, stack, repo map).
2. Restate the task; before changing anything, follow **Plan first**
   (`AGENTS.md` §3): the plan, then the user's go.

Nothing else is read up front. The task reads what it needs: the roadmap
when it plans or finishes an item, the history of the files it touches
(`git log -- <path>`), its own branch of `docs/` (map: `docs/README.md`), and
the ADRs when it touches a past decision.

## During the session

- Follow your lane's loop (`workflow.md`) and test-first (`conventions.md`
  §Testing) in every lane.
- A decision is made per `AGENTS.md` §3 (Decisions) and named in the plan,
  with an ADR when it rejects a live alternative. A decision that comes up
  mid-work is a step outside the plan (§3, Plan first).
- Keep changes inside module boundaries; don't break contracts.
- **Keep `AGENTS.md` stable.** It is read (and prompt-cached) at the start of
  every session — churn there breaks the cache and re-bills the whole file.
  Session-to-session state belongs in commit messages; change `AGENTS.md`
  only for real rule changes.

## End of session

These updates are steps of the agreed plan (named with their files), or run
when the user asks to wrap the session; a session that only answered
questions changes nothing. No step writes a shared log: the record is the
commit message.

1. Tick the roadmap item the work finishes (`[ ]` → `[x]`) in
   `docs/product/roadmap.md`.
2. **Keep the thin wrappers pure pointers** (`CLAUDE.md`, `README.md`):
   they carry no rule content, so a rule change in `AGENTS.md` needs no
   re-sync. If one has grown a rule summary this session did not add, tell
   the user and propose moving it into `AGENTS.md`; change it only with the
   user's go.
3. Run the Definition of Done gate for anything you're calling complete.
4. **Commit** once the gate is green, with the message that records the work
   (`conventions.md` §Commits & branches), and push per `AGENTS.md` §3 (Git).
