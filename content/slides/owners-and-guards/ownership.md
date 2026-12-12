---
title: Every shelf has an owner
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 2fr 1fr
---

Ownership is just a column that points at a user.

```sql
CREATE TABLE shelves (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL,
    ownerId INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE
);
```

> `NOT NULL` means every shelf has an owner. The foreign key means the owner exists.
>
> The seed data now belong to our test users.

A one-to-many relationship: one user, many shelves.

<!--
Speaker notes:
Back to the relationships slide from resources-and-links.
-->
