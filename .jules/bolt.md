# Bolt's Journal

This journal tracks critical performance learnings, failed experiments, and architectural bottlenecks.

## 2024-05-22 - [DOM Manipulation Strategy]
**Learning:** In this Vanilla JS codebase, replacing `innerHTML` string concatenation with `DocumentFragment` and `template.cloneNode(true)` yielded a ~26% performance improvement (7100ms -> 5210ms) when rendering ~5000 items.
**Action:** Prefer `DocumentFragment` for list rendering in this project over template literals, especially as the dataset grows.
