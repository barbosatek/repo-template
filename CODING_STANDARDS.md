# Coding Standards

<!--
Document judgment-call conventions that automated tools (linters, formatters,
typecheckers) cannot enforce mechanically. Used by agents during implementation
and code review.

Rule of thumb:
- If a linter/typechecker/hook can catch it -> automate it, don't write it here.
- If a reviewer keeps catching the same judgment call -> add it here.
-->

## Module & Architecture Design

- Align on the mental architecture model with the developer first (boundaries, data flow, key patterns, and ADRs), then deliver incrementally in thin vertical slices within that architecture.
- Prefer deep modules with small, clear interfaces over fragmented shallow wrappers.
- Define explicit seams/adapters at external boundaries (databases, HTTP APIs, queues, filesystem) so core logic stays testable.

## Error Handling

- `<Define how domain errors vs. unexpected exceptions should be represented and propagated.>`

## Testing

- Follow `TESTING_STANDARDS.md` for test levels, scope, and regression-test requirements.

## Naming & Conventions

- Follow the canonical domain names in `GLOSSARY.md`.
- `<Add repo-specific naming or file-organization conventions.>`

## Pre-PR Self-Check

- **Spec check:** Does the change satisfy the agreed requirements and edge cases?
- **Standards check:** Does it follow the patterns here, `GLOSSARY.md`, and accepted ADRs in `docs/adr/`?
- **Cleanliness:** Are local rough edges tidied up and any newly orphaned code/imports removed?
- **Proof:** Were tests, typechecks, and linters actually run and verified?
