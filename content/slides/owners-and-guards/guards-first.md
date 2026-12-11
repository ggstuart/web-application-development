---
title: Guards go first
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 2fr 1fr
---

A guard that only looks at `ctx.user` doesn't need anything else.

```js
app.post("/shelves",
    mustBeSignedIn, validateNewShelf, createShelfController);
```

> So it goes first: there's no point loading or validating anything for a visitor who will be turned away.
>
> Reading the route tells you exactly who can use it.

Order in the chain is part of the security.

<!--
Speaker notes:
In server/main.js this route stays on one line; it is split here only to fit the slide.
-->
