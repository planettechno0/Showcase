## 2024-10-24 - [DOM Manipulation Performance]
**Learning:** In vanilla JS, replacing `innerHTML` string concatenation in a loop with `DocumentFragment` and `cloneNode(true)` yielded a ~50% rendering speedup (48ms -> 22ms) on a list of ~1000 items.
**Action:** Prefer `DocumentFragment` batching for list rendering over repeated DOM insertions or large string concatenations.
