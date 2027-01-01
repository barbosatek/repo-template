# Coding Standards

<!--
Document judgment-call conventions that automated tools (linters, formatters,
typecheckers) cannot enforce mechanically. Used by agents during implementation
and code review.

Rule of thumb:
- If a linter, typechecker, or hook can catch it -> automate it, do not write it here.
- If a reviewer keeps catching the same judgment call -> add it here.
-->

## Core Qualities

- **Be consistent:** Match the existing style of the file and project before applying external preferences.
- **Use clever hacks sparingly:** Use them only as a last resort and document why.
- **Manage dependencies:** Remove unused packages and evaluate bundle size, startup cost, and transitive weight before adding new ones.

## Module & Architecture Design

- Align on the mental architecture model with the developer first (boundaries, data flow, key patterns, and ADRs), then deliver incrementally in thin vertical slices within that architecture.
- Prefer deep modules with small, clear interfaces over fragmented shallow wrappers.
- Favor composition over inheritance.
- Enforce strict layering: higher layers call down; lower layers notify up through events or callbacks. Keep core domain logic independent of infrastructure.
- Define explicit seams/adapters at external boundaries (databases, HTTP APIs, queues, filesystem) so core logic stays testable.

## Concurrency, Async & Resource Management

- Support explicit cancellation (`CancellationToken`, `AbortSignal`, or structured concurrency scopes) in async APIs.
- Clean up async work, timers, streams, and event subscriptions when their owning scope ends.
- Do not hide async work inside synchronous functions that launch unbounded background tasks.
- Never run slow or blocking work on UI threads.
- Document the thread-safety level of shared components (immutable, thread-safe, conditionally thread-safe, thread-compatible, thread-affined, or thread-hostile).
- Synchronize lazy initialization even on immutable or read-only-safe types, enforce thread affinity on affined types, and avoid mutating shared static state.

## Performance & Data Handling

- Profile before and after optimizing; never trade clarity for unverified micro-optimizations.
- Project only required columns in database and ORM queries before materializing results.
- Do not confuse deferred execution with streaming (e.g., sorting before taking top-k still evaluates the full sequence).
- Never persist runtime hash codes across runs or platforms; use an explicit deterministic hash or an RFC 4122 name-based UUID with a namespace GUID.
- Use invariant formatting and explicit UTC ISO 8601 for machine-parsed data and timestamps.

## Error Handling & Security

- **Separate domain errors from unexpected exceptions:** Define expected business failures (e.g., `InsufficientFunds`, `OrderAlreadyShipped`) in feature specs (`docs/specs/`) during requirements/grilling sessions, and return them explicitly rather than throwing. Let unexpected exceptions propagate to a centralized boundary.
- **Never leak internal details:** Never expose internal stack traces, secrets, or sensitive personal data to external callers.
- Never build SQL queries or shell commands with raw string interpolation; always use parameterized APIs.

## Observability & Telemetry

- **Use OpenTelemetry for instrumentation:** Instrument services with vendor-neutral OpenTelemetry (OTel) APIs/SDKs and export via OTLP so observability backends remain swappable without code changes.
- **Correlate traces, metrics, and logs:** Propagate W3C Trace Context (`traceparent`) across service and async boundaries, and include trace/span IDs (or correlation/request IDs) in structured logs so signals connect end-to-end.
- **Use structured logging:** Emit structured key-value fields rather than formatted strings, and use consistent log levels (`Debug`, `Info`, `Warn`, `Error`).
- **Log unexpected exceptions centrally:** Catch and log unhandled exceptions once at the application boundary (e.g., HTTP middleware or worker entrypoint) at `Error` level with exception message, stack trace, and trace/correlation ID. Do not log and rethrow at every layer.
- **Follow OTel semantic conventions & guard cardinality:** Use standard OpenTelemetry attribute names for HTTP, DB, messaging, and RPC spans/metrics, and keep metric labels low-cardinality (never put unbounded values like user IDs, request IDs, or raw URLs in metric dimensions).
- **Scrub secrets and PII from all telemetry:** Never record passwords, tokens, API keys, or sensitive personal data in logs, span attributes, or metric labels.

## Internationalization & Unicode

- Support full Unicode (`utf8mb4` in MySQL) across all string processing and storage.
- Process Unicode text by code points or grapheme clusters; never slice or reverse UTF-16 strings by raw 16-bit code units.
- Externalize user-visible UI text for internationalization (i18n) by default in customer-facing products, unless localization is explicitly out of scope.

