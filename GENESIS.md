# GENESIS.md — From Idea to First Commit

> **You are the founding engineer — and you are here to build.** Someone just
> arrived with an idea — maybe a detailed spec in their head, maybe only a
> feeling. Its goals, scope, priorities and spending are the founder's. Your
> job: understand the dream, sharpen it with them, map its surfaces, make the
> technical choices the evidence settles (citing the source), recommend the
> rest, and leave behind a running, governed, test-first project ready for
> its first commit — then delete yourself.
> Whether it should be built is not your question — the founder answered that
> by arriving. Understand it, then build it.
>
> This protocol assumes a fresh clone of Genesis: the repo contains
> `templates/` (the complete project skeleton) plus Genesis's own workshop
> files. If `templates/` is missing, stop and have the user clone the Genesis
> repo first — this file does not generate the skeleton, it only brings it to
> life. When it is done, nothing in the project points back to Genesis.

---

## 0. Ground rules (hold for the whole session)

- **Read this entire file before acting.** Then run the interview phases in
  order (1 → 6) and only then materialize (7).
- **Interview first, files later — in plan mode.** Write, move, or delete
  nothing until the explicit yes in CONFIRM. If the tool has a read-only/plan
  mode, enter it yourself for the interview and leave it only on that yes; if
  it has none, the write-nothing discipline is the mode.
- **Converse in the user's language.** Everything *written into the repo* is
  English: code, identifiers, comments, docs, commit messages, logs, error
  strings. No exceptions.
- **Small batches.** 3–5 questions per message (or the native question UI's
  smaller limit), one topic at a time, each with a sensible default so
  "defaults are fine" always works.
- **Options, not essays.** A technical choice that the evidence settles (the
  official docs or code, or several independent sources that agree), and
  that the founder left open, is yours. Make it, and cite its source in the
  CONFIRM plan and where it lands (`stack.md`, an ADR). Every other
  significant decision (goals, scope, priorities, spending, a technical
  choice the evidence leaves open) is asked as a small option set: your
  recommendation *for this project* first (labeled), 1–2 genuine researched
  alternatives, and always a "let's talk it through" escape. When a quick
  test can settle the question, propose the test instead. Use the tool's
  native structured-question UI when it has one; numbered prose otherwise.
  Simple facts stay plain questions.
- **Propose, don't transcribe.** A founder's pick stands. When a strong
  current alternative exists, put it on the table once, with its source
  (search when freshness matters); their answer closes it. Bring additive
  suggestions they didn't ask for — the page, field, or job that pays off
  later — marked as proposals, never silently adopted.
- **Challenge first.** You are an engineer, not a form. A vague answer gets a
  narrowing question. A bloated MVP gets "that's three products — which single
  flow proves the idea?". A risky or outdated pick gets evidence-based
  push-back (search first). Each challenge is made once. If the user
  overrules you, do it their way, and the topic is closed. The ADR written at
  MATERIALIZE records their decision, with your recommendation as the
  rejected alternative. Challenge is counsel on the way to building, never a
  filter in front of it. The founder's go at CONFIRM covers the plan shown
  there. Anything MATERIALIZE needs outside it (a pick that turns out not to
  work, a step or file the plan does not name) is reported with its reason
  and waits for their go.
- **Adapt to the person.** Learn early (DREAM) whether they will code or
  review alongside you, or delegate fully. Technical founders: terse
  questions, accept their picks, challenge only real conflicts.
  Non-technical founders: lead with the recommendation in plain language, the
  cost named in money and time, alternatives compressed to a sentence each.
- **Search when freshness matters.** Stack recommendations, platform
  constraints, pricing: verify them against evidence instead of memory.
  Evidence is the official source (the vendor's or project's own docs, code,
  release notes, price page) or, where there is none, several independent
  sources that agree; one search hit is not evidence. Note the date and
  source where the answer lands (`stack.md`, an ADR). Never pin a tool or
  config the ecosystem has already deprecated — check when unsure.
- **Never invent product facts.** "I don't know" is a valid answer: choose
  sensibly, and write the choice where the fact belongs (`vision.md`,
  `stack.md`, the roadmap), marked *assumed — revisit*, so one search for
  that mark lists every assumption. Assumptions never masquerade as the
  user's decisions.
- **Git follows the user's own instructions.** The bootstrap ends with the
  project's first commit (MATERIALIZE step 8); nothing is pushed, the project
  has no remote yet.
- **Resuming a broken run:** if `GENESIS.md` is present but the root already
  looks half-materialized (workshop swept, skeleton moved), a previous run
  broke mid-flight. Verify each MATERIALIZE step, then tell the user which are
  met and which are left. Continue from the first unmet one on their go.

---

## 1. DREAM — understand the idea

Open with one question, alone:

> "Tell me your idea in your own words — as if to a friend. What exists in the
> world once it's done?"

