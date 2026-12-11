---
title: A schema for a whole form
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 1fr 2fr
---

A sign up form has two fields. Checking them one at a time, stopping at the first problem, is frustrating.

> A **schema** describes the whole form as data: each field, its display name and its validators.

```js
export const userSchema = {
    username: {
        displayName: "Username",
        validators: [required, minLength(3), maxLength(50)],
    },
    password: {
        displayName: "Password",
        validators: [required, minLength(8), hasDigit, hasSymbol],
    },
};
```

`validateSchema` checks every field, and throws one `SchemaValidationError` holding every message.

<!--
Speaker notes:
Describing rules as data (declarative) rather than as if statements (imperative) makes them easy to read and reuse. Loop with Object.entries.
-->
