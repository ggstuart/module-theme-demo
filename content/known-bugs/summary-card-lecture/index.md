---
title: "(l) The same on a lecture card"
type: lecture
weight: 13
author: Known bugs
slides:
  - /slides/known-bugs/summary-card.md
---

A lecture whose first paragraph links to [the cheat sheet](writing/cheat-sheet/), so its card on the [Known bugs](known-bugs/) page shows the problem for lecture cards too.

<!--more-->

Lecture cards use `layouts/lecture/summary.html`, which also wraps the summary in an extra `<p>`, although the summary is already a paragraph.
