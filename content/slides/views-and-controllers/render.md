---
title: A render helper
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 1fr 2fr
---

Every HTML response needs the same steps: run the view, wrap it in the layout, set the headers, choose a status.

> One function, `render`, does it for every page.
>
> An **options object** means each controller only says what's different, such as a `404` status or a title.

```js
export function render(view, { status, title } = {}) {
    const headers = new Headers({ "content-type": "text/html" });
    return new Response(layout(view(), { title }), { headers, status });
}
```

When we change how responses are built, we change one function.

<!--
Speaker notes:
This matches the exercise's render part-way through: the view is passed in, and status and title come from a destructured options object. Later (unit 6) render takes ctx instead.
-->
