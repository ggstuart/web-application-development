---
title: Matching paths
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 2fr 1fr
---

[URLPattern](https://developer.mozilla.org/en-US/docs/Web/API/URLPattern) is a web standard for matching URLs.

```js
const pattern = new URLPattern({ pathname: "/assets/*" });
pattern.test("http://localhost:8000/assets/styles.css"); // true
pattern.test("http://localhost:8000/books");              // false
```

> `*` matches anything.
>
> Later, named parts such as `/books/:bookId` will let one route match every book.

The router tries each route's pattern in turn.

<!--
Speaker notes:
Named groups come in the resources unit; just tease them here.
-->
