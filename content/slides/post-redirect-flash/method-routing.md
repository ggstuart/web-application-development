---
title: Routes need a method
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 1fr 2fr
---

**/shelves** now means two things: `GET` shows the shelves, `POST` creates one.

> Routes match the method as well as the path, and each controller does one job.

```js
app.get("/shelves", shelvesController);
app.post("/shelves", createShelfController);
```

A `GET` to a `POST`-only route is simply not found.

<!--
Speaker notes:
get and post are small shortcuts for register(method, ...). One route per line keeps main.js readable.
-->
