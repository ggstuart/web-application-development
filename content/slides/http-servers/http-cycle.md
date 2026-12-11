---
title: The request/response cycle
type: slide
classes: [contain, img-52vh]
---

[HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview) is the language browsers and servers use: one request, one response.

![The HTTP request and response cycle](images/diagrams/http-cycle.svg)

Every page, image and stylesheet you see arrived this way.

<!--
Speaker notes:
Walk through the diagram left to right. Point out that the response doesn't happen unless there was a request: the server never starts the conversation. Each request is independent; the server doesn't remember the last one (we'll come back to that with cookies).
-->
