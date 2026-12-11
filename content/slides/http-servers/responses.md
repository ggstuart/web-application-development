---
title: "What's in a response?"
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 2fr 1fr
---

The server answers with a status, some headers and a body.

```plaintext
HTTP/1.1 200 OK
content-type: text/html

<!doctype html>
<html lang="en">…</html>
```

> The **status** says how it went.
> The `content-type` header tells the browser what the body is.
> Without it, HTML may be shown as plain text.

We build each one as a [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response) object.

<!--
Speaker notes:
In the exercise students will see plain text first, then add the content-type header and see the browser render HTML. Emphasise the browser decides how to show the body from content-type, not from the body itself.
-->
