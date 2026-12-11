---
title: Validation middleware
type: slide
classes: [contain, img-52vh]
---

`withValidation` is a factory: give it a schema and a fallback, and it makes a middleware.

![Validation middleware](images/diagrams/validation-flow.svg)

If the form passes, the controller runs. If not, the fallback shows the form again.

<!--
Speaker notes:
Same factory idea as minLength(3) last week, but the thing made is a middleware.
-->
