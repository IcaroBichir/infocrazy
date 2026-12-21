---
layout: post
title: "1,516 Players, Into an MCP: Getting DLC Tampa's Results Into lorcana-mcp"
modified:
categories: blog
excerpt: "The Disney Lorcana Challenge in Tampa ended on a Saturday. By Monday, every Top 16 decklist was one get_meta call away in Claude. Here's how tournament results that only exist as Instagram slides become tested, versioned data."
tags: [mcp, lorcana, python, claude, ai, tcg, tournament]
comments: true
og_image: og-dlc-tampa-mcp.jpg
date: 2026-12-21T10:00:00-05:00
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
.post-fig.narrow img { max-width: 480px; }
</style>

<figure class="post-fig">
  <img src="/images/og-dlc-tampa-mcp.jpg" alt="Card reading “1,516 players, into an MCP” over a photo of the Tampa tournament floor, next to a terminal panel showing get_meta(event=tampa) standings and 439 passing tests" loading="lazy">
  <figcaption>The Friday Main Event floor at the Tampa Convention Center.</figcaption>
</figure>

Last weekend was the Disney Lorcana Challenge in Tampa. Main Event 1 had **1,516 players**: 15 rounds of Swiss on Friday, then a Top 8 cut. I was there, mostly walking the floor with a camera (more on that in [the next post](/blog/dlc-tampa-recap-video-ffmpeg-headless-chrome/)).

Two weeks earlier it was the World Championship at Aulani. Two big events in a row is a good stress test for the part of [lorcana-mcp](https://github.com/IcaroBichir/lorcana-mcp) I trust least: the metagame snapshot behind `get_meta`. It's the only tool whose data I type in by hand.

---

### The results arrive as pictures

Nobody publishes Lorcana tournament results as data. You don't get a CSV or an API. You get Instagram carousels: the official account posts each Top 16 decklist as a card-grid image, and community accounts post standings under the event hashtag over the next day or two.

So the pipeline starts in a browser:

1. **Read the official carousels.** Claude in Chrome opens each post and walks the slides. One trap: the first slide of a carousel sometimes loads blank. Reloading the post with `?img_index=1` fixes it.
2. **Transcribe every list** into `tournaments.py`, one dict per deck with a label, an archetype, the inks and the cards.
3. **Check every card name** against LorcanaJSON's `fullName`. A card-grid image shows art and a title, and "Demona - Scourge of the Wyvern Clan" and "Demona - Imperious Spellcaster" look a lot alike at thumbnail size. If a name doesn't match a real card exactly, it doesn't go in.
4. **Fill in the placements** from the hashtag. The official account posted the champion and the Top 16, but not who finished 2nd or Top 4. That came a day later, from community posts under #DLCTampa2026.

Step 4 is why this went out in two passes. v2.11.0 shipped with Jared Shorter as champion and the other fifteen marked Top 8 or Top 16. Then the placement posts appeared, and I added the rest: Justin Nguyen 2nd, Scott Page and Matthew Peddle Top 4, plus the field size and round count. It's one commit, and it goes out with the next release.

---

### The test that caught a 61-card deck

Every bundled decklist runs through one test: it has to add up to exactly 60 cards, or carry a ⚠ flag explaining why it doesn't.

Doug Rice's Top 8 list came out to **61**. I re-counted the image twice, and the slide really does show 61. That could be a real deck, since 60 is a minimum and not a maximum, or a typo in one count. I can't tell which, so I won't guess. The list ships as posted, with a note that starts "⚠ Sums to 61 cards as posted". Anyone asking Claude about that deck sees the warning instead of a list that's quietly wrong.

This is the same rule as the rest of the project: **data I couldn't verify gets labelled, not smoothed over.** The Worlds entry has the same kind of note. Players register their lists before the event, and fifteen of the sixteen official Top 16 slides match a registered list card for card. One is four cards off, and its note says so.

---

### What the numbers said

With all sixteen lists in, `get_meta(event="tampa")` turns them into standings plus full decklists. The tier list moved:

<figure class="post-fig narrow">
  <img src="/images/dlc-tampa-2026-04_inks.jpg" alt="Bar chart of ink pairs in the Tampa Top 16: Amber/Emerald 5, Amber/Sapphire 3, Amber/Amethyst 2, Emerald/Steel 2, Amethyst/Steel 2, Amber/Steel 1, Emerald/Ruby 1" loading="lazy">
  <figcaption>Ink pairs in the Tampa Top 16. Amber was in 7 of the Top 8.</figcaption>
</figure>

- **Amber/Amethyst moved up to A.** Jared Shorter won with a Madrigal / Gargoyles midrange list (Grandmother Willow, Hamm, Luisa Madrigal, both Demonas, Gaston - Superior Archer).
- **Emerald/Steel dropped to B.** It was the deck to beat in the fall. At Worlds it had no Top 16 lists, and in Tampa it had two, with one in the Top 8.
- **Amber/Emerald Circle of Life** was the most-played Top 16 deck (four lists), and it was Worlds' winning deck. But it didn't make the Tampa final. The runner-up was a different Amber/Emerald build, Aurora / Pocahontas Protective.

Those three bullets are the reason `get_meta` exists. "Should I still play Emerald/Steel?" is a question about results from the last two weekends. A model's training data can't answer it, and neither can a tier list from October.

---

### Shipping it

A lorcana-mcp release is four steps, and I don't call it done until all four are finished:

1. Bump the version in four files and add the CHANGELOG entry, then run the tests (439, all passing) and push `main`.
2. Upload to PyPI.
3. Tag the release on GitHub and attach the one-click Claude Desktop bundle.
4. Publish to the MCP Registry.

Step 4 failed the way it nearly always does. The registry login token had expired, which has now happened before fourteen releases. The login is a device-code flow: it prints a code, and a human types it into a browser. When the agent runs it in a background shell, the code times out before anyone sees it. So I run that one command myself and Claude does the rest.

---

### Try it

If you have lorcana-mcp installed, update it and ask:

> *"Who made the Top 8 in Tampa, and what did the winner play?"*

> *"Compare the Tampa Top 16 with the Worlds Top 16. What changed?"*

Every list is there card for card. Ask for one in duels.ink import format and paste it straight in.

*Earlier: ["What Did I Do Wrong?": A duels.ink Game Reviewer for Lorcana](/blog/lorcana-game-log-review/) · Next: [A 24-Second Event Recap Without a Video Editor](/blog/dlc-tampa-recap-video-ffmpeg-headless-chrome/)*
