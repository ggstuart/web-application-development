---
title: A second table
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 2fr 1fr
---

Shelves need a table of their own.

```sql
CREATE TABLE shelves (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL
);
```

> Our own seed data, in a JSON file, fills it on every reset.
>
> A shelves page lists them. A page for each shelf shows one.

Same steps as the book page: a stub, the data, the markup, the styles.

<!--
Speaker notes:
Simplified: owners come in unit 14. Seed data now live in db/seed.json.
-->
