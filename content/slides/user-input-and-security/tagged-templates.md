---
title: Escape by default
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 1fr 2fr
---

Remembering to escape every value, in every view, will fail one day. So we escape by default.

> A [tagged template](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals#tagged_templates) lets a function build the string.

```js
html`<p>You searched for ${q}</p>`
```

> Our `html` tag escapes every value, and marks its own result as safe, so templates can be nested and arrays of cards still work.

```js
html`<main>${books.map((book) => bookCard(book))}</main>`
```

Safe is the default. Unsafe would take extra effort.

<!--
Speaker notes:
Built using reduce over the template strings. The SafeHTML wrapper is the trick that lets html`` inside html`` work. Every view, partial and the layout move to html``.
-->
