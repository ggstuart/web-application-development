---
title: Everything in one query
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 2fr 1fr
---

Each shelf card now shows its owner's name. One query can bring both.

```sql
SELECT shelves.id, title, ownerId, username,
    (SELECT count(*) FROM shelfBooks
      WHERE shelfId = shelves.id) AS bookCount
FROM shelves JOIN users ON users.id = shelves.ownerId
```

> One query for the page, not one for each card.
>
> A profile reuses the same query as My shelves, already filtered in SQL.

Ask the database for the shape of data the view needs.

<!--
Speaker notes:
Matches getShelves in the exercise. Both tables have an id column, so shelves.id says which one we mean.
-->
