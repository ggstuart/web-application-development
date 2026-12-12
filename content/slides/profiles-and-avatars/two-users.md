---
title: Two users in one request
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 1fr 2fr
---

On a profile page, two users matter.

> `ctx.user` is who is *asking* (from the session). `ctx.data.targetUser` is who the page is *about* (from the address).

```js
app.get("/users/:userId", withTargetUser, userController);
```

Keep them apart: mixing them up is how someone ends up editing another person's profile.

<!--
Speaker notes:
withTargetUser works just like withShelf.
-->
