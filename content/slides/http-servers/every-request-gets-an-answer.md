---
title: Every request gets an answer
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 1fr 2fr
---

A server must answer every request, even ones it doesn't recognise.

> If our handler reaches its end without returning, there is no response, and Deno answers `500 Internal Server Error` for us.
>
> A **fallback** at the end answers anything we don't recognise with `404 Not Found`.

```js
if (url.pathname === "/") {
    return new Response(homePage, { headers });
}
return new Response("Not found", { status: 404 });
```

A 500 means *we* have a bug. A 404 means the page isn't there.

<!--
Speaker notes:
This is the 'missing pages' exercise: students first see every path answered with the home page, then a 500 when they add an if without a fallback, then fix it with a 404.
-->
