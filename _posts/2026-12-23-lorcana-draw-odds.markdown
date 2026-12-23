---
layout: post
title: "\"Will I Have It by Turn 3?\": Exact Draw Odds for Lorcana"
modified:
categories: blog
excerpt: "Four copies of a two-drop sounds like plenty. The chance of having it on turn 2 is 44%. The new draw_odds tool in lorcana-mcp does the exact math, mulligan included."
tags: [mcp, lorcana, python, claude, ai, tcg, probability]
comments: true
og_image: og-lorcana-draw-odds.jpg
published: false
date: 2026-12-23T12:00:00-05:00
---

<section id="table-of-contents" class="toc">
  <header>
    <h3>Overview</h3>
  </header>
<div id="drawer" markdown="1">
*  Auto generated table of contents
{:toc}
</div>
</section><!-- /#table-of-contents -->

> **Want to try it?** `lorcana-mcp` works in Claude Desktop (one click), Claude Code, Cursor, VS Code, Windsurf, Cline, and Zed. **[Setup guide for every AI tool →](/blog/add-lorcana-mcp-to-claude-desktop/)**

<style>
.post-fig { text-align: center; margin: 1.75rem 0; }
.post-fig img { max-width: 100%; width: 100%; height: auto; border-radius: 4px; }
.post-fig figcaption { font-size: 0.85em; opacity: 0.75; margin-top: 0.5rem; }
.post-fig.narrow img { max-width: 420px; }
</style>

<figure class="post-fig">
  <img src="/images/lorcana-riffle-shuffle.jpg" alt="Close-up of two hands riffle shuffling a deck of playing cards" loading="lazy">
  <figcaption>Photo: <a href="https://commons.wikimedia.org/wiki/File:Riffle_Shuffle.jpg">“Riffle Shuffle”</a> by Alexey Musulev, <a href="https://creativecommons.org/licenses/by-sa/4.0/">CC BY-SA 4.0</a>, cropped.</figcaption>
</figure>

Grandmother Willow is one of the best two-cost cards in Amber, so my Lilo & Stitch deck plays the maximum four copies. Going first, how often do I have one on turn 2?

Four copies sounds like it should be most of the time. It's **44%**.

Language models are bad at this kind of question. They'll give you a confident percentage that's a few points off, or a lot off. So `lorcana-mcp` now has `draw_odds`, which does the math exactly and lets the model do the talking.

---

### Four copies is less than it feels

Going first in a 60-card deck, no mulligan, the chance of having at least one copy:

| By your turn | 1 copy | 2 copies | 3 copies | 4 copies |
|---|---|---|---|---|
| Opening hand | 11.7% | 22.2% | 31.5% | 40.0% |
| 2 | 13.3% | 25.1% | 35.4% | 44.5% |
| 3 | 15.0% | 28.0% | 39.1% | 48.8% |
| 5 | 18.3% | 33.6% | 46.2% | 56.6% |
| 8 | 23.3% | 41.5% | 55.6% | 66.5% |

By turn 8, one game in three still hasn't shown you a card you play four of. When a deck "never draws" its best card, that's usually not bad luck. It's this table.

---

### Count jobs, not cards

The better question is rarely about one card. My deck wants a cheap Lilo or Stitch on the table early, so I can Shift Lilo & Stitch on top. Any of them will do.

> *"What are the odds of a Lilo or Stitch costing 2 or less by turn 3?"*

There are 13 in the deck, and the answer is **90.8%**. That's the difference between a card you hope for and a plan you can count on.

The cost limit matters. Without it, the tool would also count the six-cost Lilo - Rock Star, which is no help on turn 3. The reply lists every card it counted and every card it left out, so you can check it.

---

### The mulligan follows the official rules

In Lorcana you can put any number of cards from your opening hand on the bottom of your deck, draw that many, and then shuffle. The order matters. Because the shuffle comes **last**, you can't draw back a card you just put away. That makes the mulligan a little better than putting cards back, shuffling and redrawing.

For the four Grandmother Willow, putting back everything else takes 44% up to **69%**.

That's a ceiling, not advice. It assumes you throw away a perfectly good hand to look for one card. Your real odds are somewhere between the two numbers.

---

### Lilo & Stitch is also Stitch

The best bug in this one came from the rulebook. A reviewer agent read the official Comprehensive Rules against the code and found section 5.2.6: a card with "&" in its name has **both** names. Lilo & Stitch is a character named Lilo, a character named Stitch, and a character named Lilo & Stitch.

The first version of the tool didn't count it as a Stitch. In my deck that changed "any Stitch by turn 5" from 78% to 91.5%. Every test had passed, because the tests shared the same wrong assumption.

---

### How it's checked

The formula is the hypergeometric distribution, which is what you use for drawing cards without putting them back. It runs on exact fractions and only rounds when it prints, so it never says 100% about something that can fail.

A separate calculation, written without looking at the first one, agreed in all 5,184 cases it tried. A simulation of 400,000 shuffled decks landed within about a tenth of a point.

**What it leaves out:** card draw effects and searches. If your deck draws extra cards, your real odds are better than these.

---

### Try it

It's in [lorcana-mcp 2.12.0](https://github.com/IcaroBichir/lorcana-mcp/releases/tag/v2.12.0). Update, restart your AI tool, and ask:

> *"Going first, what are my odds of a character I can play by turn 2, costing 2 or less? Here's my deck."*

> *"How many copies of a card do I need for a 50% chance of seeing it by turn 5?"*

*Earlier: ["What's New in My Binder?"](/blog/lorcana-collection-comparison/) · Next: ["6 Wins, 21 Losses"](/blog/lorcana-game-history/)*
