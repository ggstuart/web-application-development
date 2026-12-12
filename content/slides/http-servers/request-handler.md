---
title: A request handler
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 1fr 2fr
---

A web server in Deno is a function that takes a request and returns a response.

> The handler is ours: it decides what to send back.

```js
export function server(request) {
    const headers = new Headers({ "content-type": "text/html" });
    return new Response("<h1>hello world</h1>", { headers });
}
```

> [Deno.serve](https://docs.deno.com/api/deno/~/Deno.serve) does the networking and calls our handler for every request.

```js
import { server } from "../server/main.js";
Deno.serve(server);
```

Deno only lets our code use the network when we give it permission.

<!--
Speaker notes:
This is the key idea of the whole module: everything we build is a function from request to response. Deno.serve handles the sockets. Mention the --allow-net permission and the serve and dev tasks students will set up.
-->
