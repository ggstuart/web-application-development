---
title: Keeping the search
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 1fr 2fr
---

HTTP doesn't remember anything between requests. If the next page link should keep the search, the link has to carry it.

> [URLSearchParams](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams) builds a query string safely.

```js
function pageUrl(q, page) {
    const params = q ? { q, page } : { page };
    return `/books?${new URLSearchParams(params)}`;
}
```

> The search form appears on two pages, so it moves into a **partial**: a small view other views can use.

```js
import { searchForm } from "./partials/searchForm.js";
```

The search stays in the box, the title and every page link.

<!--
Speaker notes:
Statelessness is a theme we return to with cookies in unit 9 and sessions in unit 13.
-->
