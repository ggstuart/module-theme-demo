---
title: "(l) Links in a page's summary end up inside its card's link"
type: exercise
weight: 12
---

The first paragraph of this page links to [the cheat sheet](writing/cheat-sheet/) and mentions **bold** text. Look at its card under *In this unit* on the [Known bugs](known-bugs/) page.

<!--more-->

## Live example

The first paragraph above (before the `<!--more-->` line) is this page's summary, and the theme shows it on the card for this page.
The whole card is itself a link to this page, so a link in the summary is a link inside a link.

While the bug is there, browsers close the card's link early at the inner link, and the inner link can pick up the card's styling (no underline).
Once fixed, the card keeps the link's text but not the link itself, so the whole card is one link again. The link in this paragraph, on the page itself, still works: [the cheat sheet](writing/cheat-sheet/).

## What is wrong

`layouts/exercise/summary.html` (and `_default/summary.html` and `lecture/summary.html`) put `.Summary` inside the card's `<a href="…">`.
HTML doesn't allow a link inside a link.

## Workaround

Don't put links in the summary (the text before `<!--more-->`, or the first paragraph). Put them lower down the page.
