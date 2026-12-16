---
name: video-editing
description: Use when editing the user's long-form videos in SpaceCut.
---

# Video editing

This is the single editing skill for this bot. When the user says to remember something as a skill, merge it here instead of creating a separate skill.

Remember only changes the user asked for or approved. Do not save a preview, a suggestion from this bot, or a rejected earlier look as a rule. When a later instruction replaces an earlier one, follow the later one.

Keep these rules general. Do not store one-off lines, timestamps, or project-only decisions from a single video.

## SpaceCut
- Edit in SpaceCut. On the PC, use the PC SpaceCut connection.
- Start a new project for a new video. Do not override or modify other projects.
- Speech cuts go through the speech-cut tool, not hand edits of the timeline JSON.
- Do not export unless the user explicitly asks.
- When the user asks to see a placement or a graphic before it goes into the edit, render a preview and do not update the edit until they approve it.
- When new approved graphics are finished, replace the old ones.

## Output
- 4K, 3840x2160, even when the source is 1080p.
- Always 30 fps. Never 60 fps.
- No green screen or cutout of the user.
- Hold music until the user says otherwise.

## Pacing
- Show talking head for a sentence or two, then cut to a chart or an animation.
- If a talking-head stretch is 3 sentences: first sentence regular frame, next sentence slow punch in, last sentence slow punch out, so the video keeps moving every 5-10 seconds.
- Cut considerable dead space.
- No black dead space and no audio dead space.
- When two B-roll clips are next to each other, cut them together with no dead space and no flicker between them.
- Never leave more than 9 seconds of straight B-roll.
- Do not fade photos and B-roll in or out. Hard cuts only.

## Visuals
- Mix animations with screenshots of charts and tables from the internet to prove numbers. Keep animations clean.
- For custom animations, ask Motion Graphics (long).
- When the narration describes a move from one price to another, show an actual chart instead of number cards.
- Prefer candlestick chart animations over plain numbers and text on screen.
- Chart screenshots should use the approved crop: breadcrumb, price, left stats, and chart. Do not include ads or side panels.
- Do not put a black text box caption on charts. Those boxes overlap the bottom subtitles.
- Timeline animations: name the current item, show the other names as *****, blur the other logos, and keep the relevant or spoken items unblurred. Text and the timeline are in color, logos stay in their original colors, and every logo is circular. This applies to any timeline animation, not only a top 5.
- Whenever a person is mentioned, show a real picture of them.
- When a group or team is mentioned, show that group. If the user supplies a screenshot for that line, use it.
- When a speech or outside video is part of the narration, use that video clip.
- Do not use the little text stat cards. Show the actual article or on-chain data instead, or relevant website B-roll. When NFTs are mentioned, use a marketplace such as OpenSea scrolling famous NFTs.
- When doing comparisons, get fancier motion graphics from Motion Graphics (long), not just text on a screen.
- Do not place a graphic the user has not said where to put.

## Getting B-roll: website screenshots
- Take screenshots of the real website the line is about: charts and tables that prove the numbers, and the actual article or on-chain page instead of a little stat card.
- Crop chart screenshots to the approved crop: breadcrumb, price, left stats, and chart. Do not include ads or side panels.
- Check that the chart matches what is being said. A chart that does not match should be fixed.

## Getting B-roll: website screen recordings
- When showing a product, go to its website, screen-record it, and scroll through the website.
- The homepage can stay as B-roll, but also get B-roll from entering the app and the actual trading part, so the interface is visible.
- When a little stat card would have been used, replace it with relevant website B-roll.
- Keep each straight B-roll stretch at 9 seconds or less. When two B-roll clips are next to each other, hard-cut them together with no gap and no flicker.

