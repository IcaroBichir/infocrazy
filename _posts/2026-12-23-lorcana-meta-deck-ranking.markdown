---
layout: post
title: "\"Which Deck Can I Actually Build?\": Ranking Tournament Lists by What I Own"
modified:
categories: blog
excerpt: "84 current decklists, one card collection. The new rank_meta_decks tool in lorcana-mcp sorts them by how close I am to building each one, what I could borrow, and what the rest would cost."
tags: [mcp, lorcana, python, claude, ai, tcg, deck building]
comments: true
og_image: og-lorcana-meta-ranking.jpg
published: false
date: 2026-12-23T10:00:00-05:00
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

<figure class="post-fig narrow">
  <img src="/images/lorcana-tampa-badges.jpg" alt="A hand holding two Disney Lorcana Challenge Tampa badges: a purple Competitor badge with Madam Mim and a green Attendee badge with Ursula" loading="lazy">
  <figcaption>Badges from the Disney Lorcana Challenge in Tampa.</figcaption>
</figure>

After every big Lorcana event there's a new set of Top 16 decklists. Picking one you like is easy. Then you check your binder, and you're missing the cards that make it work.

`get_meta` in [lorcana-mcp](https://github.com/IcaroBichir/lorcana-mcp) already has those decklists, and `what_am_i_missing` can check one of them against my collection. But one at a time is the wrong way around. I don't want to ask "can I build this deck?" 84 times. I want to ask once: **which of these am I closest to?**

That's the new tool, `rank_meta_decks`.

---

### The answer for my collection

I gave it my collection file, the decks I want to leave alone, and a second collection I can borrow from. It looks at the lists published since Hyperia City came out, 84 of them, mostly from tournaments. These are the top three:

| Deck | Cards I can use | Cost to finish |
|---|---|---|
| Emerald/Ruby Discard Control, from a local tournament | 37 of 60 (28 mine, 9 borrowed) | $26.00 |
| Amber/Sapphire Zootopia Detectives, Worlds Top 16 | 37 of 60 (27 mine, 10 borrowed) | $59.84 |
| Amethyst/Emerald Retro Discard, London Top 4 | 36 of 60 (29 mine, 7 borrowed) | $130.43 |

One card separates first and third place. The price is five times as high. That's hard to see by flipping through a binder.

For the closest deck it also writes the shopping list, with the exact printing behind every price. The first three lines:

```
- 3x Olaf - Snowman of Action ($7.80: 3 × $2.60, Winterspell #122, Normal)
- 3x Prince Phillip - Vanquisher of Foes ($6.06: 3 × $2.02, Ursula's Return #87, Normal)
- 4x Malicious, Mean, and Scary ($4.96: 4 × $1.24, Whispers in the Well #97, Normal)
```

---

### Owning a card isn't the same as having it free

The simple version of this tool counts how many of the 60 cards are in your collection. That number is wrong if you keep decks built, because the same four copies of a card can't be in two decks at once.

So every copy goes into one of four groups:

- **Free:** I own it, and none of the decks I want to keep needs it.
- **Borrowable:** it's in the other collection, and no deck over there needs it.
- **In use:** I own it, but it's sleeved in another deck.
- **Missing:** I don't own it, and there's no spare to borrow.

The cost to finish covers the last two. If I'm not willing to take a deck apart, an "in use" card is one I have to buy again. For the closest deck, the reply says how much I'd save by pulling those copies out.

---

### Every price is one exact card

The same Lorcana card can have a normal printing, a cold foil, an Enchanted and a promo, all with different prices. An earlier version of `what_am_i_missing` got this badly wrong. If you owned the Enchanted copy of a card and needed two more, it priced the missing copies like the one you had. For one card that meant $58.73 each. The normal printing costs $0.38.

Now each price belongs to one printing: set, card number and finish. Missing cards use the cheapest printing on TCGplayer, and the reply names it, so you can look it up yourself. `list_printings` shows all of them side by side.

---

### What it doesn't tell you

**It ranks how buildable a deck is, not how good it is.** My number one is a list from a local event with no recorded placement. Number two is a World Championship Top 16 deck. If I were spending money, the extra $34 might be worth it.

A line like that opens every ranking, in bold. A table sorted from 1 to 5 looks like a recommendation, and this one isn't.

Two more limits:

- **It only knows the decklists bundled with the tool,** and those are typed in after each event.
- **Incomplete lists are skipped, and named.** Some decklists only exist as an Instagram image, and a few of those came out short, at 50 to 59 cards.

---

### Try it

It's in [lorcana-mcp 2.12.0](https://github.com/IcaroBichir/lorcana-mcp/releases/tag/v2.12.0). Update, restart your AI tool, and ask:

> *"Which tournament deck am I closest to building? My collection is at ~/lorcana/collection.csv. Keep my deck in ~/lorcana/toy_tribal.md whole."*

> *"Same question, but only Amber decks, and I don't want to spend more than $40."*

*Earlier: [1,516 Players, Into an MCP](/blog/dlc-tampa-results-in-lorcana-mcp/) · Next: ["What's New in My Binder?"](/blog/lorcana-collection-comparison/)*
