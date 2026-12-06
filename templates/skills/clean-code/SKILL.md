---
name: clean-code
description: General, language-agnostic code-quality rules. Use while writing or refactoring any code in this repo to keep files small, names clear, errors handled, and boundaries respected — the baseline that keeps the vibe lane from rotting.
---

# Clean code (general)

## When to use

Always, while writing or changing code — independent of stack or lane. The
rules shape the code the change writes. Code around the change stays as it
is — no splitting, renaming or restyling on the side — unless it is broken
(then it is fixed at its cause) or the gate reports it; new code matches the
existing style.

## Rules

- **Small, single-responsibility files.** No god classes/functions. If it does
  two unrelated things, split it.
- **Names say intent.** Prefer clear over clever; no cryptic abbreviations.
- **Respect module boundaries.** Domains don't import each other; shared
  contracts live in one place.
- **Handle errors explicitly.** Type them where the stack allows; log with
  context; never silently swallow.
- **Validate at boundaries.** Trust nothing crossing an edge (input, config, IO).
- **Comments explain "why", not "what".** In English.
- **No dead code.** Remove what your change made unused. A finding of the gate
  (lint, typecheck, tests) is fixed wherever it is. Dead code outside your
  change that no check reports is removed with its evidence in its own commit,
  never mixed into the change. Commented-out code with no reason is deleted —
  git remembers; code left in a comment on purpose, with its reason beside it
  (the old version and why it changed, or what turns it back on), is a comment
  and stays.
- **Deny by default** for anything authorization-related.

## Notes

This is the always-on baseline. Project-type skills (added for the chosen stack)
layer stack-specific conventions on top — they refine these rules, never relax
them.

`ponytail` is the sibling skill: this skill governs the **shape** of the
code, `ponytail` governs **how much** of it exists. They apply together.
