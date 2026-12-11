---
title: Guard factories
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 1fr 2fr
---

A guard needs to know where to send people who fail it, so we make guards with a factory.

> `requireUser` takes a fallback controller and returns a middleware.

```js
export function requireUser(fallback) {
    return (ctx, next) => {
        if (ctx.user) return next(ctx);
        return fallback(ctx);
    };
}
const mustBeSignedIn = requireUser(signinRedirectController);
```

`requireGuest` is its mirror image: it keeps signed-in users away from sign up and sign in.

<!--
Speaker notes:
Same factory idea as minLength and withValidation.
-->
