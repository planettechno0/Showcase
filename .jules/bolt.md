## 2026-02-04 - DocumentFragment Rendering
**Learning:** Switching from string concatenation (`innerHTML`) to `DocumentFragment` with `<template>` cloning reduced list rendering time by ~80% (from ~115ms to ~23ms for ~1100 items). This highlights the high cost of HTML parsing and potential layout thrashing in the previous approach.
**Action:** Use `DocumentFragment` and `cloneNode` for all future list rendering tasks in this project.
