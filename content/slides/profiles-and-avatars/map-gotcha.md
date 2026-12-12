---
title: map passes more than you think
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 1fr 2fr
---

[map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map) calls its function with *three* arguments: the item, its index and the array.

> If a partial has an optional second argument, passing it straight to `map` fills that argument with the index.

```js
// calls shelfCard(shelf, 0, shelves) …
shelves.map(shelfCard);

// says exactly what we mean
shelves.map((shelf) => shelfCard(shelf));
```

Write the arrow function, and say exactly what you mean.

<!--
Speaker notes:
A real bug: the exercise explains why shelves.map(shelfCard) no longer works, and the challenge has students put it back to see the index in the footers.
-->
