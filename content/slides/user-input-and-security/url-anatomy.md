---
title: The query string
type: slide
classes: [contain, img-52vh]
---

A URL can carry extra values in its *query string*, after the `?`.

![The parts of a URL](images/diagrams/url-anatomy.svg)

[URLSearchParams](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams) reads them for us, and always gives back strings.

<!--
Speaker notes:
Emphasise that the user can edit the URL freely: try ?page=banana, ?page=-1, ?page=99999 in front of the class.
-->
