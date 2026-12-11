---
title: Never trust an upload
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 1fr 2fr
---

An upload is untrusted input, like any other.

> It could be huge, or not a picture at all. So it gets a schema too.

```js
export const avatarSchema = {
    avatar: {
        displayName: "Avatar",
        validators: [
            isFile,
            isType(AVATAR_TYPES),
            maxSize(MAX_AVATAR_SIZE),
        ],
    },
};
```

And the old file is deleted when a new one arrives, so files don't pile up.

<!--
Speaker notes:
The browser's accept attribute helps users pick the right file, but like all browser checks it isn't security.
-->
