# THE SILENT TOWN — Roblox Animation Project

## Cast Assets (9 images)
- assets/milo_turnaround.png
- assets/milo_expressions.png
- assets/woman_turnaround.png
- assets/woman_expressions.png
- assets/man_turnaround.png
- assets/man_expressions.png
- assets/kid_turnaround.png
- assets/kid_expressions.png
- assets/listener_turnaround.png

## Audio
- audio/numbers.mp3
- audio/pesadillas.mp3

## Master Prompt
See PROMPT.md for the full Claude Code instructions.
You are building a complete 70-second vertical Roblox-style viral animation titled "THE SILENT TOWN" inside the folder `Silent-town/`.

TECH RULES:
- Use Python 3 + Pillow (PIL) + numpy + ffmpeg ONLY. Do NOT use opencv or moviepy.
- Output final video: `Silent-town/out/silent_town_final.mp4` (1080x1920, 30fps, H.264 + AAC audio).
- Do not ask questions. Make sensible defaults and build everything end-to-end.

STEP 1 — AUTO-DETECT & RENAME IMAGES:
Scan `Silent-town/` for all image files (.png/.jpg), including randomly named files like `file_00000000...png`. Visually/keyword-detect and copy them into `Silent-town/assets/` as:
- `milo_turnaround.png` (4 views: boy, brown messy hair + cowlick, mustard hoodie, teal one-strap backpack, orange earplugs on white cord)
- `milo_expressions.png` (3x3 grid: Neutral, Curious, Uneasy, Shock, Terror, Shush, Determined, Grief, Relief)
- `woman_turnaround.png` (4 views: elderly woman, pink floral nightgown, gray bun, 3 curlers)
- `woman_expressions.png` (3x3 grid: Blank Smile, Side-Eye, Blink, Head Tilt, Wide Stare, Tight Grin, No-Face, Scream, Confused/Unfrozen)
- `man_turnaround.png` (4 views: elderly man, blue striped pajamas, gray side hair, white mustache)
- `man_expressions.png` (3x3 grid: same 9 faces)
- `kid_turnaround.png` (4 views: small child, pale yellow pajama body, brown hair)
- `kid_expressions.png` (3x3 grid: same 9 faces)
- `listener_turnaround.png` (4 views: tall pitch-black faceless creature, bat ears, 3 claws, blue rim light, dark charcoal bg)
If any file is missing, log it and continue with available assets.

STEP 2 — ASSET PROCESSING:
- Turnarounds = 4 views left-to-right: Front, 3/4, Side, Back.
- Expression sheets = 3x3 grid. Crop out the black text label pill at the bottom of each cell.
- Remove flat gray/charcoal backgrounds using corner flood-fill + soft alpha feathering. For Listener (charcoal bg), remove only outside contour so black body stays intact.
- Composite cropped expression heads onto turnaround bodies aligned to head anchor.
- Create 7 nightgown color variants for woman: pink, lavender, mint, pale_yellow, light_blue, cream, dusty_rose (hue-shift pink gown pixels only).
- Scale Kid to 0.7x normal size. Scale Listener to 1.8x–2.1x normal size.
- Listener states (procedural on sprite):
  * Dormant: opacity 0.35, faint blue rim glow 8px
  * Approaching: opacity 0.75, rim glow 14px, static particles 22
  * Listening: opacity 0.95, rim glow 22px, head tilt +16 deg, ears forward, static 45
  * Feeding: opacity 1.0, rim glow 34px, arms/claws forward, static 120
  * Caught: head recoil -38 deg, ears splayed, rim glow 0, 1-frame blue flash
  * Ear twitch: quick 0.14s 18-deg ear snap on SFX cues.

STEP 3 — ANIMATION STYLE (Roblox viral rules):
- Frozen NPCs: zero idle sway, completely still.
- Rigid stepped walk: 10 discrete steps, 0.18s apart, no easing.
- Group blink: all visible neighbors blink together for 0.08s.
- Head snap: 0.04s (1 frame) instant snap toward sound/camera.
- Zoom punch: 100% -> 108% over 0.1s on scares.
- Camera push-in: slow 1.04x over 4–6s.
- Screen shake: +/-6px for 0.6s on glass shatter, scream, feeding.
- Color grade: 0–20s dusk cool blue (multiply 0.88,0.93,1.05); 20–60s deep night (0.72,0.80,1.0) + vignette; 60–70s dawn warm (1.08,1.0,0.92).
- Captions: bold white sans-serif, 4px black outline, centered lower-third, pop-in 0.9->1.0 over 4 frames.

