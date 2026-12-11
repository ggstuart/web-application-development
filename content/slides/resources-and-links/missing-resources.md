---
title: Missing resources
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 1fr 2fr
---

Anyone can type **/books/99999**. The route matches, but there is no such book.

> The model returns nothing; the controller throws.

```js
const book = getBookById(ctx.params.bookId);
if (!book) throw new NotFoundError(`No book ${ctx.params.bookId}`);
```

One page for every missing thing: our not found page, with a `404`, answered by `withErrors`.

<!--
Speaker notes:
Same pattern as bad page numbers. Later this check moves into middleware (unit 10).
-->