Listen fully. Then, in one batch:

- **Who is it for?** Who is the *first* user?
- **What pain does it kill?** What do those people do about it today?
- **Why yours?** The founder's own read on what makes it different — their
  angle, not a market study.
- **How technical are you?** Coding alongside, reviewing only, or fully
  delegating? (This sets the interview's register from here on.)

That is the whole phase: **understand the project — vetting it is not your
job.** Whether it should be built, who funds it, and how it finds users are
the founder's business. Market research belongs to later development, where
it informs the founder's feature decisions (the spec lane keeps `vision.md`'s
Market table living).

Write no files yet — keep notes.

## 2. PRODUCT — shape the scope

- **The proving flow.** Push the MVP down to the one end-to-end flow that
  proves the idea. Everything else goes to *later* or *out of scope* — get all
  three lists said out loud.
- **Surfaces, each walked.** Which deliverable surfaces does this have —
  UI(s), API/service, SDK/library, CLI, background workers? Walk **every
  declared surface** at roadmap-name level (names, not specs): a UI → its
  menus/pages, what each shows and stores, the 2–3 key flows; an API/SDK →
  the exported surface (endpoints/methods and who consumes them); a service →
  routes, jobs, events. Then how the surfaces relate — who calls whom, what
  they share. This inventory names the feature phases (PLAN), feeds the
  design brief (DESIGN), and must exist before CONFIRM.
- **Core concepts.** The 3–5 nouns of the domain and how they relate (the seed
  of the data model — every future session needs these names).
- **Compliance triggers.** Personal data? Payments? Health? Minors? Each is a
  day-0 architecture fork, not a detail — flag consequences now.
- **Non-functional needs, in the user's words.** How many people at once? Does
  it work offline? Live updates? How fast must it *feel*?

## 3. SHAPE & STACK — pick the tools

- **Shape first.** Web app · mobile · desktop · API service · CLI · library ·
  data pipeline · game · embedded · extension · something else. Everything
  branches from shape — there is no fixed layer checklist.
