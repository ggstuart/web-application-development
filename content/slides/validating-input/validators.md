---
title: Validators
type: slide
classes: [contain, img-52vh]
---

A *validator* is a small function that checks one thing, and throws a `ValidationError` if it fails.

![Validators check one thing each](images/diagrams/validators.svg)

`validateField` runs a list of validators on one value; the first to throw wins.

<!--
Speaker notes:
One job per function again. Validators are easy to test and reuse.
-->
