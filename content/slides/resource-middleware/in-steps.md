---
title: A feature in three steps
type: slide
classes: [tight-quotes]
---

We build every button the same way.

> **The button**: it posts to a route that doesn't exist yet, and gets our not found page.

> **A stub**: the route exists, and the controller only redirects with a flash, such as *Ignored request to add book 42 to shelf 3*.

> **The real thing**: the controller makes the change, and says what happened.

Every `POST` is answered with a redirect and a flash, even one we ignore.

<!--
Speaker notes:
Same discipline as building a page: a thin slice end to end, then fill in. The stub proves the form, the route and the redirect all work.
-->
