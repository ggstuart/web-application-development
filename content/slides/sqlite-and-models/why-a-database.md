---
title: Why a database?
type: slide
classes: [tight-quotes]
---

Our first model reads every book from a JSON file, then throws most of them away.

> A **database** stores data so it lasts (*persistence*), and lets us ask for exactly the rows we need.

> It can sort, filter and count for us, and copes with many requests at once.

> It keeps the data consistent with rules, such as *every book has a title*.

We will use [SQLite](https://www.sqlite.org/), a whole database in a single file.

<!--
Speaker notes:
Students know some SQL from year one. Emphasise the 'why': files are fine for tiny data, databases for everything else. SQLite is in every phone and browser.
-->
