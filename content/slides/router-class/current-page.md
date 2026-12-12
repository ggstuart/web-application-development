---
title: "Using the context: the current page"
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 2fr 1fr
---

With `ctx` in the layout, the nav can tell which page we're on.

```html
<a href="/books" aria-current="page">books</a>
```

> [aria-current](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-current) tells screen readers which link is the current page.
>
> Our CSS styles the same attribute, so everyone gets the same information.

One attribute, used for meaning *and* for style.

<!--
Speaker notes:
Accessibility as a design habit: style semantic attributes rather than adding extra classes.
-->
