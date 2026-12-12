---
title: "What's in a request?"
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 2fr 1fr
---

A request is just text, sent over the network.

```plaintext
GET /books?page=2 HTTP/1.1
Host: localhost:8000
Accept: text/html
User-Agent: Mozilla/5.0 …
```

> The **method** says what we want to do: `GET` means *give me*.
> The **path** says which thing we want.
> **Headers** add details, such as what kinds of answer the browser accepts.

Deno gives our code each request as a [Request](https://developer.mozilla.org/en-US/docs/Web/API/Request) object.

<!--
Speaker notes:
Show the raw text so students see there's no magic. Point out the method and path on the first line. We'll meet POST and bodies much later. Request is a standard web API, the same one browsers use with fetch.
-->
