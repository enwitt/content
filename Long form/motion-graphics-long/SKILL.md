---
name: long-form editing skill
description: "Long-form editing skill for 16:9 YouTube motion graphics in Enwit Crypto's house style. Use when making long-form charts, screenshots, X posts, articles, inset media, or top-5 timeline roadmaps."
---

# long-form editing skill

Long-form (16:9 YouTube) motion graphics in Enwit Crypto's house style. Toolkit lives at `/workspace/motion-graphics-long/`:
- `long-form-animator/references/style.md` — 16:9 layout, colours, roadmap, picture slides, tweet slides, chapter cards, lower thirds, bars, film grain, and rhythm.
- `long-form-animator/references/trading-terms.md` — 16:9 trading-term explainer style rules (Lora Bold Italic title, Inter UI text, locked colours, right-hand explainer column) and planned terms list.
- `long-form-animator/scripts/render.py` — full 16:9 renderer (green-screen keying, drifting ₿ background, cards, takeovers, roadmap, picture/tweet slides, chapter cards, captions, YouTube chapters).
- `long-form-animator/scripts/make_chart.py` — white-background editorial line charts (navy line, orange shaded spans/dots, source line).
- `long-form-animator/scripts/terms/risk_reward_wide.py` — standalone 16:9 candlestick / trading-term chart explainer (`--res 720p|1080p|1440p|4k`, `--out`, `--no-sfx`; bundled `Inter-Variable.ttf` & `Lora-Italic-Variable.ttf` under `long-form-animator/assets/fonts/`).
- `scripts/sfx_lib.py` & `assets/sfx/` — reusable subtle SFX library (`pop_soft.wav`, `tick_soft.wav`, `marker_sweep.wav`, `chime_tp.wav`) with `build_sfx_track()` and lossless `mux_audio()`.
- `scripts/tweet_fullpage_blur.py` — **default** 16:9 X post animation (full X page screenshot, tweet dead-centered & sharp, surrounding UI softly blurred + white veil, pop SFX).
- `scripts/tweet_slide.py` — alternate cropped 16:9 tweet card pull-up (`--bg white|black`, border + soft shadow).
- `scripts/article_highlight.py` — cropped article headline yellow-box highlight (clean ad-free cropped editorial card from real pixels, `#FFD400` multiply sweep, pop + soft marker sweep SFX).
- `scripts/article_fullpage_blur.py` — zoomed-out full-page blurred article highlight (`--keep-boxes` sharp header + headline, blurred ads/nav/sidebar). For article insets pulled from other sites, follow the approved inset layout below instead.

## One skill for this bot
When the user says "remember as a skill", merge the new instruction into this skill. Do not create a separate skill unless they explicitly ask for one.

## Resolution Rule
- **Preview renders**: 720p (`1280×720`, 30 fps, H.264 `yuv420p`, AAC 48 kHz stereo) for fast review.
- **Final renders**: 4K (`3840×2160`, 30 fps) once approved. Always 30 fps, never 60. For screenshots, capture at high browser zoom/DPI before 4K finals so text stays razor sharp.
- No subtitles on motion-graphic clips, except the Trump speech clip noted below. No green screen or cutout of the speaker.

## Hard Rule: Render Only When Told (Full Edits)
For full talking-head videos, inspect footage, transcribe with word timings into `words.json`, plan beats in `plan.json` + YouTube chapters, and **stop for approval** before rendering. For standalone graphics (charts, X posts, screenshots, articles, roadmaps), render the 720p preview directly and send the MP4; render 4K on approval.
When the user asks for a frame first, render only that still and do not change the animation until the frame is approved.

## Feedback saved December 15, 2026 (L-1)
These override older defaults where they conflict.

### Charts and numbers
- When the narration describes a move from one price to another, show an actual chart, not a number comparison, stat card, or bars.
- Prefer candlestick chart animations over screens that are only numbers and text.
- On-screen figures must match what was spoken, not a slightly different researched figure.
- Crop charts to the chart itself: price, left stats, and the plot. Do not include ads, side panels, or other site clutter.

