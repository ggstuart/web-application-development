---
title: Template literals
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 1fr 2fr
---

Backticks make strings that can span lines and include values.

> Joining strings with `+` works, but gets messy quickly.

```js
const line = book.title + " by " + book.author
    + " (" + book.year + ")";
```

> A [template literal](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals) puts each value in `${}`.

```js
const line = `${book.title} by ${book.author} (${book.year})`;
```

We will build every web page in this module with template literals.

<!--
Speaker notes:
Used throughout the books data exercise, and later for every view.
-->
