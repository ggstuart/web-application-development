---
title: The same few lines
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 1fr 2fr
---

Each new controller starts the same way.

> Load the shelf, check it exists. Load the book, check it exists. Only then do the real work.

```js
const shelf = getShelfById(ctx.params.shelfId);
if (!shelf) throw new NotFoundError(…);
const book = getBookById(ctx.params.bookId);
if (!book) throw new NotFoundError(…);
// … the actual job
```

Repeated code is easy to forget in the next controller. A forgotten check is a bug, or worse.

<!--
Speaker notes:
Let students feel the repetition across three or four controllers before introducing the fix.
-->