### Footnotes and sources
- Do not put source footnotes on B-roll photos and charts.
- On inset images pulled from others (an article, or a chart, image, or clip taken from another source, scaled down on a white background), add a short gray source line. Keep it short, like "Sources: Coinbase and DefiLlama". For a YouTube clip, write "Youtube per (channel name)". For one publication, "Source: CoinDesk".
- On an article inset, put that gray source line right under the photo, aligned with the photo's left edge, the same way the source sits under the referenced chart. Do not put it in the lower-left corner of the whole frame.

### Sound
- No music unless the user supplies it or asks for it. Subtle sound effects are fine when they are not music.

### Photos and B-roll
- Do not fade photos and B-roll in or out. Hard cuts.
- When showing a product such as Hyperliquid or Derive, homepage scrolling can stay as B-roll, but also capture the app itself: enter the app (Derive's top-right "Enter app", and the same for Hyperliquid) and show the actual trading interface.
- Whenever a person is mentioned, show a real picture of that person. When the line is about a specific group, such as a small team of 11, show only that team. Do not use a stand-in of other people.

### Inset layout
- The scaled-down white-background inset is ONLY for articles and for sources pulled from others. Our own animations stay full screen.
- For those insets, scale the content down on a white background. About 70% of the screen is the maximum, and the rest stays white. If the article headline plus the full photo is too tall to reach that width, fit it inside the frame with white around it rather than cropping the photo.
- For an article inset: drop the publication's site header and price ticker. Keep the article headline (the article's own header block: section label, headline, dek, and byline). Include the full photo. Cut out the left and right side content, such as thumbnails and ads.
- Approved article inset (December 15, 2026): CoinDesk article with the article headline and full Trump photo on white, no CoinDesk site header, and gray "Source: CoinDesk" right under the photo.
- For the Trump speech clip, keep the clip, scale it a little smaller onto a white background, and add subtitles similar to the shorts style.

### Top 5 timeline / roadmap
- When the narration says the top 5 picks, use a roadmap of the five coins.
- Liked layout: white background, "My picks" over "Top 5 for 2027", five logos above a horizontal line with numbered circles, coin name and ticker under each.
- Once a coin has been revealed, keep it seen. Do not shade out or blur previous coins. If Hyperliquid was #1 and was said, keep it visible when moving to #2. On #3, coins 1, 2, and 3 are all visible. On the last coin, all five are visible.
- Coins that have not been reached yet stay blurred, and their names show as *****.
- Text and the timeline graphics are in color. Logos stay in their original colors.
- Every logo is a circle, including Hyperliquid, including on the timeline. If a logo file is square, crop it to a circle.
- When naming a coin in its section, put that coin's logo behind the text. Make #1 a big graphic, with the logo more like a smaller coin rather than a big square.
- An earlier note asked for black and white only instead of blue and white. The later note says the text and timeline graphics should be in color, with logos in original color. Follow the later note for the timeline.
- Timeline output is 3840×2160, 30 fps, with no fade in or fade out. Deliver a 720p preview first.
- Approved timeline (December 15, 2026): the cumulative reveal above.

## Sound Effects Standard (`scripts/sfx_lib.py` & `assets/sfx/`)
Sound effects are **on by default** in all standalone scripts (`--no-sfx` / `--sfx none` to mute). Keep them clean, understated, and clearly audible (~−15 to −20 dBFS, never buried at −35 dB and never clipping):
- **Charts / moving candles** — `tick_soft.wav` (26 ms, −19.0 dBFS): subtle soft tick synced to each candle as it draws or plays out; `pop_soft.wav` (−15.0 dBFS) on key badge/ratio callout; `chime_tp.wav` (360 ms, −15.0 dBFS) on target/TP hit.
- **X posts & article / web screenshots** — `pop_soft.wav` (55 ms, −15.0 dBFS): clean subtle pop on screenshot entry (~0.08–0.10 s).
- **Article yellow highlight sweep** — `marker_sweep.wav` (450 ms, −19.0 dBFS): very light marker sweep synced to the `#FFD400` highlight so the entry pop stays the main cue.

## Standalone Clip Workflows