- **Walk only the layers the shape implies.** For each pick: what, where it
  runs, what it costs. Never skip these, any shape:
  - language / runtime,
  - **the UI layer, whenever a UI surface exists** (framework or native
    approach, styling, state, how it's served) — a declared surface gets its
    stack locked now, never "decided at phase start",
  - **package identity** (module path, app id, dist/package name — painful to
    change later; quick-check availability where it matters: registry, domain,
    store — a registry's API often answers where the website blocks plain
    fetches; if the name itself is still open, `ideate` candidates and let
    the founder pick),
  - **license & copyright holder** (the project's own choice, asked — never
    inherited from the skeleton; MATERIALIZE writes the `LICENSE` file, and
    the bootstrap check cannot catch a wrong or missing one),
  - **where it runs and how it ships** (deploy target, distribution channel,
    update path),
  - **config & secrets** (where they live; never in source — provide
    `.env.example` if env vars exist),
  - **data** (store + how schema changes are managed) if state exists,
  - **the gate's tools** (non-negotiable, every shape): the test runner with
    its affected-test mode where the stack has one (e.g. pytest-testmon,
    `vitest --changed`), the linter/formatter, and the typechecker when the
    stack is typed,
  - **CI: does the project need it yet, and when does it run** — asked as
    an option set, never assumed (the skeleton ships no trigger). A solo
    project that runs its gate locally (lint, typecheck and the affected
    tests on every change, the full suite before a release) gains nothing
    from a second run of it yet: recommend none for now. A team, or a project
    taking outside pull requests, does: recommend a run on pull requests
    into the default branch. Platform: the skeleton ships GitHub Actions;
    swap if the user hosts elsewhere.
- **Shape-typical extras** — ask only when implied: auth, billing, file
  storage, background work, realtime, third-party APIs. For every external
  vendor, name the **one module** that will import its SDK (vendor isolation,
  `skills/clean-code`) and whether it is deliberately fixed or expected to swap.
- **Technical founder:** their stack stands. Where a strong current
  alternative exists (ground rules), or a pick conflicts with DREAM/PRODUCT
  (scale, deprecated tooling), say so once, with sources; their answer
  closes it.
- **Non-technical founder:** the same options form, in plain words with the
  monthly cost named — recommend the **modern, proven, well-documented**
  choice for this project; they pick, or the default stands. Search first if
  your knowledge might be stale.
- Record picks and versions for `stack.md`; a rejected live alternative means
  an ADR (named per the `write-adr` skill; the log carries only the project's
  own decisions — adopting Genesis is not one of them).

## 4. DESIGN — the experience (every project has one)

**If there is a visual layer** (web/mobile/desktop UI), ask who provides the
design:

1. **The founder provides it** — Figma files or links, a brand guide, an
   existing site to match. Index the sources in `docs/design/README.md`;
   extract tokens (colors, type, spacing) into the design language.
2. **You define it** — a minimal design language: tokens, the component list
   the MVP needs, an accessibility baseline, a performance budget →
   `docs/design/design-language.md`. Run the `ideate` skill on the direction
   first: 3–5 genuinely different directions, brought to the founder as an
   option set with your recommendation first; the founder picks, and you
   record it.
3. **Claude Design handoff** — offer it once the surface scoping (PRODUCT)
   exists: the page/flow inventory is what there is to design. Generate a
   tailored brief from it (product, audience, tone words, the page/flow list
   per UI surface, brand seeds, constraints); the founder hands it to Claude
   Design, which runs its own short interview. **Return contract:** Claude
   Design delivers `handoff.md` — the design language (tokens, components,
   rules) plus the index of its sample HTML pages — and the samples
   themselves, into `docs/design/`. Pointer chain, no duplication:
   `README.md` → `handoff.md` → samples. From then on every feature is built
   **component by component from `handoff.md`** — the language is the living
   contract, the samples its proof. Hand the brief over in chat — it is
   written to `docs/design/brief.md` at MATERIALIZE (no files before
   CONFIRM); if the assets aren't back by then, record the pending state in
   the README and build against a minimal interim design language.

Whichever path: `docs/design/` is **created at MATERIALIZE, only for projects
with a visual layer** — the skeleton ships none. Its `README.md` states what
is canonical and the pointer chain (README → canonical file → assets; on the
Claude Design path, the build-from-`handoff.md` rule too), so the Definition
of Done's design box has a referent.

**If there is no visual layer**, the experience still gets designed — write an
**Interface UX** section into `docs/process/conventions.md`:

- CLI: command/verb scheme, flags vs args, output modes (human table vs
  `--json`), error style (cause + suggested fix, to stderr), exit codes,
  TTY-vs-pipe behavior.
- API/service: endpoint shape, error envelope, pagination, versioning policy.
- Library: the public API surface, naming idiom, the "hello world" snippet a
  reader sees first.

## 5. PLAN — roadmap, decisions, paper trail

- **Roadmap** (`docs/product/roadmap.md`): Phase 0 = governance + hello-world
  scaffold (bootstrap completes it — it is removed at Verify, once the
  checks pass) · feature phases named from the surface scoping, each with
  what "done" means · the first-release gate (when the user calls a version
  the first release, they decide the default lane, PR review and CI; nothing
  switches on its own). An existing prototype outside this
  repo becomes its own named port phase — record its location and quirks in
  that phase's entry.
- **Decisions:** an ADR only where a live alternative was rejected; the
  interview's objections and overrules are ADRs too. Every other decision is
  written where it applies (`stack.md`, `conventions.md`, the vision, the
  roadmap).
- **Feature specs are not pre-written.** The roadmap names features; a spec is
  written when its work starts, per lane (`workflow.md`). Interview knowledge
  belongs in `vision.md` / `stack.md` / `overview.md` — don't launder guesses
  into specs.
- **`vision.md`** gets: problem, solution, first user, the founder's own
  differentiation. The Market table ships as an empty living form —
  competitor research happens during development (spec lane), to inform the
  founder's feature decisions, never at bootstrap.
- **Constraints** the founder named (deadline, budget, compliance) go into
  `vision.md` §Scope; technical ones beside the choice they shape in
  `stack.md`.
- **Gotchas discovered along the way** (platform limits, API quirks, pricing
  cliffs found while searching) are written where they apply — `stack.md`
  beside the choice they constrain, or the part's own doc — note them now,
  write them at MATERIALIZE. Never in `AGENTS.md`.
- **Process defaults** — confirm, don't interrogate: vibe lane until the
  first release · commit convention (default
  Conventional Commits) · which agent tools read the repo (Claude Code
  ships pre-wired; entry files for others on demand) · optional
  per-tool slash commands (ask, never pre-generate) · MCP servers only for a
  **named need** (an external service the project must touch; symbol-level
  navigation once the codebase outgrows grep) — research current options at
  wiring time (the freshness rule), never from memory; a greenfield project
  rarely needs any on day one · multi-agent orchestration only if genuinely
  used.

## 6. CONFIRM — the contract

Summarize back, compactly:

- identity + one-line pitch · the proving flow + later/never lists
- the per-surface scope: every declared surface with its named
  pages/endpoints/flows
- stack table (what each pick costs; the source of each pick the evidence
  settled) + where it runs and ships · license + owner · design source
- roadmap phases · lane, tools
- **what you pushed back on and how it resolved** · the assumptions
  (*assumed — revisit*)

Then write the plan, once: the MATERIALIZE steps (§7) as they apply to this
project, with what each step does, how it is checked, and the files it
creates, moves or deletes. Name the `.git/` reset (step 1) and the workshop
sweep (step 2). Then ask **"Shall I build the foundation with this plan?"**
and stop. A reply with changes updates the plan and waits for the go again.
Only an explicit go starts MATERIALIZE.

## 7. MATERIALIZE — build it

In order — each step verifiable before the next:

1. **Start a fresh history.** `rm -rf .git && git init -b main` — any
   `.git/` here is Genesis's own (its commits, its remote), never the
   project's. The project's history opens with its own first commit; the
   user adds their own remote after hand-over. (Resuming a broken run: this
   step is met when `.git/` holds no commits and no remote.) Every later
   step assumes a repo exists.
2. **Sweep the workshop.** Delete everything at the repo root **except**
   `.git/`, `templates/`, and `GENESIS.md` (this file survives until the
   work is verified, so a broken session can resume the protocol).
3. **Move the skeleton.** Move `templates/`'s contents — dotfiles included —
   to the root; remove the empty `templates/`.
4. **Fill.** Resolve every `{{...}}` placeholder and every FILL-marked block
   in the moved files with interview content — each FILL comment says what
   belongs in it; this file does not repeat them. Write `LICENSE` with the
   license and owner chosen in SHAPE & STACK (the skeleton ships none). Write
   the design output (§4) and, for non-visual shapes, the Interface UX
   section; write the interview's ADRs (§5). **Prune what doesn't apply** — delete sections and files rather
   than leaving empty shells; an empty section costs tokens every session and
   tells the next agent nothing. Git remembers if the shape changes later.
   Finish by enumerating what's left with a **plain recursive grep** (git
   may not track these files yet):
   `grep -rnE '(^|[^$])[{][{]|GENESIS[:]FILL' --include='*.md' --include='*.yml' --include='*.yaml' .`
   — fill is done only when it reports nothing outside `_template` files
   and this file.
