# AGENTS.md

<!--
Keep this file short and declarative. It is loaded into the agent's context on
every turn—avoid pasting long style guides, tutorials, or auto-generated repo
dumps here. Put deeper reference material in linked docs below.
-->

## Project

<!-- One-sentence summary of what this repository does and its primary stack. -->
- **Purpose:** `<brief description>`
- **Stack:** `<language, framework, runtime, package manager>`

## Commands

<!-- Replace with the exact commands agents should run to verify changes. -->
- **Install:** `<e.g., pnpm install>`
- **Dev:** `<e.g., pnpm dev>`
- **Test:** `<e.g., pnpm test>`
- **Typecheck:** `<e.g., pnpm typecheck>`
- **Lint / Format:** `<e.g., pnpm lint>`
- **Build:** `<e.g., pnpm build>`

## Hard Constraints

<!--
Only include non-obvious rules the agent cannot infer from code or linters.
If a rule can be enforced by a linter, typechecker, or test, put it there instead.
-->
- Never edit generated files (list paths, e.g., `src/generated/**`).
- Always run tests and typechecks before finishing a task.

## Reference Docs (Read On Demand)

- **Domain terminology:** `GLOSSARY.md` — canonical terms and terms to avoid.
- **Coding standards:** `CODING_STANDARDS.md` — judgment-call conventions used during implementation and code review.
- **Architecture decisions:** `docs/adr/` — accepted ADRs are binding constraints.
- **Agent operations:** `docs/agents/` — issue tracker, triage labels, and workflow conventions.
- **Feature specs:** `docs/specs/` — PRDs and feature specifications.
