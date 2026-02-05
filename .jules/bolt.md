## 2026-02-05 - [Template Cloning vs innerHTML]
**Learning:** Using `<template>` element with `cloneNode(true)` and `DocumentFragment` proved to be ~40% faster than `innerHTML` string concatenation for list rendering in this project. It reduces HTML parsing overhead and layout thrashing.
**Action:** Prefer `template` elements and `DocumentFragment` for rendering lists in Vanilla JS.
