---
title: Files over HTTP
type: slide
classes: [tight-quotes]
---

A picture is just bytes, with a `content-type` that says what they are.

> Our static files came from the **public** folder. Avatars belong to users, and change.

> We store them in the database, in a `files` table: the name, the bytes and the type.

> A route reads them back and answers with a `Response` holding the bytes.

An `<img>` element doesn't care where its picture comes from, only that the address answers with an image.

<!--
Speaker notes:
Trade-off discussion: files in the database are simple to back up and delete with the user; big apps often use object storage instead. Either is a valid answer.
-->
