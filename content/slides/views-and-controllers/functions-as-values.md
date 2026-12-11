---
title: Functions are values
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 1fr 2fr
---

In JavaScript a function is a value, like a number or a string.

> We can pass a function to another function, without calling it.
>
> Passing the view lets `render` call it at the right moment, with the right arguments.

```js
render(homeView);    // pass the view
render(homeView());  // call it first: not the same!
```

We used the same idea with `map` in the JavaScript unit.

<!--
Speaker notes:
A common stumbling block. Contrast homeView with homeView(). Link back to books.map(formatBook) from unit 2.
-->