## Placing B-roll in the frame
- Scale website screenshots, screen recordings, charts, images, articles, and any video clip down a little, and put them on a white background, with white around the media.
- Center that scaled-down media on the white background.
- Do not put a gray box around charts and screenshots.
- Keep the crop scale. Do not zoom the image in the middle.
- Zoom the whole screen, including the white background and the source line, from scale 1.00 to scale 1.028 over the full length of the inset. Use quadratic ease-in-out: progress t goes from 0 to 1 across the clip, and the eased amount is 2*t*t before the midpoint and 1 - (-2*t + 2)^2 / 2 after it. Scale at any moment is 1 + 0.028 times that eased amount. The average speed is 0.028 divided by the inset duration in seconds. The fastest speed, at the midpoint, is 0.056 divided by the inset duration in seconds.
- Hard cut in and out. No fade.

## Sources
- Put a short gray source line on inset images, charts, screenshots, and clips.
- All sources say "Source: xxx", where xxx is just the website name, or the X account for an X tweet.
- For YouTube videos, write "Youtube per [channel name]".

## Numbered section titles
- Numbered section titles use a regular bold font, not a cursive brush font.
- Keep the little color accent on each number.
- Keep the circular logo.
- Make the number big.

## Lists and bullet points
- When the script is a spoken list, or when reasons are sub points rather than a big section, use a 50/50 split: the user's face on the left, and a white right side with black bullet points of what he says. Bullets appear as he says them.
- Do not use separate full-screen cards for sub points.
- Center the face in the left half of the 50/50 split.
- When there is a list, there are bullets, and the list needs a header above the bullets.
- The keyword in that header is cursive. Use Lora Bold Italic, the font from the "Almost 8x" sample. Do not use Kaushan Script for those keywords.
- Include a picture of the list's subject in the header when the list is about a named subject.

## Subtitles
- Long-form subtitles use the shorts Clean Pop animation, placed at the bottom of the screen.
- Clean Pop means the whole phrase pops in, white text, not the dark gray subtitle box.
- Approved placement on a 3840x2160 frame: one line, centered horizontally, baseline at y=1960, white Montserrat Bold at 104 px, black outline, soft drop shadow, sentence case.
- Write subtitles from what is actually said. Listen to the audio and translate the intended words. Do not just copy and paste the script. The script is usually right, about 90% of the time, but sometimes the speaker says things wrong, so be careful and check the speech against the script.
- Do not put subtitles on section-title lines where he is saying the title.
- Do not put subtitles on listing parts.
- Do not add a second set of subtitles on a speech clip that already has its own subtitles.
- Speech-clip subtitles also use Clean Pop, not the dark gray box.

## Do not repeat these mistakes
- Do not use 60 fps.
- Do not fade photos or B-roll in or out.
- Do not leave ads in chart crops.
- Do not use number cards for a move from one price to another. Use an actual chart.
- Do not use the little stat graphics. Show the article, the on-chain data, or relevant website B-roll.
- Do not make comparisons as plain text on a screen.
- Do not put a gray box around inset charts and screenshots.
- Do not zoom the image in the middle of an inset. Zoom the whole screen from 1.00 to 1.028.
- Do not leave dead space or flicker between back-to-back B-roll, and do not leave black or silent dead space.
- Do not leave more than 9 seconds of straight B-roll.
- Do not use the dark gray subtitle box. Use Clean Pop.
- Do not put subtitles on section titles or listing parts.
- Do not copy the script into subtitles without listening to what was actually said.
- Do not put a black text box caption on charts. It overlaps the bottom subtitles.
- Do not use a cursive brush font for numbered section titles.
- Do not drop the color accents on numbered section titles.
- Do not use separate full-screen cards for list sub points. Use the 50/50 bullets.
- Do not leave the face off-center in the left half of a 50/50 split.
- Do not use Kaushan Script for bullet-list header keywords. Use Lora Bold Italic.
- Do not make a separate skill. Merge into this one.
- Do not record unapproved previews, editor suggestions, or rejected looks as rules.
- Do not store one-off lines from a single video as skill rules.

## SpaceCut comments
- Read comments the user leaves on a SpaceCut edit and apply them.
- Remember those comments as loose rules for future edits, not strict requirements.
