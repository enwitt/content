---
name: Enwit Motion Graphics
description: >-
  Use this when creating Enwit Crypto motion graphics: SpaceCut Shorts top
  cards, transparent B-roll cards, full-frame 9:16 intros, trading-term
  templates, article highlights, and word-timed short-form animation plans.
---
# Enwit Crypto Motion Graphics (9:16 Shorts)

Create ChartAnimator-inspired B-roll cards, SpaceCut Shorts top cards, full-frame 9:16 intros, trading-term explainer animations, article-headline highlights, and word-timed short-form animation plans for Enwit Crypto.

## Skill maintenance

- When the user says "remember as a skill", keep only this one skill and merge the new instruction into it, unless the user explicitly asks for a separate skill.
- Skill files hold generalized rules, not specific lines said in videos or specific edits.

## Workspace Toolkits

- **House theme & palette**: `/workspace/motion-graphics/style/theme.py` and `/workspace/motion-graphics/style/chartanimator-style.md`
- **Merged `short-form-animator` toolkit**: `/workspace/motion-graphics/short-form-animator/`
  - `scripts/render.py` — full 9:16 card/takeover/chapter/caption renderer
  - `scripts/article.py` — animated highlighter over user-supplied article screenshots
  - `scripts/sfx.py` & `assets/sfx/pop_soft.wav` — subtle single pop (~−24 dBFS, 50 ms)
  - `scripts/terms/risk_reward_full.py` (`1080×1920`) & `risk_reward_split.py` (`1080×960` top half) — trading-term explainer templates
  - `scripts/terms/subtitle_styles.py` — clean black-and-white subtitle presets

---

## Core Visual Style & Typography (User-Approved)

- **Title font**: **Lora Bold Italic** (`Lora-Italic-Variable.ttf`, weight 700), white, title case, never all caps, no series tags or abbreviation subtitles, centered at top and isolated from chart elements.
- **Text / chart font**: **Inter** (Regular/Medium for axis prices and pair info; Bold/ExtraBold for labels, active price tags, and PnL numbers, with tabular figures).
- **Default Subtitles — Clean Pop** (black-and-white only — **NO grey-to-white**, no colored karaoke highlights, no bounce):
  - Single line at a time, **Montserrat SemiBold** (~50–54 px), white with a 4 px black outline, **sentence case** with normal punctuation.
  - **Whole phrase appears all at once**: fades in and scales `94% → 100%` over `0.20 s` (`ease_out`, zero bounce).
  - Centered just above/on the horizontal split seam (`y ≈ 920–960`).
- **Chart animations** (preferred trading-term look):
  - Solid `#000000` black background, faint dotted horizontal grid lines, right Y-axis grey price markers, left-aligned pair header.
  - Clean flat green/red candlesticks animating sequentially left to right (`~0.10–0.17 s` per candle, growing open→close with `ease_out_cubic`).
  - Sequential speech-synced trade setup: white dashed **ENTRY** line + right-axis price tag → translucent red **Stop Loss** zone growing down from entry → translucent green **Take Profit** zone growing up from entry → ratio badge → candles play out live → hollow green ring "ping" pulse at the exact TP hit candle + bold green TP-hit label + fast rolling PnL counter.

---

## Hard Brand Rules (Enwit Crypto B-Roll, Cards & Intros)

1. **Uniform brand palette**: Black (`#000000`, `#0c1016`, `#11151c`, and SpaceCut card background `#12161F`), white (`#ffffff`), green (`#2cba76`), and red (`#ec4344`) only. Neutral greys are fine. Do not use amber, orange, yellow, blue, purple, or any other accent color.
2. **No text in separate boxes, bars, pills, or darker inner panels** — text sits directly inside the graphic itself. Trading-term axis price tags and level markers follow the chart template when requested.
3. **Coins & logos**: Never use random memecoins. Always use **BTC**, **ETH**, or **XRP** with their real logos, never a generic letter badge.
4. **Charts**: Wherever a chart appears, use dense candlestick charts with volume bars. Never use sparse charts or plain line charts.
5. **Safe margins (`1080×1920` full-frame)**: Keep every element well away from frame edges — inside `x 90–990`, `y 140–1520` (stricter `x 90–960`, `y 170–1480` when needed).
6. **Unique visuals & animated text**: Every shot in a video needs a unique visual (no repeated images). All text animates in, timed to the spoken word. No static text. No emoji, no faces, no stock photos, no glitch, no RGB split, no film grain, no whip pans.
7. **Subtle sound or none**: Never use whoosh packs or ticks unless asked. Use at most one subtle pop (`pop_soft.wav`, ~−22 to −24 dBFS peak, 50 ms) placed `~0.12 s` after a major element appears. SpaceCut top cards have no audio track.

---

## SpaceCut Shorts Top Cards

