---
name: review-own-diff
description: Self-review a change before declaring it done. Use after finishing an edit and before wrap-session — checks the diff against the Definition of Done and the golden rules, catching boundary breaks, secrets, and missing specs/ADRs.
---

# Review your own diff

## When to use

After building, before calling anything complete — in either lane. This is the
cheapest place to catch the problems the vibe lane tends to create.

## Steps

1. Read the actual diff (don't review from memory).
2. Check against the Definition of Done (`docs/process/definition-of-done.md`).
3. Check the golden rules: module boundaries intact? no secrets? English?
   contract exists before the code that needs it? comments explain "why"?
4. If the change became load-bearing, escalate to the spec lane and write the
   spec/ADR (see `write-adr`). When it went beyond the agreed plan (a
   decision, a new dependency, a public contract the plan did not hold), that
   is a step outside the plan: tell the user the change and its reason and
   wait for the go first — or, when told to work autonomously, report it with
   its reason at the end.
5. A finding is a symptom: fix it at its cause, with every other place the
   same cause shows, in one pass; a fix that brings a new finding means the
   design needs rebuilding, not another patch, and a fix beyond the agreed
   steps goes to the user first. Then run `wrap-session`.

## Notes

Be honest about findings — report what's still broken rather than smoothing over
it. A failing check named out loud is worth more than a green claim.
