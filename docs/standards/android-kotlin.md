# Android & Kotlin Coding Standards

<!--
Tech-specific judgment calls for Android and Kotlin repositories.
-->

## Style & Static Analysis

- Follow Google's Android Kotlin Style Guide and enforce it with `ktlint` (with Android mode) or Spotless.
- Format Java files with Palantir Java Format to align line wrapping with Kotlin.
- Run Android Lint in CI with `lint.checkDependencies = true` on the app module and `lint.warningsAsErrors = true` on every Gradle module.

## Architecture, Coroutines & Structured Concurrency

- Keep Android framework dependencies out of business and presentation logic behind interfaces so ViewModels and presenters unit-test on the JVM.
- Embrace function coloring: expose `suspend` functions instead of synchronous functions that secretly launch coroutines.
- Never implement `CoroutineScope` on classes without a well-defined lifecycle (such as singleton API clients).
- Reuse existing lifecycle-bound scopes (`lifecycleScope`, `viewModelScope`) before creating a new `CoroutineScope`, and default UI scopes to `Dispatchers.Main`.
- Use `coroutineScope { async { ... } }` inside `suspend` functions so child jobs inherit the caller's lifecycle and cancel automatically.
- Manage dispatcher switches inside `suspend` functions (`withContext`) and avoid returning `Job` from presenter or domain methods.
