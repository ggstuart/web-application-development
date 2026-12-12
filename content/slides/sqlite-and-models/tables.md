---
title: "Tables, rows and columns"
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 2fr 1fr
---

A table is like a spreadsheet with strict rules.

```sql
CREATE TABLE books (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL,
    author TEXT NOT NULL,
    year INTEGER,
    thumbnailUrl TEXT,
    coverUrl TEXT
);
```

> Each **column** has a name and a type.
> Each **row** is one book.
> The **primary key** gives each row a unique id.

Rules like `NOT NULL` are checked by the database, every time.

<!--
Speaker notes:
This is the table from the exercise. Point out year and coverUrl can be NULL: some data are missing, which comes back at the end of the exercise.
-->
