# AGENTS.md

<!--
Keep this file short and declarative. It is loaded into the agent's context on
every turn—avoid pasting long style guides, tutorials, or auto-generated repo
dumps here. Put deeper reference material in linked docs below.
-->

When initializing a project from this template or refreshing its setup, use [`$setup-repo`](.agents/skills/setup-repo/SKILL.md). Inspect existing files before asking questions.

## Project

<!-- One-sentence summary of what this repository does and its primary stack. -->
- **Purpose:** `<brief description>`
- **Stack:** `<language, framework, runtime, package manager>`

## Commands

<!-- Replace with the exact commands agents should run to verify changes. -->
- **Install:** `<e.g., pnpm install>`
- **Dev:** `<e.g., pnpm dev>`
- **Unit tests (≥90% coverage):** `<unit test command>`
- **Typecheck:** `<e.g., pnpm typecheck>`
- **Lint / Format:** `<e.g., pnpm lint>`
- **Build:** `<standard build command that runs the required tests>`

### Other Test Levels

| Level | Command | Required for build |
| --- | --- | --- |
| Integration | `<integration test command>` | Yes |
| Evals | `<eval command>` | No |

## Communication

- Write responses, plans, and documentation at ~80% **ASD-STE100 (Simplified Technical English)**: short active-voice sentences (≤20–25 words), one instruction per sentence, concrete verbs, no filler or hedging, and canonical terms from `GLOSSARY.md`.

## Working Principles

- **Think before coding:** Surface assumptions and ambiguity; ask instead of guessing silently.
- **Intentional design, no speculative bloat:** Follow the architecture and design patterns established in `CODING_STANDARDS.md`, `docs/adr/`, or the current conversation—write clean, well-structured code, but avoid unrequested features or speculative abstractions.
- **Scoped Boy Scout rule:** Leave code you touch cleaner than you found it—refactor local rough edges when it clearly improves readability or maintainability, and clean up any orphans you create. Flag larger, unrelated refactors before taking them on.
- **Fix root causes:** Trace failures to their origin; never mask bugs with defensive hacks or swallowed errors.
- **Prove it works:** Compiling/typechecking is not proof—verify real behavior with tests or runtime output. Every bug fix must include a test that reproduces the bug and proves the fix (see `TESTING_STANDARDS.md`).
- **No shortcuts:** Never rationalize skipping verification because a change "looks trivial."

## Hard Constraints

<!--
Only include non-obvious rules the agent cannot infer from code or linters.
If a rule can be enforced by a linter, typechecker, or test, put it there instead.
-->
- Never edit generated files (list paths, e.g., `src/generated/**`).
- Block the build until unit tests and all other required levels pass in order. Name each skipped or failed level. Never bypass a required level or retry automatically.
- Follow [Required Tests for Builds](TESTING_STANDARDS.md#required-tests-for-builds). When scaffolding, enforce this rule in the native build command. Use that command locally and in CI.
- Always run tests, coverage thresholds, and typechecks before finishing a task.
- Always follow `TESTING_STANDARDS.md` when adding or modifying tests: Arrange/Act/Assert structure, `UnitOfWork_StateUnderTest_ExpectedBehavior` naming for small/medium unit tests, Given-When-Then for integration/E2E tests, and ≥90% line coverage.
- **No bug or regression fix is complete without a regression test:** Every bug fix or regression fix must add or update a test in the same change that reproduces the failure before the fix and passes after it (never skip this even for 1–2 line UI/state fixes).

## Reference Docs (Read On Demand)

- **Domain terminology:** `GLOSSARY.md` — canonical terms and terms to avoid.
- **Coding standards:** `CODING_STANDARDS.md` — judgment-call conventions used during implementation and code review.
- **Testing standards:** `TESTING_STANDARDS.md` — test levels, unit scope, and verification conventions.
- **Architecture decisions:** `docs/adr/` — accepted ADRs are binding constraints.
- **Agent operations:** `docs/agents/` — issue tracker, triage labels, and workflow conventions.
- **Feature specs:** `docs/specs/` — PRDs and feature specifications.
