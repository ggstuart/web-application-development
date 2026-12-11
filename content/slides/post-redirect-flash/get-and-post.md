---
title: GET and POST
type: slide
classes: [gap]
---

HTML forms can use two [request methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods), and they mean different things.

> [GET](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods/GET) means *give me*. It is [safe](https://developer.mozilla.org/en-US/docs/Glossary/Safe/HTTP): it never changes anything. It is [idempotent](https://developer.mozilla.org/en-US/docs/Glossary/Idempotent): sending it twice is the same as once.
>
> [POST](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods/POST) means *here is some data, do something with it*. It's neither safe nor idempotent: two posts can make two shelves.

Browsers, caches and search engines all rely on this difference.

<!--
Speaker notes:
A crawler following GET links must never delete anything. That's why changes must be POST.
-->
