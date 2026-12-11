---
title: When to extract
type: slide
classes: [tight-quotes]
---

Something drawn many times deserves a name. Where it lives depends on who uses it.

> A **function in the view**, such as `shelfCard`, when only one page draws it.

> A **partial**, such as `cardGrid`, when two views need it.

> Extract in two steps: move it and check nothing changed, *then* use it somewhere new.

Don't share code until something actually needs it.

<!--
Speaker notes:
The module's rule: helpers and partials arrive on their second use. bookCard becomes a partial in the third exercise when shelves need it.
-->
