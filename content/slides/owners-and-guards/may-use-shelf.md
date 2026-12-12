---
title: A guard about you and a thing
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 1fr 2fr
---

This guard needs the shelf, so it goes after `withShelf`.

> It asks one question: is this your shelf?

```js
export function mayUseShelf(ctx, next) {
    if (ctx.user?.id === ctx.data.shelf.ownerId) return next(ctx);
    const { url, request } = ctx;
    throw new NotFoundError(
        `${request.method} ${url.pathname} is not permitted`,
    );
}
```

A forged form gets the not found page.

<!--
Speaker notes:
Why 404 and not 403? We don't admit what belongs to whom. Unit 17 brings 403 for status.
-->
