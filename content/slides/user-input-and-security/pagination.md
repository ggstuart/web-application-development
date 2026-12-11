---
title: Pagination
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 1fr 2fr
---

A thousand books is too many for one page. We fetch one page at a time.

> `LIMIT` says how many rows; `OFFSET` says how many to skip. `ORDER BY` keeps the pages stable.

```sql
SELECT id, title, author FROM books
ORDER BY title
LIMIT :limit OFFSET :offset
```

> `count(*)` tells us how many books there are, so we know how many pages to link to.

```sql
SELECT count(*) AS count FROM books
```

The database does the work, and sends only the rows we show.

<!--
Speaker notes:
offset = (page - 1) * PAGE_SIZE. Ask why the order must be stable: without it, a book could appear on two pages or none.
-->
