---
title: HTTP forgets
type: slide
classes: [tight-quotes]
---

After the redirect, a brand new request arrives. It knows nothing about the one before.

> HTTP is **stateless**: every request stands on its own.

> That keeps servers simple and lets them handle many users.

> But we want to say *Created shelf "Sci-fi"* on the next page.

The browser needs to carry something from one request to the next.

<!--
Speaker notes:
This is the problem cookies were invented to solve (1994, Netscape).
-->
