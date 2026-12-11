---
title: Never send the password back
type: slide
classes: [tight-quotes]
---

When the sign up form is rejected, we keep what the user typed, with one exception.

> The **username** goes back into the form.

> The **password** never does. It would sit in the page's HTML, in the browser's history and maybe in a cache.

> `autocomplete` hints such as `new-password` help password managers do their job.

Next unit: the same rules for every form, in one place.

<!--
Speaker notes:
Mention autocomplete=username / new-password from the exercise.
-->
