---
title: Destructuring
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 1fr 2fr
---

[Destructuring](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring) takes values out of an object or array into variables.

> Pick properties out of an object by name.

```js
const { title, author } = book;
```

> It keeps a function short and readable.

```js
function formatBook(book) {
    const { title, author, year } = book;
    return `${title}\nby ${author} (${year ?? "unknown"})`;
}
```

Our server code uses this pattern constantly, such as `const { request, url } = ctx;`.

<!--
Speaker notes:
Introduced in the books data exercise.
-->
