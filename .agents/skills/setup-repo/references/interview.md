# Interview

Ask a few related questions at a time. Start with decisions that affect later questions. Wait for the answers and adapt the next group. Accept free text, corrections, and deferrals. Summarize settled answers in the preview instead of asking for them again.

For a fresh project, start with its purpose, users, and platform. For an existing project, summarize what you found and ask only about gaps. For example, “The README uses npm and CI uses pnpm. Which command should contributors use?”

## Project and vocabulary

- **README.md and AGENTS.md** — What is the project called? Who uses it, for what task, and on which platforms? Which languages, runtimes, frameworks, and package managers apply?
- **GLOSSARY.md** — Which domain terms need definitions? Which ambiguous terms should contributors replace? Ask for the preferred term and reason. Remove example rows once the section is resolved.

## Commands and tests

- **AGENTS.md** — Establish the working directory and exact install, dev, unit, typecheck, lint, format, and standard build commands. For multiple workspaces, identify shared and workspace-specific commands.
- **TESTING_STANDARDS.md** — Follow the project's Required Tests for Builds section. Keep one committed source for level definitions. Link to an existing native configuration when it owns the rules.
- Unit tests are mandatory. Ask for their command and how it enforces at least 90% line coverage. Never offer an opt-out. Ask how each required runner fails on zero tests. Document runner limits.
- Confirm the order, commands, and required settings for other levels. Default to required Integration and optional Evals. Preserve existing project choices. Include browser verification for frontend projects.
- For AI features, ask which models, datasets, graders, and thresholds apply. Without AI features, confirm whether to omit Evals and mark the grading section inapplicable.
- If a command does not exist, distinguish a proposed command from an available one. Record missing native enforcement and CI differences as follow-up work.

## Design and operations

- **AGENTS.md** — Which files are generated or protected? What restrictions apply to data changes, network calls, external services, or publishing?
- **CODING_STANDARDS.md** — Which module boundaries and conventions matter? Link relevant guides under `docs/standards/`. Keep existing guides for other stacks available.
- **docs/adr/** — Which architectural decisions has the team made? For a confirmed decision that needs a record, copy the ADR template to the next free number. Record confirmed context and trade-offs. Use Proposed unless acceptance is explicit.
- **docs/agents/issue-tracker.md** — Which tracker and project identifier apply? What are the labels, triage rules, branch names, commit style, and PR checks? If there is no tracker, keep applicable Git conventions.
