---
title: Status codes
type: slide
classes: [tight-quotes]
---

The first digit of a [status code](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) tells you the kind of answer.

> **2xx** it worked: `200 OK`

> **3xx** look somewhere else (we'll use these with forms)

> **4xx** the request was the problem: `404 Not Found`

> **5xx** the server was the problem: `500 Internal Server Error`

Choosing the right status matters to browsers, search engines and to us, when we read our logs.

<!--
Speaker notes:
Keep it light; students only need 200, 404 and 500 this week. Mention that we'll meet 303, 400, 401 and 403 later in the module.
-->
