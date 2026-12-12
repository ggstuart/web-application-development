---
title: Modules
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 1fr 2fr
---

A [module](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules) is a file that shares only what it chooses to.

> `export` makes a value available to other modules.

```js
// search.js
export function searchBooks(books, query) { … }
```

> `import` brings it in by name, from a relative path.

```js
// main.js
import { searchBooks } from "./search.js";
```

Nothing is exported until another module needs it.

<!--
Speaker notes:
The book search exercise ends by splitting into modules. Same rule as the server code: export on demand.
-->
