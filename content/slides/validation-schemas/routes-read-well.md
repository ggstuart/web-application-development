---
title: Routes that read like rules
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 2fr 1fr
---

Each form's route now says how it is checked.

```js
const validateNewShelf = withValidation(shelfSchema, shelvesController);

app.post("/shelves", validateNewShelf, createShelfController);
```

> `createShelfController` just reads `ctx.validated.title`.
>
> It never sees bad data, so it can't forget to check.

A controller that trusts its middleware is short, and easy to read.

<!--
Speaker notes:
Name the middleware once at the top of main.js; one route per line. The fallbacks are the controllers that draw each form: shelvesController for a new shelf, shelfController for a rename, signupFormController and signinFormController.
-->
