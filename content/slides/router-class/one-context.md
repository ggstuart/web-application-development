---
title: One context everywhere
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 2fr 1fr
---

Our controllers, views and layout each took different arguments. Now they all take one: `ctx`.

```js
const ctx = { request, url, data: {} };
```

> Each controller puts what the page needs on `ctx.data`.
>
> `render(view, ctx)` passes the same object on to the view and the layout.

Anything we add to `ctx` later, every part can already see.

<!--
Speaker notes:
The exercise includes a detour where pages break while the change is half done; reassure students that's expected.
-->
