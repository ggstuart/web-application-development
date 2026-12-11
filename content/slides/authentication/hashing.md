---
title: Hashing
type: slide
classes: [contain, img-52vh]
---

A *hash* turns a password into a fixed string that can't be turned back.

![Hashing and checking a password](images/diagrams/password-hashing.svg)

We use [PBKDF2](https://developer.mozilla.org/en-US/docs/Web/API/SubtleCrypto/deriveBits#pbkdf2) from the [Web Crypto API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Crypto_API), built into Deno.

<!--
Speaker notes:
Salt: two users with the same password get different hashes, so one cracked hash doesn't reveal the other, and precomputed tables don't work. Many rounds: slow for an attacker trying billions of guesses, barely noticeable for one sign in.
-->
