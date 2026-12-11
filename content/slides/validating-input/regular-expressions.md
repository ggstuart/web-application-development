---
title: Patterns in text
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 1fr 2fr
---

Some rules are about what's *in* the text.

> A [regular expression](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_expressions) describes a pattern.

```js
/\d/.test("hunter2!")           // true: has a digit
/[^A-Za-z0-9\s]/.test("hunter2!") // true: has a symbol
```

Wrap each pattern in a validator with a clear name and message, such as `hasDigit`.

<!--
Speaker notes:
Keep regex light; students only need to read these two.
-->
