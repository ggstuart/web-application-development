---
title: Cookie settings
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 2fr 1fr
---

The session cookie is worth stealing, so we set it carefully.

```plaintext
set-cookie: sessionId=9f2c…e1; Path=/; HttpOnly;
            SameSite=Lax; Max-Age=86400
```

> **HttpOnly**: scripts in the page can't read it.
>
> **SameSite=Lax**: other sites can't make the browser send it with their forms.
>
> **Max-Age**: it expires, and so does the session on the server.

See MDN's [Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie) for every option.

<!--
Speaker notes:
SameSite=Lax is the main defence against cross-site request forgery for our POST forms. Expiry is stored as an ISO string in the sessions table.
-->
