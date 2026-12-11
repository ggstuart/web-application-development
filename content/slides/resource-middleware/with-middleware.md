---
title: Loading middleware
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 2fr 1fr
---

Each `with` middleware loads one thing, or stops the route.

```js
export function withShelf(ctx, next) {
    const { params: { shelfId } } = ctx;
    const shelf = getShelfById(Number(shelfId));
    if (!shelf) {
        throw new NotFoundError(`Shelf ${shelfId} not found`);
    }
    ctx.data.shelf = shelf;
    return next(ctx);
}
```

> A controller behind it can *rely* on `ctx.data.shelf`. It never needs to check again.

Controllers shrink back to their one job.

<!--
Speaker notes:
The naming convention: with... loads something. Later we'll meet require..., must... and may... guards.
-->
