---
title: Guards from questions
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 1fr 2fr
---

Every `may` guard looked the same, apart from its question. So a factory makes them.

> Give `requirePermission` a predicate and the name of the thing on `ctx.data`.

```js
const mayViewUser = requirePermission(canViewUser, "targetUser");
const mayViewShelf = requirePermission(canViewShelf, "shelf");

app.get("/users/:userId", withTargetUser, mayViewUser, userController);
```

The route and the view ask the very same function, so they can't disagree.

<!--
Speaker notes:
Show requirePermission's body if there's time: call the predicate with ctx.user and ctx.data[key], next or throw NotFoundError.
-->
