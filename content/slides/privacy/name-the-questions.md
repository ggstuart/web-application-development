---
title: Name the questions
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 1fr 2fr
---

We're asking more and more questions about permissions. Each one gets a name, in one module.

> A **predicate** is a function that answers yes or no.

```js
export const isSelf = (user, targetUser) => user?.id === targetUser.id;
export const canViewUser = (user, targetUser) =>
    isSelf(user, targetUser) || Boolean(targetUser.isPublic);
```

All our rules about who may do what, in one place, readable as sentences.

<!--
Speaker notes:
The admin clause arrives in unit 17; this is the unit 16 version of canViewUser.
-->
