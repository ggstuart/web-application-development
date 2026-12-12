---
title: Cross-site scripting
type: slide
classes: [contain, img-52vh]
---

Our page shows the search back to the user. What if the search *is* HTML?

![Escaping stops user input becoming HTML](images/diagrams/xss-escaping.svg)

This is [cross-site scripting (XSS)](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/XSS), one of the most common attacks on the web.

<!--
Speaker notes:
Demo live: search for <strong>Hobbit</strong>, then <h1>, then a script that changes the page. Explain reflected XSS: the attack lives in a link, so the attacker only needs someone to click it. Never use a real cookie-stealing payload in class.
-->
