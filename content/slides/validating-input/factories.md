---
title: Factories
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 1fr 2fr
---

`minLength(3)` and `minLength(8)` are the same rule with a different number.

> A **factory** is a function that makes and returns another function.

```js
export function minLength(len) {
    return (name, value) => {
        if (value.length < len) {
            throw new ValidationError(
                `${name} must be at least ${len} characters.`,
            );
        }
    };
}
```

The returned function remembers `len`. We'll use factories again for middleware.

<!--
Speaker notes:
This is a closure; name it if students ask, but the idea is enough. withValidation (next unit) and the guard factories (unit 14) use the same trick.
-->