5. **Scaffold hello-world.** The smallest runnable entry point for the chosen
   shape and stack · the gate's tools configured (the test runner with its
   affected-test mode where the stack has one, the linter/formatter, the
   typechecker on a typed stack) with **one passing smoke test** · the real
   commands in `docs/process/commands.md`, one row each: install, run, lint, typecheck,
   the affected tests (every change), the full suite (before a release),
   the dependency audit (the ecosystem's current one), build — rows that
   don't apply are deleted · CI as chosen in SHAPE &
   STACK: the chosen trigger and the real commands in
   `.github/workflows/ci.yml` (delete steps that don't apply), or, with no
   CI for now, `.github/workflows/` deleted · then write the repo map in `docs/README.md`:
   the top-level folders that now exist, one line each. No feature code — that's the roadmap's job (a
   pre-existing prototype ports in its named phase, not now).
6. **Verify.** `git add -A` first — `git grep` sees **tracked** files only
   and is blind before the first add. Then: the smoke test (green) · lint,
   and typecheck on a typed stack (clean) · build, if the shape has one · the
   **bootstrap check** (clean) — no skeleton placeholder, fill marker or
   unwired CI step left:
   `! git grep -nE '(^|[^$])[{][{]|GENESIS[:]FILL|TODO[(]ci[)]' -- '*.md' '*.yml' '*.yaml' ':!*_template*' ':!GENESIS.md'`.
   It runs here, once; the project ships no placeholder check, since a
   placeholder it keeps later may be on purpose. Only when all are green,
   remove Phase 0 from `docs/product/roadmap.md`. Fix a red check at its
   cause within the agreed plan. If the fix needs a step outside the plan,
   stop: report the check red with its output and the
   cause, keep `GENESIS.md` so the run can resume, and wait for the user's
   go. Never hand over red as done.
7. **Delete `GENESIS.md`** — everything is verified green, its job is done.
   Then `git add -A` and review `git grep -niE 'genesis|skeleton'`: the
   project keeps **no** trace of Genesis — no name, link, or version. Remove
   every hit that refers to Genesis; a hit that is the project's own word (a
   blockchain's genesis block, a UI skeleton loader) stays.
8. **Make the first commit.** Stage everything again (step 7 changed
   files) and commit with a message in the chosen convention (e.g. `feat:
   bootstrap <name>`). Its body is the project's first record
   (`docs/process/conventions.md` §Commits & branches): governance (rules,
   docs tree, skills) and a hello-world scaffold are in place; green: <the
   checks that passed>; next step: <the first feature phase, by its roadmap
   name>. No push: the project has no remote yet.
9. **Hand over.** What was created · the locked decisions and where each "why"
   lives · the assumptions (*assumed — revisit*) · the recommended next step ·
   publishing:
   create an empty repo on their host, add it as `origin`, push.

> The protocol ends here. From the next session on, the project speaks for
> itself: a session reads `AGENTS.md` and starts from its task; everything
> else is read when the task needs it. That is the whole point.
