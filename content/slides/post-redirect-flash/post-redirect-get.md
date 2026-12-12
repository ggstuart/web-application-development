---
title: Post / Redirect / Get
type: slide
classes: [contain, img-52vh]
---

Answer a successful `POST` with a redirect, not a page.

![Post/Redirect/Get](images/diagrams/post-redirect-get.svg)

[303 See Other](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/303) tells the browser to fetch the `Location` with a `GET`.

<!--
Speaker notes:
This pattern is used by practically every server-rendered site. Our redirect helper sets the location header and status 303.
-->
