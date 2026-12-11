---
title: A form that posts
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 2fr 1fr
---

A form with `method="POST"` sends its fields in the request *body*, not the URL.

```html
<form method="POST" action="/shelves">
    <label for="title">Title</label>
    <input id="title" name="title">
    <button>Create shelf</button>
</form>
```

> On the server, [request.formData()](https://developer.mozilla.org/en-US/docs/Web/API/Request/formData) reads the body.
>
> It's `async`: the body may still be arriving.

The new title is untrusted input, just like a search.

<!--
Speaker notes:
Validation of the title comes in unit 11; for now any title is accepted, and that's a visible weakness students will find.
-->
