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

- Prefer deep modules with small, clear interfaces over fragmented shallow wrappers.
- Define explicit seams/adapters at external boundaries (databases, HTTP APIs, queues, filesystem) so core logic stays testable.

## Error Handling

- `<Define how domain errors vs. unexpected exceptions should be represented and propagated.>`

## Testing

- `<Define testing strategy: unit vs. integration, fakes vs. mocks, what must be tested.>`

## Naming & Conventions

- Follow the canonical domain names in `GLOSSARY.md`.
- `<Add repo-specific naming or file-organization conventions.>`
