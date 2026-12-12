---
title: A database you can rebuild
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 1fr 2fr
---

Our database is built by code, not by hand.

> A **create** task makes the tables.
>
> A **seed** task fills them with starting data from the JSON file.

```plaintext
deno task db:create
deno task db:seed
deno task db:reset
```

The database file isn't in git: anyone can rebuild it, and you can start again whenever you break it.

<!--
Speaker notes:
db:reset runs db:create and then db:seed, so the whole reset is safe to repeat. Explain -A (all permissions) briefly: the SQLite package needs to load a native library and read files. Encourage students to reset freely.
-->
