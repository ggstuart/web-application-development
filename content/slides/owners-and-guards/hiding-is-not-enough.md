---
title: Hiding a button is not enough
type: slide
classes: [tight-quotes]
---

Other people's shelves are shown read-only, without the buttons. Is that safe?

> No. A form is just HTML: anyone can copy it, change its `action` in the developer tools, and send it.

> The server can't trust that a request came from a button it drew.

> Every route that changes a shelf must check, itself, that you're the owner.

Hiding is for convenience. Checking is for security.

<!--
Speaker notes:
Developer tools aside: the exercise has students forge a form against someone else's shelf before mayUseShelf fixes it.
-->