STEP 4 — SCENE TIMELINE (70.0s, 30fps):
- 0.0–2.0s HOOK: black screen 0.3s -> 1-frame white flash -> empty dusk suburban street (procedural blocky houses/road). Milo front view Neutral, frozen neighbors (woman/man/kid Blank Smile) in bg.
- 2.0–8.0s: Milo 3/4 rigid walk, neighbors frozen Blank Smile. Caption: "In this town, nobody makes a sound after sunset."
- 8.0–14.0s: Milo close-up Curious -> Uneasy (sweat). Collective neighbor blink at 11.5s. Caption: "Everyone freezes. Everyone smiles."
- 14.0–20.0s: Interior dinner table + glass + window with 4 neighbors (3 woman clones + man) staring in. Milo Neutral -> Curious. Caption: "I didn't know why... until I knocked over a glass."
- 20.0–24.0s GLASS DROP: 20.3s glass drops and shatters. 20.3–21.1s TOTAL AUDIO SILENCE. 20.4s ZOOM PUNCH + all neighbors snap 1 frame (0.04s) to Wide Stare facing Milo. 21.2s glass shatter SFX + screen shake. 21.3s Milo Shock -> Terror.
- 24.0–35.0s HIDING: Low under-table shot, Milo Terror + tear. Window: 4 woman clones + man creep in rigid 10-step motion, Wide Stare. Caption: "They weren't frozen. They were hiding... from something."
- 35.0–45.0s LISTENER REVEAL: Wide night street. Listener center street end (Approaching -> Listening at 37s, ear twitches at 38s/39s). Foreground: Frozen Kid back view (0.7x) Blank Smile completely still. Flanking woman clones Head Tilt. At 40s reverse crowd close: Harlow lead Wide Stare -> 41.2s 2-frame Head Tilt snap -> 42.0s No-Face for 2 frames. Caption 36–45s: "No eyes. No face. Just ears."
- 45.0–52.0s DISCOVERY: Milo close-up Terror -> Curious looking at earplugs -> Determined. Riser SFX. Caption: "It hunts by sound. So I'll give it something to hear."
- 52.0–60.0s SACRIFICE: Milo center street screaming and banging metal pot (procedural pot + impact rings). Listener charges -> Feeding state. Shake 0.6s. Crowd starts unfreezing (Blink -> Unfrozen).
- 60.0–65.0s CAUGHT: Listener Caught recoil, rim light kills. Neighbors Confused/Unfrozen. Music ducks near silent. Caption: "They woke up the next morning."
- 65.0–70.0s ENDING: Milo close-up Grief + tear -> Relief soft smile. Dawn grade. Caption: "And I never spoke again." Fade to black 0.5s.

STEP 5 — AUDIO:
If `Silent-town/numbers.mp3` or `pesadillas.mp3` exist, mix them per cue sheet:
- numbers.mp3: 0–20s (-10dB), muted 20.3–21.1s, 52–60s (-8dB), 60–65s (-18dB), 65–70s (-6dB)
- pesadillas.mp3: 24–35s fade in to -14dB, 35–52s (-10dB), duck out 52s
If MP3s do NOT exist, synthesize a dark tension bed + all SFX with numpy at 48kHz stereo:
- low sub thump at 0.3s
- total silence 20.3–21.1s
- glass shatter at 21.2s
- footsteps at 38.0s, 39.0s
- metal pot clangs at 53.0s, 55.0s, 57.0s
- riser 45–52s
- soft exhale at 66.0s

STEP 6 — RENDER & EXPORT:
- Create modules: assets.py, bg.py, characters.py, listener.py, captions.py, audio.py, render.py.
- Render preview frames at t = 0.5, 12, 20.4, 30, 40, 48, 55, 61, 67 into `Silent-town/out/preview/`.
- Render final `Silent-town/out/silent_town_final.mp4` and also `Silent-town/out/silent_town_30s.mp4` (first 30s).
- Verify duration 70.0s ±0.2s, 1080x1920, 30fps, audio stream present.
