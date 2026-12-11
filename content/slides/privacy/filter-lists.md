---
title: Lists that never leak
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 2fr 1fr
---

The home page lists shelves. It must never list a private one.

```sql
SELECT … FROM shelves
WHERE shelves.isPublic = 1
ORDER BY shelves.title
```

> Filtering in SQL means the private rows are never even fetched.
>
> Splitting My shelves into public and private is presentation, not permission: they're all yours.

A list that can't contain a secret can't leak one.
