---
title: "The browser can't protect us"
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 2fr 1fr
---

HTML can check a form before it's sent.

```html
<input name="title" required minlength="3" maxlength="25">
```

> That's good for users: instant feedback.
>
> But it's not security. Anyone can remove the attributes in the developer tools, or send a request without a browser at all.

Browser checks are a convenience. Server checks are the rules.

<!--
Speaker notes:
Developer tools aside: show deleting the required attribute in the Elements panel and submitting.
-->
