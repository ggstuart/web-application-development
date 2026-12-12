---
title: Routing
type: slide
classes: [contain, img-52vh]
---

*Routing* means choosing which code handles a request. A router keeps the routes as a list.

![A router chooses a controller](images/diagrams/router-dispatch.svg)

Adding a page becomes one line, and nothing else changes.

<!--
Speaker notes:
Point out the order: first match wins. Every server framework has a router like this; ours is about 40 lines and students write it.
-->
