---
title: A flash message
type: slide
classes: [contain, img-52vh]
---

A *flash message* is shown once, on the page after a redirect.

![A flash message in a cookie](images/diagrams/flash-cookie.svg)

The controller just sets `ctx.flash`; `redirect` and `render` do the rest.

<!--
Speaker notes:
To share one Headers object between everything that handles a request, ctx.headers arrives first in the exercise.
-->
