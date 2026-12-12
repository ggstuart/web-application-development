---
title: Buttons that change things
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 2fr 1fr
---

Adding a book to a shelf needs no typing. It's a form with nothing but a button.

```html
<form method="POST" action="/shelves/3/books/42/add">
    <button>add to 'classics'</button>
</form>
```

> The address says which shelf and which book.
>
> It must be a `POST`, not a link: following a link must never change anything.

Our `postButton` partial makes these forms for us.

<!--
Speaker notes:
Links are GET; a crawler or prefetcher following an 'add' link would change data. Buttons in forms are also accessible by default.
-->
