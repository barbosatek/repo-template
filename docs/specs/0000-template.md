# Spec: `<Feature Name>`

<!--
Feature specification / PRD produced before implementation (e.g., after a
design interview). Reference canonical terms from `GLOSSARY.md` and respect
binding decisions in `docs/adr/`.

Copy this file to `docs/specs/<kebab-case-feature>.md`.
-->

- **Status:** Draft | Approved | Implemented
- **Owner:** `<name>`
- **Related ADRs:** `<e.g., ADR-0001>`

## Problem

What user or system problem are we solving, and why now?

## Goals

- `<Concrete outcome 1>`
- `<Concrete outcome 2>`

## Non-Goals

- `<Explicitly out of scope item>`

## Domain Terms

Reference `GLOSSARY.md` or list any new terms introduced by this feature (and update `GLOSSARY.md` when approved).

## Domain Errors

List expected business failures identified during requirements/grilling (not unexpected system exceptions):

- `<e.g., OrderAlreadyShipped — when canceling an order after shipment>`

## Architecture & Mental Model

<!--
Developer-driven: align on the target architecture before slicing implementation
(key modules/boundaries, data flow, design patterns, and any new ADRs needed).
-->

- **Boundaries & modules:** `<Which modules own what>`
- **Data flow & patterns:** `<Key abstractions, seams, or design patterns>`

## Implementation Slices

Deliver the agreed architecture in small, end-to-end testable vertical slices (tracer bullet first):

1. `<Slice 1>`
2. `<Slice 2>`

## Verification Plan

How we will prove this works before calling it done:

- **Automated tests:** `<Unit / integration / regression tests to add>`
- **Runtime checks:** `<Commands, endpoints, or UI flows to verify>`

## Acceptance Criteria

- [ ] `<Testable behavior 1>`
- [ ] `<Testable behavior 2>`
