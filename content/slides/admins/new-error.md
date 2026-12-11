---
title: A new kind of error
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 1fr 2fr
---

Controllers and guards throw. `withErrors` answers.

> One more line turns every `ForbiddenError` into a 403 page.

```js
if (error instanceof NotFoundError) return notFoundController(ctx);
if (error instanceof ForbiddenError) return forbiddenController(ctx);
```

And `requirePermission` gains an optional third argument: which error to throw when the answer is no.

<!--
Speaker notes:
requirePermission(predicate, key, DeadEnd = NotFoundError).
-->
