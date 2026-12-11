---
title: A join table
type: slide
classes: [contain, img-52vh]
---

A *join table* has one row for each book on each shelf.

![A many-to-many relationship](images/diagrams/many-to-many.svg)

The database itself refuses bad links, so our code doesn't have to remember to.

<!--
Speaker notes:
Point out PRIMARY KEY (shelfId, bookId): the same book can't be on the same shelf twice. ON DELETE CASCADE will matter when we delete shelves in unit 10.
-->
