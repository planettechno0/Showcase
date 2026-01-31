## 2024-05-22 - [DOM Rendering Optimization]
**Learning:** In this specific vanilla JS environment, replacing `createElement` + `innerHTML` + repeated `appendChild` with `<template>` cloning + `DocumentFragment` yielded a ~60% performance improvement in rendering benchmarks.
**Action:** Default to Template Cloning strategies for list rendering in this project, and prefer `textContent` for text insertion to avoid serialization overhead and XSS risks.
