---
title: Messages everyone gets
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 2fr 1fr
---

A message that appears is easy to miss if you can't see it.

```html
<p id="flash" role="status" tabindex="0">
    Shelf 'Sci-fi' created
</p>
```

> [role="status"](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Roles/status_role) asks screen readers to announce it, and [tabindex="0"](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/tabindex) lets keyboard users reach it.
>
> Our animation slides it away, unless the visitor [prefers reduced motion](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion).

Accessibility is part of the feature, not an extra.

<!--
Speaker notes:
Matches the exercise's flash markup. Demonstrate with a screen reader if you can (VoiceOver or NVDA).
-->
