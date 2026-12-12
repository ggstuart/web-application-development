---
title: Not found is an error
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 1fr 2fr
---

When no route matches, the router can't carry on, so it [throws](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/throw) an error.

> A class of our own says what kind of problem it is.

```js
export class NotFoundError extends Error {}

throw new NotFoundError("No route for /nope");
```

> Code further up can [catch](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/try...catch) it, and check its kind with `instanceof`.

```js
try {
    return app.handle(ctx);
} catch (error) {
    if (error instanceof NotFoundError) {
        return notFoundController();
    }
    throw error;
}
```

Throwing lets the code that finds a problem hand it to the code that knows what to do about it.

<!--
Speaker notes:
Every 404 in the app will be a thrown NotFoundError from now on: unknown path, missing book, bad page number. Unexpected errors are re-thrown.
-->
