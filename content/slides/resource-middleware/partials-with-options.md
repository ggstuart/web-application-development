---
title: Partials and optional arguments
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 1fr 2fr
---

Every button needs the same small form, so the form becomes a partial, `postButton(action, label)`.

> The remove buttons sit in each book's card, so `bookCard` gains an optional second argument, `footer`.

```js
export function bookCard(book, footer = "") {
    …
}
```

A [default parameter](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Default_parameters) means a call with just the book works exactly as before.
But `map` also passes each book's index, so the views now call `books.map((book) => bookCard(book))`.

<!--
Speaker notes:
From the exercise: postButton is extracted when the remove buttons need the same form as the add buttons; bookCard's footer defaults to an empty string. Show what books.map(bookCard) would do now: the index lands in the footer, so every card after the first shows a number.
-->
