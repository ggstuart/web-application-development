---
title: Only your shelves
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 2fr 1fr
---

*My shelves* should show only your shelves.

```sql
SELECT id, title, ownerId FROM shelves WHERE ownerId=:ownerId
```

> Filter in the database, not in a loop afterwards.
>
> Rows that are never fetched can never be shown by mistake.

The same goes for the shelves offered on a book's page.

<!--
Speaker notes:
Simplified from getShelvesByOwnerId, which also counts the books on each shelf.
-->
