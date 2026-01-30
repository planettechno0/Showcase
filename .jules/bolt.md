## 2026-01-30 - [Vanilla JS List Rendering]
**Learning:** Benchmarking confirmed that using `<template>`, `cloneNode(true)`, and `DocumentFragment` provides an 11-26% performance improvement over `innerHTML` string concatenation for list rendering in this specific environment. It also enhances security by using `textContent` for text nodes.
**Action:** Use the template cloning pattern for all future dynamic list rendering tasks in this project.
