---
title: Small questions make bigger ones
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 1fr 2fr
---

Predicates combine with `||` and `&&`.

> `isOwner` is a building block, so it isn't exported. Only the `can` questions are.

```js
const isOwner = (user, resource) => user?.id === resource.ownerId;
export const canUseShelf = (user, shelf) => isOwner(user, shelf);
export const canViewShelf = (user, shelf) =>
    isOwner(user, shelf) || Boolean(shelf.isPublic);
```

Each question is one line, and each is easy to check against the rules in plain English.
