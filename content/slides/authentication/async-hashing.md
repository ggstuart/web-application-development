---
title: Hashing takes a moment
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 1fr 2fr
---

600,000 rounds takes a noticeable moment, on purpose.

> The Web Crypto functions are `async`, so creating a user is too.

```js
export async function createUser({ username, password }) {
    const hashedPassword = await hashPassword(password);
    // … INSERT the username and hashedPassword
}

const user = await createUser(validated);
```

Forget the `await`, and you store a promise instead of a hash. The seed task must await each user, too.

<!--
Speaker notes:
Matches the exercise: createUser hashes inside the model, so the typed password never reaches the database.
-->
