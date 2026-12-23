---
layout: post
title: "\"6 Wins, 21 Losses\": Turning Lorcana Game Logs Into a Record"
modified:
categories: blog
excerpt: "I had 27 practice games written up in Markdown and no idea what they added up to. Two new lorcana-mcp tools write the entries from a duels.ink log and total the record by deck and matchup."
tags: [mcp, lorcana, python, claude, ai, tcg, duels.ink, markdown]
comments: true
og_image: og-lorcana-game-history.jpg
published: false
date: 2026-12-23T13:00:00-05:00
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
  <img src="/images/og-lorcana-game-history.jpg" alt="Card reading “6 wins, 21 losses” next to a record panel: 0–6 against Amber/Emerald, 1–5 against Amber/Amethyst, 2–3 against Amber/Sapphire" loading="lazy">
  <figcaption>Six wins and twenty-one losses, sorted by what beat us.</figcaption>
</figure>

In November I wrote about [a tool that reviews a duels.ink game log](/blog/lorcana-game-log-review/) and tells you where the game went wrong. I also keep a Markdown file for each deck: a table of games at the top, and a short write-up of each one below.

Each write-up is useful by itself. But after 27 of them, nothing told me the overall record. So I added two more tools.

---

### The record

`summarize_history` reads those files and adds them up. The first line of its reply was:

```
Record: 6–21 (22%)
27 game(s) from 4 file(s).
```

Ouch. Most of those were test games against bots, trying out decks before Tampa, so it's more the decks' record than mine. The useful part is the breakdown:

| Opponent's inks | Record |
|---|---|
| Amber/Emerald | 0–6 |
| Amber/Amethyst | 1–5 |
| Amber/Sapphire | 2–3 |
| Amber/Steel | 1–2 |
| Mirror match | 2–1 |

Twelve of the 27 games were against the first two, and only one was a win. That's eleven of the 21 losses in two matchups. Reading the write-ups one by one, each loss had its own explanation. Added up, they point at the same problem: these decks don't have an answer for Amber/Emerald and Amber/Amethyst.

It also splits the record by deck, by who went first, and by bot level or real player. The samples are small, so I read it as "test this next," not as proof.

---

### Writing the entry

The other half is `record_game`. Paste the log, say which deck you were on, and you get back a table row and a short section, ready to paste:

```
| 1 | 2026-12-23 | Amber/Steel Lilo & Stitch + Angel, songs (Bot, Strong) | WIN 20–6 (on the play) |

- Lore by turn (you–opponent): T3 1–0, T5 5–0, T7 11–0, T8 11–3 ...
- Your lore came from: Lilo & Stitch - Fun-Loving Friends 18, Stitch - Protector of Frogs 2.
- To check: Quested into a challenge 2×. Missed ink drops 1×.
```

One card made 18 of my 20 lore in that game. That's the kind of thing you don't notice while you're playing.

Only facts from the log go in. The advice stays in `analyze_game_log`, and the thinking is still up to me.

---

### It never touches your files

Neither tool writes anything. `record_game` gives you text, and you paste it.

That was a choice. They're my notes, and the files aren't all in quite the same format. A tool that edits them could break something I wouldn't notice for weeks. If you're using an AI tool that can edit files, you can ask it to paste the entry for you, and you'll see the change.

It can read the history file, if you point it there. Then it picks the next game number and matches your columns.

---

### Saying "I don't know"

Most of the work was in what happens when something is missing:

- **No winner in the log?** It asks. A game can end when someone concedes, and the score doesn't tell you who.
- **Turns missing from the log?** The entry says which ones. An early version was given a log that started late, and reported that I went from 0 to 14 lore in one turn.
- **A row it can't read?** It's listed with the reason. A record that quietly skips three games is worse than no record.

---

### Try it

> *"Here's my duels.ink log, I was on Toy Tribal. Write it up for my history file."*

> *"What's my record by matchup? The files are in ~/lorcana/game_history."*

All you need is a Markdown table with a Result column. If you've been keeping notes, you may already have one.

*Earlier: ["Will I Have It by Turn 3?"](/blog/lorcana-draw-odds/) · [Start of the series: Why I Built It](/blog/lorcana-mcp-part-1-why-i-built-it/)*
