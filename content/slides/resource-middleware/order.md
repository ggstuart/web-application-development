---
title: Order in the chain
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 2fr 1fr
---

Handlers run in the order they're listed.

```js
app.post(
    "/shelves/:shelfId/delete",
    withShelf,
    deleteShelfController,
);
```

> A handler can only use what earlier handlers put on `ctx`.
>
> A new feature behind `withShelf` gets the not found check for free, even as a stub.

Reading a route tells you everything that happens to a request.

<!--
Speaker notes:
The exercise challenge asks students to swap the order and predict what breaks.
-->
