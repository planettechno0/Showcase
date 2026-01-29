## 2024-05-23 - [DOM Manipulation Strategy]
**Learning:** `DocumentFragment` combined with `<template>` cloning proved ~32% faster (110ms vs 162ms) than `innerHTML` string concatenation for rendering the product list in this Vanilla JS environment.
**Action:** Prefer `cloneNode(true)` and `DocumentFragment` for list rendering to minimize reflows and improve execution speed.