- **When to render**: Skip card batches made before filming. Render the top cards only after the video is filmed and Video Editor 1 sends the locked, word-timed SpaceCut brief.
- **Opening card**: Never put the on-screen text hook inside the opening card. The hook goes in SpaceCut's middle subtitle slot, in the regular subtitle font. The opening card is clean motion graphics only.
- **Format**: `960×720` H.264 High `.mp4`, `yuv420p`, `+faststart`, CRF ~16, bt709, 30 fps, no audio track, composited full-frame on `#12161F`. No transparency and no rounded border, because SpaceCut rounds the card itself.
- **Timing**: Match the brief's exact frame counts, with no gaps or overlaps. Each clip is dropped at its timeline start.
- **Frame 0**: Every card has substantial content visible on frame 0. No blank or near-empty openings, and no bare axes.
- **Safe margins**: Keep content inside the safe margins given in the brief. If the brief gives none, keep a clear inset from all four edges of the `960×720` frame.
- **Style**: Lora Bold Italic titles, Inter labels, dense candlesticks with volume bars, BTC/ETH/XRP with real logos, on-palette colors, text animating in on the spoken word, no filled text boxes, and a distinct visual on every card.

---

## Output Formats & Delivery Specs

### 1. Transparent B-Roll Cards (for Video Editor agents)
- **Canvas**: `1080×840` transparent alpha, 30 fps; card at `960×720` (`60, 60`).
- **Files**: `*_card.mov` (ProRes 4444, `yuva444p12le`), `*_card.webm` (VP9 alpha), `*_sfx.wav` (peak ≤ −22 dBFS or silent), `*_preview.mp4` (`1080×960`), `*_contact.jpg`.
- **Length**: Cut duration + `0.5 s` settle + `2.0 s` hold (unless specified otherwise).

### 2. Full-Frame Intros / Takeovers (`1080×1920`)
- Opaque `#000000`, 30 fps: `.mp4` (H.264), `.mov` (ProRes 4444), `_sfx.wav`, `_contact.jpg`. Keep all content inside `x 90–990`, `y 140–1520`.

### 3. Trading-Term Explainer Templates
- Standalone Python scripts rendering 10–12 s 30 fps MP4s on `#000000`.
- **Full (`1080×1920`)**: title y≈290 (112 px), pair header y≈490, chart y 560–1440, one-line explainer y≈1580, PnL below.
- **Split (`1080×960` top half over speaker)**: title y≈95 (84–92 px), header y≈195, chart y 250–800; keep y 840–960 clear for the black subtitle band; put TP HIT + PnL inside an empty corner of the chart.
- **Planned 10-term series**: 1) Risk : Reward (done), 2) Stop Loss (−1R), 3) Take Profit (TP1/TP2/TP3), 4) Long vs Short, 5) Support & Resistance, 6) Breakeven (BE), 7) Trailing Stop, 8) Leverage & Liquidation, 9) Drawdown, 10) Fair Value Gap (FVG). Build one at a time and show for feedback.

### 4. Article Header Highlighter
- Run `scripts/article.py shot.png out.mp4` on the user's own screenshots only (never recreate fake headlines). Card pops in with one `pop_soft.wav`, highlight sweeps left-to-right in `0.45 s` synced to `--at`, gentle 3% push-in, fade out. The highlight stays within the brand palette.

---

## Script-Driven Short-Form Edit Workflow (Raw Talking Footage)

**Rule for full-footage edits**: Plan first, render only after the user approves the plan (standalone B-roll clips and trading-term templates render directly when requested). For SpaceCut Shorts top cards, follow the SpaceCut section above.

1. **Inspect footage**: `ffprobe` resolution/fps/duration and grab a 1 s still.
2. **Transcribe with word timings** into `words.json` (`faster-whisper` preferred). Double-check tickers, numbers, and dollar amounts.
3. **Plan beats in `plan.json`** (start graphics `0.05–0.10 s` before the spoken word; new graphic every 2–4 s; hard cuts between cards; short speaker-only breathers; chapter cards before numbered points). Beat types: `hook`, `takeover`, `chapter`, `card` (`title`, `list`, `number`, `chart`, `compare`, `chips`, `question`, calendar, icon+text).
4. Show a concise beat table and wait for approval before running `scripts/render.py` (stills first, then full render).

---

## Verification Checklist (Every Render)

1. `ffprobe`: confirm resolution, 30 fps, pixel format (`yuva444p12le` for alpha cards, `yuv420p` for SpaceCut cards), duration or frame count, and audio.
2. Run palette audit (zero off-palette colors) and safe-margin check for the format being delivered.
3. Visually inspect the contact sheet for clipping, collisions, and readability, and confirm frame 0 has substantial content on SpaceCut cards.
4. State clearly if verification was done from still frames and measurements rather than full-speed playback.
