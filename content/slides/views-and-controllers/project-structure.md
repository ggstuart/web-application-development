---
title: A place for everything
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 2fr 1fr
---

By the end of the week our server code is spread across small modules.

```plaintext
server/
├── controllers/   one job per request type
├── tools/         helpers such as render
├── views/         functions that return HTML
└── main.js        chooses the controller
```

> Small modules, each with one job, are easier to read, test and change.
>
> Nothing is exported until another module needs it.

The users see exactly the same pages as before.

<!--
Speaker notes:
Point out that the folder names map straight onto MVC. Reinforce: a refactor is finished when nothing has changed for the user.
-->
