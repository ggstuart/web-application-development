---
title: "Status first, then the thing"
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 2fr 1fr
---

Promoting a user needs two checks.

```js
app.post("/users/:userId/promote",
    mustBeSignedIn, requireAdmin,
    withTargetUser, mayChangeAdmin,
    promoteController);
```

> Are you an admin? A question about you alone, so first.
>
> May you change *this* user? Not yourself: an admin can't remove their own admin, with the button or a forged form.

The route reads like the rule.

<!--
Speaker notes:
canChangeAdmin = isAdmin(user) && !isSelf(user, targetUser), with ForbiddenError. In server/main.js this route stays on one line; it is split here only to fit the slide.
-->
