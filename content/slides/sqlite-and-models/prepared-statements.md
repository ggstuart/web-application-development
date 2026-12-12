---
title: Prepared statements
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 3fr 1fr
---

Model functions run SQL through *prepared statements*.

```js
export function getBooks(limit) {
    return db.prepare(`
        SELECT id, title, author, year, thumbnailUrl, coverUrl FROM books
        ORDER BY title
        LIMIT :limit
    `).all({ limit });
}
```

> `:limit` is a **named parameter**. The value is sent separately from the SQL, so it can never change what the SQL means.
>
> The rest of our code calls `getBooks` and never writes SQL.

This habit will protect us when users start typing things in.

<!--
Speaker notes:
Plant the seed for SQL injection in unit 7. Keep SQL inside the models folder only.
-->
