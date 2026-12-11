---
title: Waiting for a result
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 1fr 2fr
---

Some work takes time: reading a form, hashing a password, waiting for the rest of the chain.

> An [async](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function) function returns a *promise* of a result.
>
> [await](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/await) pauses the function until the promise settles, without blocking other requests.

```js
try {
    return await next(ctx);
} catch (error) { … }
```

Without `await`, an error thrown later in the chain would slip past our `catch`.

<!--
Speaker notes:
The key bug the exercise demonstrates: returning a promise without await means try/catch doesn't catch the later rejection.
-->
