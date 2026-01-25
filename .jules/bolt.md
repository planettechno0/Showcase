## 2024-05-22 - DOM Batching
**Learning:** The `render` function was causing layout thrashing by appending elements one by one.
**Action:** Always use `DocumentFragment` for list rendering in this vanilla JS architecture to batch DOM updates.
