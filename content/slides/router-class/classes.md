---
title: A class
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 1fr 2fr
---

Our router is our first [class](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes).

> The **constructor** sets up a new object's **properties**.
>
> **Methods** are functions that belong to the object, and use `this` to reach its properties.

```js
export class Router {
    constructor() {
        this.routes = [];
    }
    register(pathname, handler) {
        const pattern = new URLPattern({ pathname });
        this.routes.push({ pattern, handler });
    }
}
```

> `new` makes an object from the class, and we call its methods.

```js
const app = new Router();
app.register("/books", booksController);
```

One class, one object: that's all the class syntax we need.

<!--
Speaker notes:
Keep OOP minimal: one class, one object. This is all the class syntax students need for the module.
-->
