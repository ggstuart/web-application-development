---
title: Another way to say yes
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 1fr 2fr
---

Admins need to see every profile, even private ones.

> One more `||` in one predicate, and every route and view that asks it agrees.

```js
export const canViewUser = (user, targetUser) =>
    isSelf(user, targetUser) ||
    isAdmin(user) ||
    Boolean(targetUser.isPublic);
```

That's the payoff of naming our questions.
