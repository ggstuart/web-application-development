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
const { params: { bookId } } = ctx;
const book = getBookById(Number(bookId));
if (!book) {
    throw new NotFoundError(`Book ${bookId} not found`);
}
```

One page for every missing thing: our not found page, with a `404`, answered by `withErrors`.

<!--
Speaker notes:
Same pattern as bad page numbers. Later this check moves into middleware (unit 10).
-->
