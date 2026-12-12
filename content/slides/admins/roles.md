---
title: Roles
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 1fr 2fr
---

Some users look after the others. A flag says who.

> `isAdmin` is a column, and a predicate. `requireAdmin` is a guard about your status alone.

```js
app.get("/users", mustBeSignedIn, requireAdmin, usersController);
```

Only admins see the users link, and only admins can open the page. Both, as always.

<!--
Speaker notes:
Status guards go before anything is loaded, like mustBeSignedIn.
-->
