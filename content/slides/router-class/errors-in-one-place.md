---
title: Errors in one place
type: slide
classes: [tight-quotes]
---

A second middleware, `withErrors`, catches every error from the rest of the chain.

> A `NotFoundError` becomes the not found page, with a `404`.

> Anything else is unexpected: a server error page with a `500`, and the original error kept as its [cause](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error/cause) for the log.

> The visitor never sees our code's error messages.

Controllers can now just throw, and trust that someone will answer properly.

<!--
Speaker notes:
Security point: never show stack traces to users. Logging point: withLogs prints ctx.error so we still see what happened.
-->
