## 2024-05-23 - DOM Construction Performance
**Learning:** In this specific environment (likely V8 based), simply using `DocumentFragment` to batch appends provided negligible performance improvement (~4%). However, switching to a Template Cloning strategy (`cloneNode(true)`) to avoid repeated HTML parsing in the loop yielded a massive ~40% speedup.
**Action:** When rendering large lists, prefer cloning a prepared template node over repeatedly setting `innerHTML`, even if using `DocumentFragment`.
