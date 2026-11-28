# C# & .NET Coding Standards

<!--
Tech-specific judgment calls and common .NET pitfalls.
Keep formatting and syntax rules in `.editorconfig` and Roslyn analyzers rather than here.
-->

## Build, SDK & Layout

- Pin the .NET SDK in `global.json` with `"rollForward": "latestFeature"`.
- Enable `<TreatWarningsAsErrors>true</TreatWarningsAsErrors>` in `Directory.Build.props` or project files.
- Always append to `$(NoWarn)` instead of overwriting it: `<NoWarn>$(NoWarn);CS1591</NoWarn>`.
- Put style rules (no `this.`, language keywords over BCL types, `readonly` fields, file-scoped namespaces, `using` outside namespace) in `.editorconfig` and enforce them at build time.
- Place private fields at the end of a type and keep `=>` at the end of the preceding line.

## Strings, URIs, Equality & Culture

- Always pass an explicit `StringComparison` (e.g., `StringComparison.Ordinal`) or `IComparer<string>` (`StringComparer.Ordinal`) to string operations and sorting. Use `==` for ordinal string equality.
- Avoid `Uri.ToString()`—it unescapes characters and can corrupt URLs. Use `Uri.AbsoluteUri` for absolute URIs or `Uri.OriginalString` for relative URIs.
- Prefer `""` over `string.Empty`, `nameof(T)` over `typeof(T).Name`, and `using static System.FormattableString;` (`Invariant($"...")`) for culture-invariant formatting.
- Pass `CultureInfo.InvariantCulture` to round-trippable `ToString()` calls and ISO 8601 UTC date formatting/parsing.
- Avoid unnecessary interpolated or verbatim strings, and never write JS-style `${...}` inside C# interpolated strings.
- Only override `ToString()` for debugging (prefer `[DebuggerDisplay]`), unless the type has an obvious culture-invariant string representation.
- Always override `Equals` and `GetHashCode` together on value types (`IEquatable<T>`), use `ReferenceEquals(obj, null)` inside class `Equals`, and never throw from equality or hash methods.
- Remember that .NET `Regex` operates on UTF-16 code units, not Unicode code points (surrogate pairs).

## Collections, LINQ & Expressions

- Defensively copy incoming `IEnumerable<T>` arguments in constructors instead of wrapping caller-mutable lists.
- Use `TryGetValue` instead of `ContainsKey` followed by an indexer, and use `ConcurrentDictionary.GetOrAdd` for concurrent dictionaries.
- Remember that `Enumerable.Sum` on nullable numeric sequences skips `null` and never returns `null`.
- Branch nullable parameters outside ORM/LINQ queries so SQL emits `IS NULL` instead of `= NULL` or slow `CASE` expressions.
- Prefer null-conditional operators (`?.`) over manual null ternaries, avoid constant `switch` expressions (`true switch { ... }`), and prefer static dispatch (interfaces/Visitor) over `dynamic` or reflection.
- Cache read-only or event-forwarding collection wrappers returned by properties; never allocate a new `ReadOnlyObservableCollection<T>` inside a getter.

## Concurrency, Events & `IDisposable`

- Never `lock (this)`; use a dedicated private lock object, and never call default `Object.GetHashCode()` on a lock object.
- Prefer `async` methods over manual `Task.FromResult` when readability or exception semantics benefit (`async` captures synchronous exceptions on the returned `Task`).
- Copy event delegates to a local variable (or use `?.Invoke`) before invoking, and never invoke external event handlers while holding a lock.
- Avoid lambdas or local functions as event handlers when unsubscribing is required; delegate equality checks fail. Use weak subscriptions when a long-lived publisher notifies short-lived observers.
- Never write finalizers in shipping code; wrap unmanaged resources in `SafeHandle`.
- Make `Dispose()` idempotent, throw `ObjectDisposedException` on post-dispose calls, clear event subscribers on dispose, and guard concurrent `Dispose()` with `Interlocked.Exchange` when thread-safe.
- For sealed `IDisposable` classes, implement `Dispose()` directly. For unsealed classes, use `protected virtual void Dispose(bool disposing)` and call `base.Dispose(disposing)` in a `finally` block.
- Avoid `IDisposable` on value types (structs) unless profiling demands it. Remember `MemoryStream.Dispose()` does not release its backing buffer, and pass `leaveOpen: true` (or a non-owning wrapper) when wrapping caller-owned streams.

## `HttpClient`

- Reuse `HttpClient` instances (inject via constructor or `IHttpClientFactory`); never instantiate a new `HttpClient` per request.
- Always dispose `HttpRequestMessage` and `HttpResponseMessage` instances.
- Handle per-request timeouts with `CancellationTokenSource.CancelAfter` (linked to the caller's token if present). Expect `OperationCanceledException` on timeout.

## Performance & Value Types

- Use `in` parameters for performance only with `readonly struct`; mutable structs trigger defensive copies on every member access.
- Use `IAlternateEqualityComparer<TAlternate, T>` (.NET 9+) with `GetAlternateLookup` for zero-allocation `Span` dictionary/set lookups, ensuring identical hashes across representations.
- In hot-path `async` or iterator local functions with frequent early exits, pass parameters explicitly instead of capturing outer variables to avoid closure allocations.
- Wrap compressing `GZipStream` or `DeflateStream` with `BufferedStream` when performing many small reads or writes.

## MySQL & Containers

- Use `MySqlConnector` (true async I/O, `CharacterSet=utf8mb4`, `ConnectionReset=True`).
- Use `utf8mb4` with `COLLATE utf8mb4_bin` by default for text and IDs; use `utf8mb4_0900_ai_ci` only when case-insensitive database comparison is explicitly required.
- Store `bool` as `BOOL` (not `BIT(1)`), 1-byte integers as `TINYINT` (not `TINYINT(1)`), and `Guid` as `CHAR(36) COLLATE ascii_general_ci` (or `BINARY(16)` for high-volume tables).
- For ASP.NET Core containers, use multi-stage Docker builds with distroless images, run as non-root, and bind to a non-privileged port.
