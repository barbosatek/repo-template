# Testing Standards

<!--
Testing conventions across three categories: Unit Tests, Integration Tests
(including E2E / browser verification), and Evals (for AI/LLM features).
Customize placeholders in the consuming repository.
-->

## Core Rules

- **TDD by default:** Write tests first; only add tests after implementation in exceptional cases.
- **Bug fixes & regressions always require regression tests:** Every bug fix or regression fix—including small UI, state, or async timing fixes—must include a test in the same change that reproduces the failure (fails before the fix, passes after). Never treat a fix as done until the regression test is written and passing.
- **Dedicated test location:** Keep tests in their own project or folder (`tests/unit/`, `tests/integration/`, `tests/evals/`) rather than co-located with source files, mirroring the source directory structure. *(Language exceptions such as Rust `#[cfg(test)] #[allow(non_snake_case)] mod tests` or Go `*_test.go` are permitted for testing private helpers using exact `UnitOfWork_StateUnderTest_ExpectedBehavior` names without linter warnings; keep integration and E2E tests in dedicated folders.)*
- **Clear test structure:** Organize every test into explicit **Arrange**, **Act**, and **Assert** sections.
- **Coverage targets (Agile Testing Pyramid):** Target **90%+ code coverage** from unit tests (the fast, in-memory base) and **100% combined code coverage** once integration tests cover the remaining real I/O, DB, network, browser, and wiring seams. Never game coverage with weak assertions; exclude only generated or boilerplate files via coverage config.
- **Automated threshold enforcement:** Configure a `≥90%` line-coverage gate in the test runner config on Day 1 (e.g., Vitest `coverage.thresholds.lines: 90`, `pytest --cov-fail-under=90`, or `cargo llvm-cov --fail-under-lines 90`) so coverage regressions fail automatically instead of relying on manual checks.

## Required Tests for Builds

A failed required level blocks the build. Unit tests always run first. They run in memory and need no network, database, or other service.

### Configure the project

1. Set the unit test command in [AGENTS.md](AGENTS.md#commands). Only its command can change. Never remove unit tests or make them optional.
2. Edit **Other Test Levels** in the same file. Add, rename, reorder, or remove rows as needed. Give each level a unique name, command, and `Yes` or `No` setting.
3. Keep Integration required by default. Evals default to optional because they need a network and a model. A project can change either setting.
4. For example, add a Browser row with the browser test command. Set it to `Yes` to require it or `No` to skip it during builds.
5. Commit requirement changes for review. Never use flags, environment variables, or local overrides to skip a required level.

### Run a build

- Stop if the configuration is missing or invalid. Explain the problem, including duplicate names, invalid settings, or any attempt to disable unit tests.
- Treat placeholders and blank commands as unset. Stop if a required command is unset or its tool is unavailable. Name the level and the problem.
- Run unit tests, then run each required level in file order. Report each optional level as skipped. Never run it as part of the build.
- A required level must run at least one test. Configure the runner to fail on zero tests. If it has no such option, document the limit for that level.
- On the first failure, name the level and stop. Never retry automatically or start the build step. Report the failure to the user.
- Start the build step only after all required levels pass. Keep dev servers and watch mode independent.

### Enforce the rule in a project

This template gives instructions to agents. It has no executable build. Until the project enforces the rule, agents must run the checks before invoking the build tool.

When scaffolding, wire the sequence into the project's standard build command. Return a non-zero exit code on failure. Use the same command locally and in CI. A direct call to the underlying build tool bypasses the checks.

Keep one source of truth. If the native build needs a different format, move the level definitions to one committed project file. Replace the unit command and table in `AGENTS.md` with a link to that file. Once the standard command runs the checks, agents invoke it once.

### Test the build command first

Before implementing the rule in a project, write tests with fake commands that record each invocation. Check the order, output, and exit code.

| Given | Expected result |
| --- | --- |
| All required levels pass | Unit tests run first. The other required levels run in order. The build runs once and exits with zero. |
| Each required level fails in turn | Name the failed level. Exit non-zero. No later command runs. |
| An optional command would fail | Name the skipped level. Never invoke it. The build succeeds. |
| A project adds a required level | Run it in its configured position before the build. |
| The configuration is missing or invalid | Explain the error. Exit non-zero without building. |
| Unit tests are absent, optional, or lack a command | Report the unit test error. Exit non-zero without building. |
| A required command or tool is missing | Name the level and missing command or tool. Exit non-zero without building. |
| A required runner detects zero tests | Name the level. Exit non-zero without building. |

---

## 1. Unit Tests (Isolated In-Memory)

All unit tests run isolated in memory—all I/O, database, network, and external dependencies must be abstracted behind interfaces (mocked or faked). As unit size grows, the focus shifts from method-level behavior to business behavior.

| Size | Scope | Focus | Naming Style | Collaborators & Assertions |
| --- | --- | --- | --- | --- |
| **Small** | Single method in a class | Method implementation behavior | `UnitOfWork_StateUnderTest_ExpectedBehavior` | Always assert exact argument values and call counts on mocked collaborators (plus return values/state). |
| **Medium** | Multiple public methods in a class | Class behavior | `UnitOfWork_StateUnderTest_ExpectedBehavior` | Always assert exact argument values and call counts on mocked collaborators (plus return values/state). |
| **Large** | Multiple classes | Business behavior | Given-When-Then | Prefer in-memory fakes over mocks at I/O boundaries; verify business outcomes. |
| **XLarge** | Multiple projects / modules | Cross-module business behavior | Given-When-Then | Prefer in-memory fakes over mocks at I/O boundaries; verify business outcomes. |

- **PascalCase rule (`UnitOfWork_StateUnderTest_ExpectedBehavior`):** Write all three segments in **PascalCase** separated by exactly two underscores, even in `snake_case` or `camelCase` languages (for example, `CalculateTotal_EmptyCart_ReturnsZero`, not `calculate_total_EmptyCart_ReturnsZero` or `calculateTotal_EmptyCart_ReturnsZero`).

---

## 2. Integration Tests (Real Dependencies)

Integration tests exercise real dependencies—databases, filesystem I/O, network services, or browsers—and do **not** run isolated in memory.

- **Naming:** Given-When-Then (with Arrange / Act / Assert sections).
- **Focus:** Where possible, verify business behavior through real boundaries (exercising wiring as a byproduct rather than testing wiring in isolation).
- **E2E & Frontend Browser Verification (subtype):** End-to-end user journeys belong under integration tests. For frontend applications, always include a browser verification suite.

---

## 3. Evals (AI / LLM Features)

Evals are the test equivalent for LLM-powered features and must be wrapped in the repository's standard test framework.

- **Scope:** Always add evals that test LLM instructions in isolation when possible; include surrounding business logic in code only when necessary.
- **Execution:** Because the LLM is a network dependency, run optional evals separately in CI or locally on request. Required evals run during every standard build.
- **Pass thresholds & graders:** `<Define pass-rate thresholds, datasets, and grading rubrics in the consuming repo.>`
