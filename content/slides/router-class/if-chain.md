---
title: A growing if chain
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 2fr 1fr
---

Our request handler chooses a controller with a chain of `if` statements.

```js
if (url.pathname.startsWith("/assets/")) {
    return staticController(ctx);
}
if (url.pathname === "/") {
    return homeController(ctx);
}
if (url.pathname === "/books") {
    return booksController(ctx);
}
return notFoundController(ctx);
```

> Every page adds another line of logic, and the order matters.
>
> Paths with parts that change, like **/books/42**, would make it much worse.

This week we pay off that debt, and two more.

<!--
Speaker notes:
Name the three debts for the week: the if chain, controllers and views taking different arguments, and the logging placeholder.
-->
