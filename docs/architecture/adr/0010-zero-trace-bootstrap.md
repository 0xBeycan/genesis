# ADR-0010: Zero-trace bootstrap (v0.10.0)

## Status

Accepted — supersedes the single-trace policy of
[ADR-0009](0009-dogfood-recalibration.md) (item 7) and the fork
cherry-pick path of [ADR-0005](0005-governance-hardening.md).

## Context

The owner's goal for a project started from Genesis: once `GENESIS.md` has
run, the project carries **no Genesis signature** — no name, no link, no
version, no bootstrap-only leftovers. Only the infrastructure remains.

An audit of v0.9.0 (2026-12-04, fresh clone at `971afcd`) found the
"single trace" claim already false, and the remaining trace unwanted:

- After a guard-clean fill, four template files still named Genesis:
  `skills/README.md`, `skills/ponytail/SKILL.md` (three places), the
  `ci.yml` guard regex (`GENESIS[:]FILL`), and `context.md`'s version line
  (by design).
- The guard is line-based, so it caught only part of the `AGENTS.md`
  banner and of the `SECURITY.md` hint; the rest relied on the agent.
- "skeleton" survived in three files, and about a dozen process-doc lines
  narrated the bootstrap (echo-TODO CI steps, "configured at bootstrap",
  "after the interview") and went stale the moment it finished.
- Outside the files: the README offered "template (or fork)", but the repo
  is not marked as a template. A GitHub template copy records its source
  (`template_repository`), starts from a commit holding all of Genesis,
  and has unrelated history (no update path). A fork keeps the "forked
  from" link and the full history, and its visibility follows the
  upstream. Sources (checked 2026-12-04):
  [creating a repository from a template](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template),
  [forks](https://docs.github.com/en/pull-requests/reference/forks).

## Decision

1. **Zero trace.** Nothing in a materialized project names, links, or
   versions Genesis. `context.md` drops the version line; `GENESIS.md` no
   longer notes the version before the sweep.
2. **Bootstrap-only lives only in `GENESIS.md`.** The `AGENTS.md` banner
   leaves `templates/`. The fill-marker and unwired-CI (`TODO(ci)`) checks,
   plus the `GENESIS.md` self-exclusion, move from `ci.yml` into
   `GENESIS.md`'s Verify step (the "bootstrap check"). `ci.yml` keeps only
   the double-brace guard, which stays useful after bootstrap: it catches a
   spec or ADR copied from its `_template` and left unfinished.
3. **Template prose states present facts.** Genesis / skeleton / bootstrap /
   interview narration in `templates/` is rewritten as project facts.
4. **Final review, not a hard fail.** After deleting `GENESIS.md`, the agent
   reviews `git grep -niE 'genesis|skeleton'` and removes every hit that
   refers to Genesis.
5. **Clone is the only entry route.** MATERIALIZE step 1 always deletes
   `.git/` and re-inits: any history present is Genesis's own. The user
   adds their own remote after hand-over.
6. **`ponytail` ships its upstream MIT `LICENSE`**, as the license requires.

Rejected alternatives:

- **Keep the version line** (v0.9.0): its only use was cherry-picking
  upstream improvements into old projects; the owner gave that up for a
  clean project.
- **GitHub template repository:** GitHub keeps the source link on the new
  repo; unrelated histories give no update path anyway; the first commit
  carries all of Genesis, so a clean history needs a force push.
- **Fork:** permanent "forked from" link, full Genesis history, visibility
  tied to the upstream.
- **Hard-fail CI check on the word "genesis":** real projects use the words
  (a blockchain's genesis block, a UI skeleton loader), and the check would
  itself be a Genesis trace left in the project.

## Consequences

- A new project starts with nothing Genesis-shaped in its files or history,
  and its process docs describe the project, not the bootstrap.
- A project no longer knows which Genesis version it came from; Genesis
  improvements reach existing projects only by hand (accepted by the owner,
  2026-12-04).
- `CHANGELOG.md` now serves the workshop only.
- v0.10.0 needs a validation run like v0.9.0 did.

---

> When a decision changes later, open a **new** ADR and mark this one
> `Superseded by ADR-XXXX`. Never edit an accepted ADR silently.
