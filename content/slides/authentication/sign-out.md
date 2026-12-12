---
title: Signing out
type: slide
classes: [tight-quotes]
---

Signing out changes something, so it's a `POST`, from a button.

> The session row is deleted from the database, so the old id is useless.

> The cookie is deleted from the browser.

> And a new user is signed in as soon as they sign up, with a new session.

A session that's gone can't be stolen.

<!--
Speaker notes:
Why not a link? Same reason as the add/remove buttons: GET must never change anything.
-->
