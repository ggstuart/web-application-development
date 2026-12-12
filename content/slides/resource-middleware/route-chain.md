---
title: A chain of handlers
type: slide
classes: [contain, img-52vh]
---

A route can run a chain of handlers, ending with its controller.

![A chain of handlers for one route](images/diagrams/route-chain.svg)

`withShelf` and `withBook` are *route middleware*: they run only on the routes that list them.

<!--
Speaker notes:
Same chain function as the app-wide middleware from the router unit; the router now chains the route's handlers too.
-->
