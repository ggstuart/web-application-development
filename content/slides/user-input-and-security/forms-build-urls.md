---
title: A form builds a query string
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 2fr 1fr
---

A [form](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/form) that uses `GET` just builds a URL.

```html
<form method="GET" action="/books">
    <label for="q">Search by title or author</label>
    <input id="q" type="search" name="q">
    <button>search</button>
</form>
```

> Typing *tolkien* and pressing the button opens **/books?q=tolkien**.
>
> The input's `name` becomes the key. The `label` makes the input accessible.

A search reads data, so `GET` is right: the result can be bookmarked and shared.

<!--
Speaker notes:
Forms that change data come in unit 9 with POST. For now, GET forms are just link builders.
-->
