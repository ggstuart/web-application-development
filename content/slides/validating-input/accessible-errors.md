---
title: Errors everyone can find
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 2fr 1fr
---

An error message only helps if the user can find it.

```html
<input id="title" name="title" value="Hi"
              aria-describedby="title-error" aria-invalid="true">
<span id="title-error">Title must be at least 3 characters.</span>
```

> [aria-describedby](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-describedby) links the message to its input, so a screen reader reads it when the input has focus.
>
> The value the user typed stays in the box.

Style the error clearly, but never rely on colour alone.

<!--
Speaker notes:
Matches the exercise: aria-invalid is true only when there's a message.
-->
