---
title: Repeated HTML
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 2fr 1fr
---

Every page needs the same document around its own content.

```html
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <title>Home</title>
    <link rel="stylesheet" href="/assets/styles.css">
</head>
<body>
    <h1>Home</h1> <!-- only this part changes -->
</body>
</html>
```

> Copying it into every page means every fix has to be made everywhere.
> Miss one, and that page looks like a different site.

Our plain-text 404 page already looks like a different site.

<!--
Speaker notes:
The exercise starts by turning the plain-text 404 into an HTML page, which makes the repetition obvious.
-->
