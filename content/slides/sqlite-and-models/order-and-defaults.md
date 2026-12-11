---
title: Order and missing data
type: slide
classes: [tight-quotes]
---

Two lessons from real data.

> Without `ORDER BY`, a database may return rows in any order it likes. Always choose an order.

> Real data has gaps: some books have no cover or no year. The view needs a sensible default, such as a default cover image.

Look at your data, not just your code.

<!--
Speaker notes:
Sorting by title brings coverless books onto page one, which is why the default cover arrives straight after ORDER BY.
-->
