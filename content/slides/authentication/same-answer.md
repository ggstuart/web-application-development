---
title: "Don't give clues"
type: slide
classes: [tight-quotes]
---

Sign in can fail in two ways: no such user, or the wrong password.

> Both get the same [401 Unauthorized](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/401) and the same message.

> Otherwise an attacker could use our sign in page to find out which usernames exist.

> Comparing hashes uses a timing-safe comparison, so even the time taken gives nothing away.

Be helpful to users, but don't help attackers.
