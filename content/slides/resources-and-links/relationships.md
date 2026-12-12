---
title: Relationships
type: slide
classes: [tight-quotes]
---

Data are connected. How we store a connection depends on its shape.

> **One-to-many**: one shelf has one owner, an owner has many shelves. A column such as `ownerId` is enough. (We'll do this in owners.)

> **Many-to-many**: a shelf holds many books, *and* a book can sit on many shelves. Neither table can hold the link.

We need a table that holds nothing but the links.

<!--
Speaker notes:
Students saw relationships in first-year databases; this is a reminder in context.
-->
