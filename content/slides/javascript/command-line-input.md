---
title: Input from the command line
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 1fr 2fr
---

A terminal programme can take input in two ways.

> [Deno.args](https://docs.deno.com/api/deno/~/Deno.args) holds the words typed after the script's name.

```js
// deno run main.js tolkien
const query = Deno.args[0];
```

> [prompt](https://docs.deno.com/api/web/~/prompt) asks a question and waits for an answer.

```js
const query = prompt("Search for:");
```

Either way, the input is a string, or it might be missing altogether.

<!--
Speaker notes:
Both appear in the book search exercise. Foreshadows untrusted input in unit 7.
-->
