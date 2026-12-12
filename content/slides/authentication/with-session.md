---
title: Who is this? Every request
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 1fr 2fr
---

Every request needs to know who is asking, so this is app-wide middleware.

> `withSession` reads the cookie, looks up the session, and puts the user on `ctx.user`.

```js
export function withSession(ctx, next) {
    ctx.session = currentSession(ctx);
    ctx.user = ctx.session && getUserById(ctx.session.userId);
    return next(ctx);
}
```

The layout shows *Signed in as …*, and every controller can ask `ctx.user`.
