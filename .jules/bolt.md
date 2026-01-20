## 2024-05-22 - [Vanilla JS DOM Performance]
**Learning:** Initial rendering loop caused N reflows by appending directly to the DOM.
**Action:** Use `DocumentFragment` for all list rendering to batch insertions into a single reflow.
