---
title: Route parameters
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 1fr 2fr
---

One route can match every book.

> A named part of a pattern, such as `:bookId`, matches any value in that position.

```js
app.register("/books/:bookId", bookController);
```

> The router reads the match and puts the named parts on `ctx.params`.

```js
ctx.params = route.pattern.exec(url).pathname.groups;
// { bookId: "42" }
```

Like the query string, `bookId` comes from the user and is a string.

<!--
Speaker notes:
URLPattern from unit 6 already supports named groups, so the router change is small.
-->
