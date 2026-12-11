---
title: Order matters
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 2fr 1fr
---

The rename route has a `with` middleware *and* validation. Which goes first?

```js
app.post("/shelves/:shelfId/edit",
    withShelf, validateEditShelf, editShelfController);
```

> `withShelf` first: a missing shelf is a `404` before the form is even read.
>
> Validation first: a rejected title calls the fallback before any shelf is loaded, and the page crashes with a `500`.

Each handler can only rely on what the handlers before it have done.

<!--
Speaker notes:
From the exercise challenge. Students forge the form's action in the developer tools to /shelves/99/edit to see the difference. In server/main.js this route stays on one line; it is split here only to fit the slide.
-->
