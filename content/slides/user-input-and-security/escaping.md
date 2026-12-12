---
title: Escaping
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 2fr 1fr
---

*Escaping* replaces the characters that HTML treats as special.

```plaintext
<   becomes   &lt;
>   becomes   &gt;
&   becomes   &amp;
"   becomes   &quot;
'   becomes   &#39;
```

> The browser shows the characters, but never treats them as markup.
>
> Quotes matter too: a search with a `"` in it could escape from an attribute such as `value="…"`.

[escape](https://jsr.io/@std/html/doc/~/escape) from the Deno standard library does this for us.

<!--
Speaker notes:
The search exercise ends with 'something to fix': a quote in the search breaks the value attribute. That's the bridge into the escaping exercise.
-->
