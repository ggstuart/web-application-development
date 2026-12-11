---
title: Errors that carry data
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 1fr 2fr
---

A `SchemaValidationError` needs to carry more than a message.

> A constructor stores the errors for each field, and the values that were sent.

```js
export class SchemaValidationError extends Error {
    constructor(errors, values) {
        super("validation failed");
        this.errors = errors;
        this.values = values;
    }
}
```

The controller catches it, and has everything it needs to show the form again.

<!--
Speaker notes:
The exercise first gives the constructor just the errors; the values arrive when the username is kept. The slide shows the finished class.
-->
