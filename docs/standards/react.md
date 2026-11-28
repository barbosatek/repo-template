# React Coding Standards

<!--
Tech-specific judgment calls for React applications.
All rules in `docs/standards/javascript-typescript.md` also apply.
-->

## Component Design & Composition

- Write small, focused components; prefer function components with hooks over class components.
- Extract a new React component instead of writing helper `render*()` functions.
- Destructure props and state at the top of the component or method.
- Avoid prop spreading (`{...props}`); pass props explicitly.
- Reduce prop drilling with composition (`props.children`), layout wrappers, custom hooks, or scoped Context.
- Expose React Context through a custom hook (e.g., `useThing`) instead of exporting `Consumer`.
- Import built-in hooks as named imports (`import { useState } from 'react'`) and other React APIs via the default import (`import React from 'react'`).

## Lifecycle, Async & Environment Safety

- Extract non-trivial async logic into private custom hooks.
- Never start async work before mount (use `useEffect`). Cancel pending requests, timers, and subscriptions on unmount.
- Assume every component will be server-rendered, unmounted and remounted, and rendered in multiple instances.
- Avoid hardcoded HTML `id` attributes in reusable components; nest form inputs inside `<label>` elements instead.
- Do not apply `React.memo` or `PureComponent` blindly; profile first. For memoized list items, avoid prop-identity churn (stabilize handlers, memoize derived objects/arrays, and virtualize long lists).

## Accessibility, Events & Styling

- Dismiss modals and menus when focus leaves the container (not only on outer clicks) so keyboard users can close them.
- Avoid `event.stopPropagation()`; fix the component hierarchy instead.
- Use CSS variables for dynamic or computed styles instead of inline layout styles.
- With CSS Modules, keep a 1-to-1 relationship between each component and its CSS file; do not share CSS Module files across components.
- Internationalize all user-visible text by default.
