---
title: "One page, many requests"
type: slide
classes: [contain, img-52vh]
---

A browser reads the HTML it is sent, and asks for everything the page links to.

![One page leads to several requests](images/diagrams/page-requests.svg)

Our server must answer every one of these requests, not just the page.

<!--
Speaker notes:
Ask students to predict how many requests a page with one stylesheet and one icon makes. Early in the exercises the browser asks for /favicon.ico by itself and gets the home page back; once the page links /assets/icon.svg, it asks for that icon instead. In the exercise they'll log every request and see it.
-->
