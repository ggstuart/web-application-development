---
title: A context object
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 2fr 1fr
---

Each controller receives one object, `ctx`, holding everything about the current request.

```js
const ctx = { request };
return homeController(ctx);
```

> Today it only holds the request.
>
> Later it will carry the URL, the page's data, the signed-in user and more, without changing a single controller's arguments.

Many server frameworks use the same idea, often called a *context* or *request object*.

<!--
Speaker notes:
Motivate ctx now so that unit 6 (one context everywhere) feels natural. Mention Koa, Oak and Hono use ctx.
-->
