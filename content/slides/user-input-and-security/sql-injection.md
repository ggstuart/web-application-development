---
title: SQL injection
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 1fr 2fr
---

What if we glued the search straight into our SQL?

> Never do this: the user's text becomes part of the query.

```js
db.prepare(`SELECT * FROM books WHERE title LIKE '%${q}%'`);
// q = "' OR 1=1; --"  … now it's their SQL, not ours
```

> A **parameter** sends the value separately. It can never change what the SQL means.

```js
db.prepare(`SELECT * FROM books
    WHERE title LIKE :pattern OR author LIKE :pattern`)
    .all({ pattern: `%${q}%` });
```

The prepared statements from the database unit already protect us. Keep it that way.

<!--
Speaker notes:
Don't demo a destructive injection on the students' machines; describe it. Link: OWASP SQL injection. LIKE with % wildcards built in JavaScript, passed as a parameter.
-->
