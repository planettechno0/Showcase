## 2024-05-22 - DOM Reflow Bottleneck in Product Rendering
**Learning:** In the vanilla JS architecture, appending elements inside a loop (`container.appendChild`) for the product list caused massive reflow overhead (356ms for 5k items).
**Action:** Always use `DocumentFragment` for batch DOM insertions in `render()` functions. This reduced rendering time by ~73% (to 95ms).
