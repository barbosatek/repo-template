# JavaScript & TypeScript Coding Standards

<!--
Tech-specific judgment calls for JS/TS repositories.
Enforce formatting and syntax rules via ESLint, Prettier, and `tsconfig.json`.
-->

## Linting & Types

- Run ESLint, Prettier, and TypeScript typechecks in CI; fail builds on errors.
- Justify every `eslint-disable` comment with an explanation on the preceding line.
- Publish TypeScript type annotations (`types` in `package.json`) for all shared libraries.

## Exports & Module Structure

- Prefer named exports, even for files with a single export, so text search and renames stay reliable. Use default exports only when required by a third-party API (e.g., `React.lazy`).
- Match file names to their primary export name (`UserAccount.ts` for `export class UserAccount`).
- Use `index.ts` / `index.js` only to expose a directory's public API. Never import a sibling or ancestor index from inside that directory (avoids circular references).

## Clarity & Expressions

- Use strict comparison operators (`===`, `!==`). Avoid confusing truthy/falsy coercion chains.
- Use a block body (`=> { ... }`) instead of a concise arrow body when the function does not return a meaningful value.

## Async & Cancellation

- Accept and respect `AbortSignal` (`AbortController`) in async APIs and fetch helpers.
- Pair every `setTimeout` and `setInterval` with `clearTimeout` or `clearInterval`, and cancel debounced or throttled functions when no longer needed.
- Never assume mutable state is still valid inside async continuations.

## Dependency Weight

- Measure bundle and startup impact before adding packages. Prefer tree-shakeable or subpath imports over monolithic libraries.
