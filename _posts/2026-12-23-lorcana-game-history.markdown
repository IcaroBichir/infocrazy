---
layout: post
title: "\"6 Wins, 21 Losses\": Turning Lorcana Game Logs Into a Record"
modified:
categories: blog
excerpt: "I had 27 test games written up in Markdown, most of them Claude against bots, and no idea what they added up to. Two new lorcana-mcp tools write the entries from a duels.ink log and total the record by deck and matchup."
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
  <img src="/images/lorcana-score-sheet.jpg" alt="A fountain pen resting on a printed game score sheet filled with tally marks" loading="lazy">
  <figcaption>Keeping score the old way. Photo: <a href="https://www.pexels.com/photo/close-up-of-role-playing-game-score-sheet-with-pen-40243863/">Clément Proust / Pexels</a>.</figcaption>
</figure>

In November I wrote about [a tool that reviews a duels.ink game log](/blog/lorcana-game-log-review/) and tells you where the game went wrong. I also keep a Markdown file for each deck: a table of games at the top, and a short write-up of each one below.

Each write-up is useful by itself. But after 27 of them, nothing told me the overall record. So I added two more tools.

---

### The record

`summarize_history` reads those files and adds them up. Its reply starts like this:

```
Record: 6–21 (22%)
27 game(s) from 4 file(s).
```

Ouch. But it isn't really *my* record. These are test games. Claude played 19 of them, I played six, and we shared two.

**Every game Claude played was against a duels.ink bot, never a real person.** The only game recorded against a real player is one I played myself. So this is how the decks did in practice, not how I play.

The useful part is the breakdown:

| Opponent's inks | Record |
|---|---|
| Amber/Emerald | 0–6 |
| Amber/Amethyst | 1–5 |
| Amber/Sapphire | 2–3 |
| Amber/Steel | 1–2 |
| Mirror match | 2–1 |

The other four were one game each, all losses.

Twelve of the 27 games were against the first two, and only one was a win. That's eleven of the 21 losses in two matchups. Reading the write-ups one by one, each loss had its own explanation. Added up, there's a pattern. Three different decks lost to Amber/Emerald. All five Amber/Amethyst losses came from one deck.

It also splits the record by deck, by who went first, by who played, and by bot level or real player. The samples are small, so I read it as "test this next," not as proof.

---

### Writing the entry

The other half is `record_game`. Paste the log, say which deck you were on and who you played, and you get back a table row and a short section, ready to paste. Here's one I played myself, shortened:

```
| 1 | 2026-12-23 | Amber/Steel Lilo & Stitch + Angel, songs (Bot, Strong) | **WIN 20–6** (on the play) | Icaro |

- Lore by turn (you–opponent): T3 1–0, T5 5–0, T7 11–0, T8 11–3 ...
- Your lore came from: Lilo & Stitch - Fun-Loving Friends 18, Stitch - Protector of Frogs 2.
- To check: Quested into a challenge 2×. Missed ink drops 1×.
```

One card made 18 of my 20 lore in that game. That's the kind of thing you don't notice while you're playing.

Only facts from the log go in. The advice stays in `analyze_game_log`, and the thinking is still up to me.

---

### It never touches your files

Neither tool writes anything. `record_game` gives you text, and you paste it.

That was a choice. They're my notes, and I don't always write them the same way. A tool that edits them could break something I wouldn't notice for weeks. If you're using an AI tool that can edit files, you can ask it to paste the entry for you, and you'll see the change.

It can read the history file, if you point it there. Then it picks the next game number and matches your columns.

---

### Saying "I don't know"

Most of the work was in what happens when something is missing:

- **No winner in the log?** It asks. A game can end when someone concedes, and the score doesn't tell you who.
- **Turns missing from the log?** The entry says which ones. An early version was given a log that started late, and reported that I went from 0 to 14 lore in one turn.
- **A row it can't read?** It's listed with the reason. A record that quietly skips three games is worse than no record.

---

### Try it

Both are in [lorcana-mcp 2.12.0](https://github.com/IcaroBichir/lorcana-mcp/releases/tag/v2.12.0). Update, restart your AI tool, and ask:

> *"Here's my duels.ink log, I was on Toy Tribal. Write it up for my history file."*

> *"What's my record by matchup? The files are ~/lorcana/history/toy_tribal.md and ~/lorcana/history/lilo_stitch.md."*

All you need is a Markdown table with a Result column and an Opponent, Date or # column. If you've been keeping notes, you may already have one.

*Earlier: ["Will I Have It by Turn 3?"](/blog/lorcana-draw-odds/) · [Start of the series: Why I Built It](/blog/lorcana-mcp-part-1-why-i-built-it/)*
