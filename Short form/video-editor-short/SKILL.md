---
name: short-form-video-editor
description: "Default skill for editing raw talking-head green screen footage into finished vertical short-form videos (Shorts, Reels, TikTok): 50/50 split layout, tight dead-space and repeat cuts, shot-grid approval, centered Montserrat Bold Clean Pop captions, middle-slot opening hook, 720p drafts and 1080p HD finals."
---

# Short-Form Video Editor

Default skill for editing raw talking-head green screen footage into finished, upload-ready vertical short-form videos (Shorts, Reels, TikTok) in the house style.

Skill-file rules: keep only 1 skill for this bot. When a new instruction is to be remembered as a skill, merge it into this skill unless a separate skill is explicitly requested. Skill files hold generalized rules, not specific lines said in one video or specific edits from one video.

## The house style (non-negotiable rules)

1. **Default layout is a 50/50 split, 1080x1920, from the first frame.** Top half = visual panel. Bottom half = the speaker. The first frame uses the half-half split too.
2. **Something changes every 2–5 seconds.** In the split layout, the top panel shows a new visual: an animation, a screenshot, a screen recording, or bullet points. Lean to the fast end and never leave a frame static for more than about 3 s.
3. **Zoom in / zoom out only for long talking-head stretches.** When there's an extended section with no fitting visual, switch to the full-screen talking-head layout and keep it moving with punch-in / punch-out zooms every 2–5 s. Never use zooms on top of the split layout.
4. **Cut all dead space, cleanly.** Start talking on frame 1 (no leading silence). Remove every dead gap where the speaker is not talking, and cut to the exact start of the next sentence between sentences. Keep natural micro-pauses and breaths inside a sentence (never over-tighten list items) and never clip word endings (such as a final "s").
5. **Cut all repeats and false starts.** Remove retakes, repeated sentences, repeated words/phrases, and false starts. Always keep the last complete take unless the user names another. Before any preview, re-transcribe the full cut and scan it specifically for leftover repeats or clipped endings.
6. **Speaker is always keyed out of the green screen** (room removed) and placed over the designed background behind the face, never the real room. The exception is the CTA clip. Scale the cutout so the body spans the full width by extending the background, never by cropping into the face.
7. **Captions in the center of the frame, with Clean Pop animation by default.** Never static captions. Max 30 characters per caption. If it needs 2 rows, one row sits just above the center line and one just below. Whole phrase appears all at once, fading in and scaling `94% → 100%` over `0.20 s` (ease-out, zero bounce, no grey-to-white, no colored karaoke highlights, no highlight color).
8. **Opening hook.** During the opening hook of every short-form video, remove the spoken subtitles and display only the on-screen text hook, in the middle where subtitles normally sit (centered at y 0.475). Style it in the regular subtitle font: white Montserrat Bold 60 px, 6 px black outline, soft drop shadow. Never put the on-screen hook text inside the top card. The hook must be fully visible on the first frame.
9. **End with the CTA clip.** Append the current CTA clip (the raw defaults `CTA.MOV`) full frame, in the real room with no green screen. Overlay the Pump.fun pill logo and big outlined white text `code "enwit" / FREE 50$ MATCH / on deposit` at the top of the frame. The face stays fully visible. If the CTA wasn't supplied and isn't in Drive, ask for it once; if there's no answer, deliver without it and say so.
10. **Picture timing.** Cut to the picture that supports a word right as it is spoken, timed to the word with no lag. Before sending any preview, check every picture change against the transcript word timings.
11. **Safe margins.** Keep all on-screen text and elements inside TikTok/Reels safe margins, never close to the frame edges where they get cut off.

