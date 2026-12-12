---
title: Deleting
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 1fr 2fr
---

Deleting a shelf removes a row, and everything that pointed at it.

> `RETURNING` hands back the row we deleted, so the flash can still name it.
>
> The join table's foreign keys say `ON DELETE CASCADE`: the shelf's links to its books go too. The books themselves stay.

```sql
DELETE FROM shelves WHERE id=:id RETURNING id, title
```

Let the database keep the data consistent.

<!--
Speaker notes:
Ask: what would happen without the cascade? Orphaned rows in shelfBooks pointing at nothing.
-->
