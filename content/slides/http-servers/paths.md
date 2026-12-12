---
title: Which file was asked for?
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 1fr 2fr
---

Every request comes with a URL. Its *path* says what was asked for.

> The [URL](https://developer.mozilla.org/en-US/docs/Web/API/URL) API splits a URL into its parts.

```js
const url = new URL(request.url);
console.log(url.pathname); // "/assets/styles.css"
```

A server is mostly code that looks at the request and decides which answer fits.

<!--
Speaker notes:
Introduce the URL API here; it comes back again and again (query strings in unit 7, URLPattern in unit 6).
-->
