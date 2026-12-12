---
title: "Don't give clues"
type: slide
classes: [tight-quotes]
---

Sign in can fail in two ways: no such user, or the wrong password.

> Both get the same [401 Unauthorized](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/401) and the same message.

> Otherwise an attacker could use our sign in page to find out which usernames exist.

> Comparing hashes uses a timing-safe comparison, so its timing can't give the hash away.

Be helpful to users, but don't help attackers.

<!--
Speaker notes:
timingSafeEqual only protects the comparison. An unknown username skips the hashing, so it is answered sooner than a wrong password; a real app might hash anyway to hide that.
-->