### 1. Charts & Trading-Term Explainers (`risk_reward_wide.py`, `make_chart.py`)
- **Candlestick / trading-term charts** (`long-form-animator/scripts/terms/risk_reward_wide.py`):
  - Pure black `#000000` background, Lora Bold Italic title, Inter labels, right-hand explainer column.
  - Animate history candles and trade playout smoothly with a subtle `tick_soft.wav` on every candle move, soft `pop_soft.wav` on the ratio/badge reveal, and `chime_tp.wav` when the target hits.
  - CLI: `--res 720p|1080p|1440p|4k --out <path.mp4>` (add `--no-sfx` if silent requested).
- **Editorial line / data charts** (`long-form-animator/scripts/make_chart.py`):
  - Clean white `#FFFFFF` background, navy data line, orange shaded spans/dots, crisp Inter labels. Do not add a source footnote on B-roll charts.
  - Our own chart animations stay full screen. The scaled-down white inset with a gray source is only when the chart is a source pulled from others.

### 2. X Posts / Tweets (`scripts/tweet_fullpage_blur.py` — Default)
1. Capture a real light-mode X screenshot in the box browser (never mock up or re-typeset a tweet).
2. Render with **`scripts/tweet_fullpage_blur.py`** (default preferred style):
   - Measures or takes `--focus-box` around the target tweet and **centers the tweet dead-center** in the 16:9 frame (`--center-tweet`, default on).
   - Keeps the tweet sharp inside a soft feathered mask while blurring the surrounding X page UI (~12 px Gaussian blur + 10% white veil, seamless white top-edge fade).
   - Subtle pop-in + linear +5% slow zoom locked on the tweet center over ~6.0 s.
   - Plays `pop_soft.wav` (−15 dBFS) at `--sfx-at 0.08`.
3. Only use **`scripts/tweet_slide.py`** (tightly cropped card on solid white with thin `#D1D5DB` border + soft shadow, or solid black) when the user explicitly asks for a cropped card without the surrounding X page.
4. X posts are sources pulled from others, so if an inset treatment is requested, use the scaled-down white background and a short gray source.

### 3. Article Headline Highlights
1. Capture a real browser screenshot of the article (never recreate or re-typeset headlines).
2. For an article pulled from another site, use the approved inset layout: white background, no publication site header or price ticker, keep the article headline, include the full photo, cut out the left and right, and put the short gray source right under the photo aligned with the photo's left edge. About 70% of the screen is the maximum.
3. The older zoomed-out full-page blur (`scripts/article_fullpage_blur.py`), which kept the publication header sharp, is overridden for these article insets by the approved inset layout.
4. Measure the exact pixel bounding box(es) of the target phrase(s) and check alignment on a still before rendering.
5. Yellow highlight `#FFD400` multiply sweep, subtle pop on entry, light marker sweep on the highlight, gentle push-in, unless the approved frame shows otherwise.
6. If asked for a frame first, send the still and wait for approval before changing the animation.

### 4. General Web / App Screenshots & Picture Slides
- Always use real captures (crop browser tabs, URL bar, OS taskbar, scrollbars, and ads; remove stray cursors).
- No fade in or fade out on photos and B-roll.
- When highlighting one element inside a busy webpage, use selective surround blur (feathered mask + 10–12 px blur + 10% white veil) so the focus area pops immediately.
- Subtle pop SFX on entry.

## Core Style & Verification Rules
- **Simple and clean**: short slides, small scale-ins with ease-out; gentle settle (no visible bounce); no looping gimmicks, shakes, or flashy transitions; one idea per graphic. Do not use fade in or fade out on photos and B-roll.
- **Typography**: Inter for UI/numbers/labels, Montserrat SemiBold for sentence-case B&W captions, Lora Bold Italic for titles and chapter/roadmap headings.
- **Backgrounds**: flat orange `#FC971C` with drifting white ₿ glyphs for talking-head contexts; pure black `#000000` for trading-term charts, chapter cards, takeovers, and dark article cards; pure white `#FFFFFF` for editorial charts, inset media, and the top-5 timeline.
- **Verification**: always check `ffprobe` (resolution, 30 fps, duration, stereo 48 kHz AAC), `ffmpeg -af volumedetect` (audio levels / no clipping), and visually inspect stills or a contact sheet with `Read` before sending. Always note honestly when verified from stills and audio measurements rather than live playback.
