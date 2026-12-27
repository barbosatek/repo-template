# repo-template

Minimalist repository template for agentic coding, built around progressive disclosure so agents stay fast, accurate, and aligned with human-driven architecture.

## Included Agentic Docs

- `AGENTS.md` (+ `CLAUDE.md` symlink) — Always-loaded brief: commands, working principles, hard constraints, and pointers to deeper docs.
- `GLOSSARY.md` — Canonical domain vocabulary and terms to avoid.
- `CODING_STANDARDS.md` — Judgment-call conventions and pre-PR self-check.
- `TESTING_STANDARDS.md` — Test levels, scope, and regression-test rules.
- `docs/adr/` — Architecture Decision Records (accepted ADRs are binding).
- `docs/agents/` — Repo-specific operational workflows (issue tracker, labels, PRs).
- `docs/specs/` — Feature specifications and PRDs.
- `docs/standards/` — Tech-specific coding standards (C#/.NET, JS/TS, React, Android/Kotlin, Web/API).

## Using This Template

1. Fill in **Project**, **Commands**, and **Hard Constraints** in `AGENTS.md`.
   - Set the unit test command and review **Other Test Levels**.
   - Follow [Required Tests for Builds](TESTING_STANDARDS.md#required-tests-for-builds) when you configure the native build.
2. Seed initial domain terms in `GLOSSARY.md` as soon as concepts emerge.
3. Add project-specific conventions to `CODING_STANDARDS.md` and `TESTING_STANDARDS.md` (automate mechanical checks in linters/types/hooks instead of prose).
4. Record major architectural choices in `docs/adr/` and configure `docs/agents/issue-tracker.md` for your tracker.
5. Keep reusable procedural skills (e.g., `mattpocock/skills`, `addyosmani/agent-skills`, `pstack`) installed in your local agent harness rather than duplicating them per repo.
