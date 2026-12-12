---
title: Middleware
type: slide
classes: [contain, img-52vh]
---

*Middleware* is code that runs for every request, before and after the route's controller.

![Middleware wraps every route](images/diagrams/middleware-chain.svg)

Logging and error handling are needed everywhere, so they belong here, not in each controller.

<!--
Speaker notes:
The onion picture: the request goes in through each layer, the response comes back out through each layer. Each layer can act before and after.
-->
