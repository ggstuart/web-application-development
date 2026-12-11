---
title: Static files
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 1fr 2fr
---

Icons, stylesheets and images don't change from one request to the next. We call them *static files*.

> A **public** folder holds only the files anyone may download.
>
> Our code lives elsewhere, so nobody can download it.

```js
return serveDir(request, {
    fsRoot: "public",
    urlRoot: "assets",
});
```

[serveDir](https://jsr.io/@std/http/doc/file-server/~/serveDir) from the Deno standard library maps **/assets/…** to files in **public/**.

<!--
Speaker notes:
Explain why we don't serve the project folder: the code and later the database would be downloadable. Mention deno add and deno.lock briefly: the lock file records exactly which version we installed.
-->