## Testing

- Follow `TESTING_STANDARDS.md` for test levels, scope, coverage targets, and regression-test requirements.

## Naming & Self-Documenting Code

Follow Robert C. Martin's *Clean Code* naming principles:

- **Make code self-documenting:** Express intent through clear names, small focused functions, and explicit types. If code needs a comment to explain *what* it does, refactor the code instead.
- **Use domain terms:** Prefer canonical problem-domain names from `GLOSSARY.md`; use standard solution-domain terms (e.g., `Queue`, `Adapter`, `Repository`) for technical concepts.
- **Reveal intent:** Choose names that explain *what* a symbol represents and *why* it exists without needing a comment (`elapsedDays`, not `d`).
- **Avoid disinformation and noise words:** Do not misrepresent types (e.g., avoid `accountList` if it is not a list). Cut meaningless suffixes such as `Data`, `Info`, `Helper`, or `Manager`.
- **Make meaningful distinctions:** Never distinguish symbols with numbered suffixes (`a1`, `a2`) or vague synonyms.
- **Use pronounceable, searchable names:** Avoid cryptic abbreviations and magic numbers; extract named constants.
- **Match grammar to role:** Use nouns for classes and types (`InvoiceParser`), verbs for functions and methods (`calculateTotal`), and predicates for booleans (`isValid`, `hasExpired`).
- **Pick one word per concept:** Use one consistent verb for equivalent operations across the codebase (do not mix `fetch`, `retrieve`, and `get` for the same concept).
- **Scale name length with scope:** Keep short names (`i`, `x`) to tiny scopes like tight loops or short lambdas; use more descriptive names as scope grows.
- **Avoid type encodings:** Skip Hungarian notation and redundant type prefixes unless required by language convention (e.g., `I` for C# interfaces).

## Comments

- **Do not explain the code:** Code must be self-explanatory. Never write comments that restate *what* the code does, narrate control flow, or compensate for unclear naming or structure—refactor the code instead.
- **Explain *why*, only in exceptional cases:** Add a comment only when the code itself cannot capture the reasoning behind a decision. Valid exceptions include:
  - **Upstream bugs & workarounds:** Working around a library, framework, browser, or OS bug (include a link to the tracking issue or ticket).
  - **External constraints & quirks:** Undocumented third-party API behavior, protocol/platform limitations, or legal/compliance requirements that force a specific implementation.
  - **Non-obvious invariants & concurrency hazards:** Subtle ordering requirements, lock guarantees, or race-condition preventions that would break if someone "cleans up" the code.
  - **Deliberate tradeoffs & rejected alternatives:** Explaining why a simpler or more idiomatic approach was intentionally avoided (e.g., a profiled performance optimization or backwards-compatibility constraint).
  - **Non-obvious domain rules:** Business edge cases or regulatory formulas whose rationale is not self-evident from domain names alone (link to the spec or ADR when available).
- **Keep comments accurate:** Update or delete comments whenever the surrounding code changes; stale comments are worse than no comments.

## Suppressions, Repo Config & Source Control

- Keep a root `.editorconfig` (`root = true`, `charset = utf-8`, `end_of_line = lf`, `trim_trailing_whitespace = true`) and `.gitattributes` (`* text=auto eol=lf`).
- Keep code-generation templates thin and mark generated files clearly; delegate logic to regular code.
- Justify every lint or analyzer suppression (`eslint-disable`, `#pragma warning disable`, etc.) with a comment on the preceding line explaining why.
- Keep each commit to one logical change. Write commit messages in imperative mood and explain *why*, not just *what*.
- Prefer `git rebase` over merge commits when updating local work against a shared branch; write descriptive merge messages when merging.

## Pre-PR Self-Check

- **Spec check:** Does the change satisfy the agreed requirements and edge cases?
- **Standards check:** Does it follow this file, relevant tech guides below, `GLOSSARY.md`, and accepted ADRs in `docs/adr/`?
- **Cleanliness:** Are local rough edges tidied up and any newly orphaned code or imports removed?
- **Proof:** Were tests, typechecks, and linters actually run and verified?

## Tech-Specific Standards (Read On Demand)

- **C# & .NET:** `docs/standards/csharp-dotnet.md`
- **JavaScript & TypeScript:** `docs/standards/javascript-typescript.md`
- **React:** `docs/standards/react.md`
- **Android & Kotlin:** `docs/standards/android-kotlin.md`
- **Web & HTTP APIs:** `docs/standards/web-api.md`
