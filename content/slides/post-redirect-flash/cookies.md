---
title: Cookies
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 2fr 1fr
---

A [cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies) is a small named value that the browser stores and sends back.

```plaintext
set-cookie: flash=Shelf%20'Sci-fi'%20created; HttpOnly; Path=/

cookie: flash=Shelf%20'Sci-fi'%20created
```

> The server sets it with a response header. The browser sends it with every later request to the same site.
>
> `HttpOnly` hides it from JavaScript in the page, which makes it harder to steal.

Deno's standard library has [setCookie, getCookies and deleteCookie](https://jsr.io/@std/http/doc/cookie/~).

<!--
Speaker notes:
Cookies are visible and editable by the user in devtools (Application panel). Keep that in mind: we come back to it hard in authentication.
-->
