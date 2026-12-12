---
title: Already taken
type: slide
classes: [tight-quotes]
---

Two people can't share a username.

> A validator checks first, so the user gets a helpful `400` and a message under the field.

> The database's `UNIQUE` constraint stays as the last line of defence, in case two sign ups race each other.

Check in the code for a good message. Enforce in the database for a guarantee.

<!--
Speaker notes:
The exercise challenge explores what happens without the validator: a 500 from the constraint.
-->
