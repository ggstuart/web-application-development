---
title: Strings into numbers
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 1fr 2fr
---

`"2"` is not `2`. We convert the value, then check it.

> A missing page parameter means page 1. Anything else must be a whole number.
>
> `Number("banana")` is `NaN`, which is not a whole number, so it's turned away too.

```js
const pageParam = url.searchParams.get("page");
const page = pageParam === null ? 1 : Number(pageParam);
if (!Number.isSafeInteger(page) || page < 1) {
    throw new NotFoundError(`Page ${pageParam} not found`);
}
```

Never assume the value is what your page links would have sent.

<!--
Speaker notes:
Try ?page=banana, ?page=1.5, ?page=0 and ?page=9999 live. Every bad page becomes a NotFoundError, answered in one place by withErrors. Too-large pages are checked once we know the page count.
-->
