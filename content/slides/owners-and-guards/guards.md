---
title: Guards
type: slide
classes: [contain, img-52vh]
---

A *guard* is a middleware that decides whether the rest of the route runs.

![A guard decides whether a route continues](images/diagrams/guard.svg)

A guard that doesn't call `next` ends the route there. We planted this idea back in the router unit.

<!--
Speaker notes:
Start from the inline check in one controller, as the exercise does, then lift it into a guard.
-->
