---
title: The refresh problem
type: slide
classes: [tight-quotes]
---

Our first version answers the `POST` with a page. Then someone presses refresh.

> The browser asks: *resend the form?*

> Say yes, and the same `POST` goes again: a second, duplicate shelf.

> The back button and bookmarks have the same problem.

The page after a change should be fetched with a `GET`.

<!--
Speaker notes:
Demonstrate it live, with the duplicate shelves appearing. Then fix it.
-->
