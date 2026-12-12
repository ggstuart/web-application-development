---
title: Private by default
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 2fr 1fr
---

A new column needs a value for every row, including the ones that already exist.

```sql
isPublic INTEGER NOT NULL DEFAULT 0
```

> New profiles and new shelves start **private**.
>
> Sharing is something the user chooses to do, never something that happens to them.

When you must pick a default, pick the one that can't hurt anyone.

<!--
Speaker notes:
SQLite stores booleans as integers; 0 is false.
-->
