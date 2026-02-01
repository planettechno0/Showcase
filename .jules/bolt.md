## 2026-02-01 - Template Cloning Performance
**Learning:** In this vanilla JS environment, switching from `createElement`/`innerHTML` loop to `DocumentFragment` + `template.cloneNode(true)` reduced rendering time by ~61% (571ms to 218ms for 200 iterations).
**Action:** Prefer template cloning for list rendering in vanilla JS projects.