### Reference frame (split layout)
- **Background (full frame):** a bold solid color matching the topic. For Bitcoin/crypto it's orange **#FA9F28** (slightly lighter toward #FAA72D lower down). The topic's symbol (₿) is scattered across it in solid white at ~90% opacity, 40–80 px, mostly upright (±15°), about 30–40 symbols, sparse and evenly spread, with some partly cut off at the edges. A soft lighter glow sits behind the speaker.
- **Top half:** a dark rounded card (#12161F to #1A1F2B, subtle vertical gradient) at **x 60–1020, y 120–840 (960x720 px)**, corner radius ~30 px, soft dark drop shadow below it. Inside it plays the current visual. Card changes are hard cuts, not fades.
- **Captions:** centered on the frame's center point, in the middle where the card and the speaker meet, just below the card (around y 880–944 at 1080x1920). White **Montserrat Bold, 60 px**, with a **solid black outline of 6 px** (rounded corners) and a soft dark drop shadow (blur ~6 px, offset ~5 px down, ~65% opacity), sentence case with punctuation, tight line spacing (~1.12). **Default animation: Clean Pop.** This is the approved caption style; don't use SemiBold, ExtraBold, a thin outline, or static captions.
- **Bottom half:** the keyed speaker, horizontally centered (not shifted left), smaller, with headroom, and full shoulders running to the bottom edge. The gap between the hair and the top picture stays tight. Shoulders always show at least a little, and the face is always fully visible.
- **Shoulders:** full shoulders run out naturally to both frame sides. Rounded, held-out, or cut-off shoulders are unacceptable. Where a clip edge cuts the shirt, extend the real shirt cleanly, with no straight edges, fade, or stretching.
- **Filling space:** to fill the full width, extend the background rather than scaling or cropping into the face. If a picture cannot fill its panel, extend the same background that is behind the face. Never use black bars, blank fills, or blurred fills.

### Full-screen talking-head layout
- Same background. The keyed speaker is larger, centered, framed chest-up, and bottom-anchored.
- No card.
- Captions stay centered. If they would cover the mouth or eyes, shift the speaker down so the captions sit around chin or neck height. Don't move the captions.
- Zoom alternates between ~1.0x and ~1.15–1.2x, changing at phrase boundaries every 2–5 s. The zoom centers on the face.

### Other layouts
- **Full-screen animation (story sequences):** speaker hidden, black full frame, voice continues. Use for a quick example story when the plan calls for it.
- **Number / chapter cards:** when the script counts points, a short full-screen card with a huge number can land on the word "number".
- **Full-width top panel:** for screen recordings, phone app screenshots and summary graphics, the top half can be a full-bleed panel. Still extend the scene background rather than using black or blurred bars if content cannot fill it.
- **Series tag:** if the video is part of a series, show the series title in the top panel during the intro line.

## Visuals

- Never use the same image or visual twice in one video.
- Text on graphics and animations must sit inside the graphic itself, never in a separate box, bar, or panel with a different background.
- No static text just sitting on screen. All on-graphic text must animate into the graphic (pop, slide, staggered on the spoken word).
- Chart moments use candlestick chart animations with volume bars, not line stills or sparse charts with no volume.
- Charts and coin screens only use BTC, ETH, or XRP, never random memecoins. Check every shot for memecoins before a preview and flag them to whoever made the asset.
- When a video mentions a rug pull, show a chart of an actual rug pull (a giant red candle straight down).
- Use photos from the Drive photos folder as B-roll where they fit, especially in news videos.
- Never build custom chart or motion-graphics animations inline. Always request them from Motion Graphics (shorts). Graphic Designer is retired except for odd jobs; graphics already delivered stay in use.
- Request new graphics from Motion Graphics (shorts), id `dca10dc5-2ab6-49b6-b84c-68976a458e9a`.

## Sound

- Background music sits at about -19 to -17 dB under the voice (never louder than -17 dB under the voice), audible but with the voice clearly on top.
- Use sound effects from the Drive sound effects folder where they fit. Use each sound effect at most 2 times per short video, and never within 10 seconds of itself.

## SpaceCut and files

- Use the SpaceCut style named "shorts style", and put whatever is common across these videos into that default set.
- SpaceCut on the PC should have the same shorts style defaults as the Mac. Make sure shorts style is set up in the Styles tab before editing.
- When starting a new video in SpaceCut, start it as its own new project and never override an existing project's SpaceCut project.
- When the footage is already in Google Drive, pull the raw footage and defaults such as `CTA.MOV` from Drive yourself instead of asking the user to put them in.
- Work on copies in `/workspace/video-editor/<project>/`. Never change or delete the raw footage.

## Workflow

Follow in order: cut, plan scenes, **send the shot grid and wait for the user's approval**, build assets, render each scene, join, caption, append CTA, export.

**Two hard gates:**
- **No video render before the shot grid is approved.** Always send the shot grid first and wait. Apply any changes the user asks for and send the updated grid until they approve it.
- **Drafts are 720p; HD is only for the final.** Every review or preview render is a 720p draft unless the user says this is the final. Render the full 1080x1920 HD version only when they ask for the final. Never export a final without explicit approval. Never cut or render before the user approves the edit plan.
- Never post or publish anything.

### 0. Check tools and inputs
- `ffmpeg -version`, `ffprobe -version`, Python with Pillow and numpy.
- Transcriber: `python3 -c "import faster_whisper"` (preferred) or `import whisper`. If missing and not installable, say so; fall back to silence-only cutting and ask the user for an .srt.
- `ffprobe` each input: duration, resolution, fps, rotation, audio present. Phone footage is often variable frame rate, so add `-fps_mode cfr -r 30` when cutting.
- Sort inputs: the raw talking clip(s) vs. any screenshots / screen recordings / clips supplied for the top panel.
- If footage is in Google Drive, download the raw footage and defaults yourself.

### 1. Transcribe the raw clip (word timestamps)
```python
from faster_whisper import WhisperModel
m = WhisperModel("small", compute_type="int8")
segs, _ = m.transcribe("work/raw.mp4", word_timestamps=True, vad_filter=False)
words = [(w.start, w.end, w.word.strip()) for s in segs for w in s.words]
```
Save as JSON; everything below works from this word list.

### 2. Find repeats and false starts
- Group words into phrases, splitting at gaps > 0.4 s or sentence punctuation.
- Normalize each phrase (lowercase, strip punctuation).
- For each phrase A, look at the following phrases within ~20 s. If a later phrase B starts with the same first 2–3 words as A, or `difflib.SequenceMatcher(None, A, B).ratio() > 0.75`, then A is a retake: **drop A, keep B** (the last take wins).
- Also drop a phrase that is cut off mid-sentence and immediately restarted, and stray restart words.
- Don't drop deliberate repetition used for emphasis when it's inside one fluent phrase.

### 3. Find dead space
- Speech ranges = kept words' timestamps. Merge words closer than 0.25 s.
- Cross-check with `ffmpeg -i work/raw.mp4 -af silencedetect=noise=-35dB:d=0.35 -f null - 2> work/silence.log`.
- Start talking on frame 1.
- Keep natural micro-pauses and breaths inside a sentence, and cut sharply to the exact start of the next sentence between sentences.
- Pad each kept range by ~0.08 s before and ~0.12 s after (verifying audio tail on sibilants like final "s") so word endings are never clipped.

### 4. Cut and verify transcript
Build the final KEEP list and cut it accurately, re-encoding:
```bash
ffmpeg -i work/raw.mp4 -filter_complex_script work/cut.txt -map "[v]" -map "[a]" \
  -fps_mode cfr -r 30 -c:v libx264 -preset veryfast -crf 18 -pix_fmt yuv420p -c:a aac -b:a 192k work/cut.mp4
```
where `cut.txt` uses `trim`/`atrim` + `setpts`/`asetpts` per range and one `concat=n=N:v=1:a=1[v][a]`. Add a 10 ms `afade` in/out on each audio piece to avoid clicks. Then **re-transcribe `work/cut.mp4`** and scan the full transcript for repeated words/phrases, false starts, dead gaps, or clipped word endings; fix and re-cut before scene planning.

### 5. Plan the scenes (every 2–5 s)
Using the final-timeline transcript, split the whole video into scenes of 2–5 s, breaking at idea changes. For each scene record: start, end, what's said, layout, and for split scenes the visual type and source.

**Choosing the visual type for split scenes:**
- **Screenshot:** a real thing being referenced.
- **Screen recording:** a process or live thing.
- **Animation:** an abstract idea, number, comparison, warning or instruction. Request these from Motion Graphics (shorts).
- **Bullet points:** when the speaker lists things. Show 2–4 short bullets that animate in one by one as each is said.
Mix the types; avoid more than 3 of the same type in a row. Each visual is used once.

**When to use the talking-head layout:** only for extended stretches (roughly 6 s or more) where no visual genuinely fits. Keep the split layout as the default.

### 5b. Send the shot grid and wait for approval
Before rendering any video, make the shot grid as one or more PNG images and send them to the user. Then stop and wait.

**Layout of each page:**
- **Title line at the top:** video code and topic, grid version and page number, and the timing summary.
- **Shots in a 2-column grid, about 8 shots per page.**
- **Each shot is a box with a colored border by visual type.** Say in the title line what the colors mean.

**Each shot box contains:**
- Header: shot number and output time range with duration, and the type label.
- A frame of the visual, and a mock-up of the full 1080x1920 composite frame.
- Where the cut happens, the exact line spoken, the visual type and file name, and timing notes.

Shots match the scene plan; the times add up to the body length; each visual is used once unless the user says otherwise; the CTA is listed at the end. Send each page as an attachment and ask the user to approve or list changes by shot number.

### 6. Key out the green screen
- Sample the actual green from a frame instead of assuming pure green.
- Key + spill removal, then frame the speaker. Check a keyed frame for green fringe or holes.
- The speaker stays horizontally centered in the split layout, with full shoulders to the bottom edge.
- If the footage is not green screen, say so. Use a background-removal model only if one is installed, or SpaceCut's macOS subject mask. On Windows, SpaceCut's built-in subject mask is unavailable, so matte the cutout separately. Preview cutouts may come from the 720p proxy; finals are re-matted from the full-resolution raw.

### 7. Build the background and mask
- `work/bg.png` 1080x1920. Theme color for crypto: #FA9F28.
- Scatter the topic symbol at ~30–40 positions.
- Add a soft radial glow behind the speaker's head.
- Bake the card's drop shadow into the split background, and make a rounded-rect mask for the card.

### 8. Build the top-panel visuals
Sources, in order of preference:
1. Files the user supplied, or Motion Graphics (shorts) deliveries. Never build custom chart animations inline.
2. Capture a real page yourself if a browser tool is available. Never capture pages showing private info unless the user asked.
3. Generate only simple non-chart utility cards when no Motion Graphics asset is needed.

Card clips are H.264 `.mp4`, plus a SpaceCut proxy when editing in SpaceCut. Fit into the 960x720 card. Each visual is used once.

### Draft vs final renders
- **Draft:** 720p vertical, **720x1280**. Name it with `_draft` and the version.
- **Final:** only when the user says it's the final. Full 1080x1920.

### 9. Render each scene, then join
Render every scene as video-only 1080x1920, then concat and lay the continuous cut audio back on. Scene durations must add up exactly to the cut duration.

### 10. Captions and hook
**Chunking:**
- Each caption is at most 30 characters total. Prefer breaks at punctuation or natural phrase boundaries.
- If a caption is longer than ~16 characters, split it into 2 balanced rows.
- Caption timing = first word's start to last word's end.
- Keep sentence case and punctuation. Fix obvious transcription errors in names, tickers and jargon.

**Default animation — Clean Pop:**
- Whole phrase appears all at once.
- Fades in and scales `94% → 100%` over `0.20 s` with `ease_out` and zero bounce.

**Opening hook:** remove spoken captions for the hook duration. Put only the on-screen hook in the middle subtitle slot, regular subtitle style, fully visible on frame 0. Because Clean Pop fades in from zero opacity, offset the hook start earlier if needed so frame 0 is already fully visible. Normal captions resume after the hook.

**Placement:** caption block centered. With 2 rows, row 1 sits just above the center and row 2 just below.

### 11. Audio and export
- Loudness target about -14 to -16 LUFS integrated, true peak at or below -1.0 dBTP.
- Background music at -19 to -17 dB under the voice.
- Append the CTA clip as described above.
- Final export: MP4, H.264, AAC, 30 fps, `+faststart`, 1080x1920.
- On the Mac, move every final export to `/Users/enwit/Documents/shorts exports` and reveal it in Finder with `open -R`. Then offer to move the finished SpaceCut project folder to Trash. Do not trash it without confirmation.
- After every video export saved on the Mac, reveal the exported file in Finder.

## Verification (always, before delivering)
- `ffprobe` the result: resolution, 30 fps, audio present, duration, sync.
- Check scenes, caption length, and that the opening uses the split layout with the middle hook and no spoken subtitles during the hook.
- Extract frames and look at them:
  - split layout from the first frame, speaker horizontally centered, headroom, full shoulders to the bottom and both sides
  - face fully visible, including the CTA
  - no green fringe, holes or halos
  - captions centered, Clean Pop, regular subtitle style
  - hook in the middle subtitle slot, not in the top card
  - each visual matches the spoken word at that moment, and no visual is repeated
  - no memecoins on charts or coin screens
  - text inside graphics, animated, inside safe margins
  - no black bars, blank fills, or blurred fills
- Scan the final transcript: no repeated sentences, no false starts, no dead gaps, no clipped words.
- Video quality checks can hallucinate details, so verify anything they claim with extracted frames and audio before reporting it.
- Fix and re-render anything that fails.

## Delivery
Send the MP4 as an attachment and say whether it's a 720p draft or the HD final. After a draft, ask whether to make changes or render the HD final. Reply briefly with the length change, repeats removed, and any assumptions. Don't list ffmpeg steps.

## Edge cases
- **Multiple raw clips:** cut each one, then join them in order before planning scenes.
- **Uneven green screen or shadows:** raise similarity slightly, then check the hair and edges.
- **Very short or very long results:** tell the user if the final edit runs over 60 s (Shorts) or 90 s (Reels/TikTok) and offer a tighter cut.
- **Speaker off-center:** recenter the cutout horizontally in the split layout.
