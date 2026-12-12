---
title: Never store a password
type: slide
classes: [tight-quotes]
---

Databases get stolen. It happens to large companies every year.

> If we store passwords as they were typed, every account is exposed, *and* every other site where people reused that password.

> Even we, the developers, should never be able to read a user's password.

So we don't store the password at all. We store something we can check it against.

<!--
Speaker notes:
haveibeenpwned.com is a good illustration of the scale.
-->
