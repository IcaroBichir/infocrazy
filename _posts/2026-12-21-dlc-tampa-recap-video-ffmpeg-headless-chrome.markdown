---
layout: post
title: "A 24-Second Event Recap Without a Video Editor: ffmpeg + Headless Chrome"
modified:
categories: blog
excerpt: "I came home from DLC Tampa with 17 phone clips and 19 photos. Claude cut them into a vertical recap video and a 7-slide carousel, using only ffmpeg and a browser. My ffmpeg can't even draw text."
tags: [ffmpeg, video, claude, ai, automation, lorcana, content-creation]
comments: true
og_image: og-dlc-tampa-video.jpg
date: 2026-12-21T11:00:00-05:00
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

<style>
.post-fig { text-align: center; margin: 1.75rem 0; }
.post-fig img { max-width: 100%; width: 100%; height: auto; border-radius: 4px; }
.post-fig figcaption { font-size: 0.85em; opacity: 0.75; margin-top: 0.5rem; }
.post-fig.narrow img { max-width: 480px; }
.post-fig .ig-wrap { display: flex; justify-content: center; }
.post-fig .ig-wrap iframe { margin: 0 auto !important; }
</style>

<figure class="post-fig">
  <div class="ig-wrap"><blockquote class="instagram-media" data-instgrm-permalink="https://www.instagram.com/reel/DhOUgyDMpgR/" data-instgrm-version="14" style="max-width: 400px; min-width: 0; width: 100%; margin: 0 auto;">
    <a href="https://www.instagram.com/reel/DhOUgyDMpgR/" target="_blank">View the recap on Instagram</a>
  </blockquote></div>
  <figcaption>The finished recap: 24 seconds, 1080×1920, cut entirely from the command line.</figcaption>
</figure>
<script async src="//www.instagram.com/embed.js"></script>

I spent last weekend at the Disney Lorcana Challenge in Tampa ([the results are here](/blog/dlc-tampa-results-in-lorcana-mcp/)). I came home with what I always come home with: 17 short phone clips, 19 photos, and no time to edit any of it.

This time I handed the folder to Claude Code and asked for a 15–25 second recap and an Instagram carousel. Here's how it got made with no video editor open at any point.

---

### Step 1: Let the model see the footage

Claude can look at images, but it can't watch a 4K video. So the first job is turning the folder into something it *can* look at: contact sheets.

```bash
# grab 3 frames from each clip
ffmpeg -ss $t -i IMG_7305.mov -frames:v 1 -vf scale=240:-1 IMG_7305_1.jpg
# then tile all 51 frames into one image
ffmpeg -pattern_type glob -i 'frames/*.jpg' -vf tile=9x6 frames_sheet.jpg
```

One 9×6 grid shows every clip at a glance: the Lorcana Challenge mural at the entrance, a selfie with my badge, the stream stage, a hall full of players, vendor booths, the prize cases. That's enough to plan an edit. The photos got the same treatment, with filenames printed on each tile so the plan could point at real files.

One detail only showed up on the sheet: the selfie clip was mirrored. The badge text read backwards. One `hflip` filter fixed it.

---

### Step 2: The ffmpeg on this Mac can't draw text

The usual way to put a title on a video is ffmpeg's `drawtext` filter. My Homebrew ffmpeg was built without freetype, so the filter doesn't exist:

```bash
$ ffmpeg -filters | grep drawtext
$
```

Rebuilding ffmpeg was one option. The better one: **render the text somewhere else.** Every overlay is a small HTML page, 1080×1920, with a transparent background and a gradient band at the bottom. Headless Chrome turns each page into a PNG:

```bash
chrome --headless=new --default-background-color=00000000 \
  --window-size=1080,1920 --screenshot=o2.png o2.html
```

This has turned out better than `drawtext` would have been. Layout is CSS, so I get real fonts, real kerning and two-tone headlines ("**1,516** players" with the number in gold) with no fiddling with pixel offsets. It's also the same pipeline I already use for blog share cards and deck cheat sheets.

---

### Step 3: Cut, overlay, concatenate

Each of the 12 segments is one ffmpeg call: trim the clip, scale the 2160×3840 HEVC footage down to 1080×1920, and fade the PNG overlay in:

```bash
ffmpeg -ss 3.0 -t 3.0 -i IMG_7317.mov -loop 1 -t 3.0 -i o2.png \
  -filter_complex "[0:v]scale=1080:1920,fps=30[b];
                   [1:v]format=rgba,fade=in:d=0.3:alpha=1[o];
                   [b][o]overlay[v];
                   [0:a:1]aresample=48000[a]" \
  -map "[v]" -map "[a]" -c:v libx264 -crf 19 -c:a aac s03.mp4
```

Two snags:

- **`[0:a:1]`, not `[0:a:0]`.** iPhone clips now carry two audio streams. The first is a 4-channel spatial audio track that ffprobe reports as codec `unknown`. The second is the normal stereo AAC. Map the first one and the encode fails.
- **Every segment needs audio.** The concat filter wants the same streams in every input. The photo segments (a slow zoom on a still, using `zoompan`) and the end card get a silent track from `anullsrc`, so they line up with the clips.

The edit itself: the event mural and a title card, the badge selfie, the hall with "1,516 players · 15 Swiss rounds + Top 8", the stream stage, art and vendors, the haul, my dog guarding the tote bag back home, and an end card with the Top 4 and the line "Amber in 7 of the Top 8". It runs 24.4 seconds.

The first full render had two problems on the end card: the "Amber" labels came out as pale text on a gold pill, which was hard to read, and one name wrapped onto two lines. Fixing them meant editing the CSS, re-rendering one PNG and re-encoding one segment. Nothing else had to be touched.

---

### The carousel is the same trick

The 7-slide carousel (1080×1350, the 4:5 Instagram portrait size) is seven more HTML pages: a cover photo, the field size, the Top 8 with ink colors, a bar chart of ink pairs in the Top 16, the winning decklist, the floor, and the haul.

<figure class="post-fig narrow">
  <img src="/images/dlc-tampa-2026-03_top8.jpg" alt="Carousel slide listing the DLC Tampa 2026 Top 8 with each player's archetype and ink colors" loading="lazy">
  <figcaption>Slide 3. The data comes from the same lorcana-mcp entry described in the other post.</figcaption>
</figure>

The data on the slides isn't typed twice. It's the same standings and decklists I'd just put into lorcana-mcp's `get_meta`, checked against real card names. When I asked Claude to make slides, it already had verified numbers to work from.

---

### What I'd keep

- **Contact sheets first.** A model that can see a grid of your footage edits like someone who has watched it.
- **HTML for anything with text.** Overlays, title cards, carousels, share images: one renderer, one style sheet, and every fix is a quick CSS edit.
- **One file per segment.** Changing one shot means re-encoding three seconds, not the whole video.

Video editing apps opened: zero.

*Earlier: [1,516 Players, Into an MCP: Getting DLC Tampa's Results Into lorcana-mcp](/blog/dlc-tampa-results-in-lorcana-mcp/)*
