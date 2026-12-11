---
title: next(ctx)
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 2fr 1fr
---

A middleware is a function that receives the context and a `next` function.

```js
export async function withLogs(ctx, next) {
    const { url, request } = ctx;
    console.log(`${request.method} ${url.pathname}`);
    const response = await next(ctx);
    console.log("RESPONSE", response.status);
    return response;
}
```

> Code before `next` runs on the way in; code after it runs on the way out.
>
> A middleware could also decide *not* to call `next`. We'll use that later, for guards.

The router builds the chain: middleware first, the route's controller last.

<!--
Speaker notes:
A shortened withLogs; the exercise version logs a little more. Plant the guard idea for unit 14: a middleware that doesn't call next.
-->
