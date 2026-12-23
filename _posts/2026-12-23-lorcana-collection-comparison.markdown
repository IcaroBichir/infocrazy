---
layout: post
title: "\"What's New in My Binder?\": Comparing Two Lorcana Collection Exports"
modified:
categories: blog
excerpt: "241 more cards in five weeks. The new compare_collections tool in lorcana-mcp shows what changed between two exports, what the added cards are worth, and what they do for your decks."
tags: [mcp, lorcana, python, claude, ai, tcg, collection]
comments: true
og_image: og-lorcana-collection-comparison.jpg
published: false
date: 2026-12-23T11:00:00-05:00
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
  <img src="/images/lorcana-tampa-haul.jpg" alt="A table covered in Disney Lorcana products from Tampa: a tote bag, a Winterspell trove, booster packs, two playmats, badges, pins, dice, and two promo cards, Donald Duck and Woody" loading="lazy">
  <figcaption>What came home from Tampa. The two loose cards at the bottom left turned out to be the first and third most valuable.</figcaption>
</figure>

I keep my collection on TCGplayer and export it as a CSV. The export is a complete list of what I own. It has no idea what's *new*.

That's a problem after opening a pile of packs. You remember the shiny cards. You don't notice that a common you pulled was the last piece a deck was waiting for.

So `lorcana-mcp` has a new tool, `compare_collections`. Give it the old export and the new one, and it tells you what changed.

---

### Five weeks of cards

I compared my November 16 export with the one from December 22, two days after the Disney Lorcana Challenge in Tampa. Shortened:

```
Copies: 2872 → 3113 (+241). Different cards: 783 → 865.

Most valuable new copies
- 1 × Donald Duck - Taxi Driver: $37.00, Promo #1, Holofoil
- 1 × Mickey Mouse - Bob Cratchit: $19.00, Winterspell #219, Holofoil
- 1 × Woody - Helping a Friend: $17.12, Promo #60, Holofoil

All new copies together: $148.23
```

Look at the photo again. Donald and Woody are the two loose cards on the table.

Those three cards are about half the value of all 241. The other half is spread over 238 cards, most of them worth cents. You can guess that from a pile of cards, but it's different to see it as a number.

---

### What did it do for my decks?

This is the reason I wanted the tool. Pass it your deck files, and it checks each one before and after:

- **Toy Tribal went from 56 to 60 cards.** The four it was missing were Grandmother Willow. The funny part: I already owned them. I'd ordered four back in August, and they weren't in my November export. The tool can only compare what's in the files, so a surprise like this is worth a look.
- **Lilo & Stitch went from 37 to 50,** counting those same four Willows. Each deck is checked on its own, so one copy can count for two decks. The reply lists the ten copies I still don't own, with the price of each, $16.73 in total.

You can also give it a watchlist. I tried it with two lines: Mickey Mouse - Bob Cratchit ("found, 1 new") and Olaf ("not found, you don't own it").

---

### A foil isn't a new card

Say you trade a normal Elsa for the foil version. Your export now has one row less and one row more. A simple comparison calls that one card lost and one card gained, and adds the foil's price to your "new cards."

The tool compares by card first, then by exact printing. Same card, different printing goes in its own **swapped** section and stays out of the value of your new cards.

---

### The mistakes it looks for

Comparing two files is easy. Comparing the *wrong* two files is easier, and the result looks just as convincing. So it looks for the common mistakes and puts a warning at the top. It can't catch every mix-up, so check that the older file goes first:

- **The files are the wrong way around.** Then 241 new cards become 241 lost ones.
- **They're two different people's collections.**
- **A quantity can't be read.** It names the row, so a typo doesn't look like a card you lost.

---

### Do this once after updating

Building this meant checking the collection files closely, and that turned up an older bug. `lorcana-mcp` adds card data to your export, and one of its sources had the wrong "inkable" value for many cards in Azurite Sea, Whispers in the Well and Winterspell. In my file, 151 rows said a card couldn't be used as ink when it can.

It's fixed, but files made with an older version still have the old values. Ask Claude to **enrich your collection again, from scratch**. Your quantities don't change.

---

### Try it

It's in [lorcana-mcp 2.12.0](https://github.com/IcaroBichir/lorcana-mcp/releases/tag/v2.12.0). Update, restart your AI tool, and ask:

> *"Compare my collection exports from November and December. What's new, and does it finish my deck in ~/lorcana/toy_tribal.md?"*

Keep your old exports. You need two to compare.

*Earlier: ["Which Deck Can I Actually Build?"](/blog/lorcana-meta-deck-ranking/) · Next: ["Will I Have It by Turn 3?"](/blog/lorcana-draw-odds/)*
