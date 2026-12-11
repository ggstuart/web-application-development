---
title: Joining tables
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 1fr 2fr
---

Queries can combine tables.

> A `JOIN` fetches the books on one shelf.

```sql
SELECT books.* FROM books
JOIN shelfBooks ON shelfBooks.bookId = books.id
WHERE shelfBooks.shelfId = :shelfId
```

> A subquery counts each shelf's books, for the shelf cards.

```sql
SELECT shelves.*,
    (SELECT count(*) FROM shelfBooks
      WHERE shelfId = shelves.id) AS bookCount
FROM shelves
```

Let the database combine and count; that's what it's for.

<!--
Speaker notes:
Simplified queries; the exercise's versions select specific columns and order the results.
-->
