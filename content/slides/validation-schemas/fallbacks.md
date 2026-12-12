---
title: Fallback controllers
type: slide
classes: [tight-quotes]
---

Where does a rejected form go? Back to the page that drew it.

> The fallback is usually the controller that shows the form, such as the shelves page.

> It finds `ctx.data.errors`, `ctx.data.values` and `ctx.status = 400` already set.

> So one view draws the empty form, the filled-in form and the form with errors.

No new pages, and no special cases in the view.
