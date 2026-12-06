# Architecture overview

> The system's shape: its parts, how they connect, its flows and principles.
> No inventory of modules, routes or pages — the code and each part's own doc
> hold those. This page changes only when the shape does.

<!-- GENESIS:FILL — from the PRODUCT surface scoping and SHAPE & STACK -->

## Diagram

```
{{ high-level component / data-flow diagram }}
```

## Boundaries & worlds

{{Separate languages/runtimes/images with hard boundaries between them, if any.}}

## Sync vs async

{{Which long operations are job-based + event-driven (queue + push) vs blocking.}}

## Single sources of truth

{{State that must have exactly one authority — name it.}}

## Contract-first rules

{{What must not be built before its contract/schema/spec exists.}}

## Vendor isolation

{{Which single module imports each vendor's SDK; what is deliberately fixed vs expected to swap later.}}
