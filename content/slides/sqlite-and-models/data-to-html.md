---
title: From data to HTML
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 2fr 1fr
---

A view turns an array of data into HTML.

```js
function bookCard(book) {
    return `
        <li class="card">
            <h2>${book.title}</h2>
            <p>${book.author}</p>
        </li>
    `;
}

return `<ul class="grid">${books.map(bookCard).join("")}</ul>`;
```

> [map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map) makes one card per book, [join](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/join) makes one string.
>
> [CSS grid](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout) lays out the cards, and a grid inside each card lays out the cover and text.

The controller passes the books from the model to the view, through `render`.

<!--
Speaker notes:
Nothing here is escaped yet; that's deliberate, and unit 7 deals with it. Don't mention it unless asked.
-->
