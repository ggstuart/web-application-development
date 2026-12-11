---
title: Validation in every controller
type: slide
classes: [tight-quotes]
---

Our controllers that accept forms all do the same dance.

> Read the form data. Check it. Catch the error. Show the form again with a `400`.

> Only *then* do their real job.

We solved this kind of repetition before, with `withShelf`. Validation can be middleware too.

<!--
Speaker notes:
Recap unit 10's route middleware: load the thing before the controller. Now: check the form before the controller.
-->
