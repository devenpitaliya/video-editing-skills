---
name: "reel-edit-styles"
description: "15 one-word edit styles for Dev's talking-head reels (liquid-glass, depth-title, kinetic-captions, news-broadcast, ranking-format…); say the style name with a clip to get that look."
---

# Reel edit styles (15 looks)

Use this skill when Dev sends a talking-head clip and names one of these styles ("/liquid-glass", "depth title style", "make it news-broadcast"), or says "all styles" or "show me options". The style list comes from the Arcads "15 Claude edit styles" pack. These are our own rebuilds in the cloud workspace pipeline (Python/PIL + ffmpeg + person matte), not their code.

Shared pipeline: use `talking-head-reel-edit` for ingest, the 4K close-up framing (eyes at about 37%), the u2net_human_seg matte, sherpa-onnx word timing, cutting silences, the room background if wanted, audio matching and loudness at -14 LUFS. This file only defines each style's look.

## Rules for every style
- **Audio:** keep Dev's voice by default. (The Arcads pack outputs silent edits unless told "keep my audio"; we keep the audio unless Dev says otherwise.)
- **Hook text:** one short hook phrase per reel (2-4 words, from his script). Never invent claims or numbers.
- **Face:** keep it clear. Text sits behind his head (on the matte layer) or on his chest.
- **Accent:** one accent color per style, max 2 fonts.
- **Previews:** show 3-4 stills before the full render. For "all", render a 5-6 s sample of each style and send a contact sheet so Dev can pick one.
- **Output:** 1080×1920, 30 fps, under 60 s.

## The 15 styles

**1. liquid-glass: glass captions and a lens**
- Captions sit on frosted glass pills: the background is cropped behind the pill, Gaussian blur of about 22 px, a white gradient at 18% → 6%, a 2 px white border, 28 px radius and a soft drop shadow. A small label pill sits on top ("THE MISSING PIECE").
- A circular glass lens (about 260 px) drifts across key words and magnifies 1.25× with slight chromatic edge refraction.
- Captions are 2-4 words in Inter SemiBold white. Pills slide up 20 px and fade in over 6 frames.

**2. depth-title: 3D words behind you**
- A giant condensed word (Anton/Bebas, white) sits behind his head on the matte layer and fills about 85% of the width.
- It has an extruded 3D depth: 12-20 offset copies, darker toward the back, plus a slight perspective tilt.
- It rises from below his shoulders over 12 frames, with a slow 3% scale drift.
- A small mono caption line at the bottom ("02 — THE MISSING PIECE") and a frame counter in the corner give an editorial feel.

**3. kinetic-captions: word-by-word 3D captions**
- One word at a time in a heavy rounded font in neon yellow-green (#C8FF2E) with a dark 3D extrude, big and stacked over his chest.
- Each word pops with scale 0.6 → 1.1 → 1.0 and a slight random tilt of ±4°, timed to word starts from the transcript.
- The keyword of each sentence is double size.

**4. cinematic-trailer: movie-trailer look**
- 2.39:1 letterbox bars, a teal-and-orange grade, light film grain and a vignette.
- Hard cuts to black between lines, with serif title cards (Playfair, wide tracking) fading in on black for 0.6 s.
- Slow push-ins of 1.0 → 1.08 per shot. A low boom and a trailer riser under the title cards.

**5. neon-outline: neon outline and signs**
- A glowing neon outline traces his silhouette: the matte edge is dilated, stroked 6 px and blurred for glow, in pink/purple or cyan.
- A slight flicker on entry, then a steady glow.
- Neon-sign text (thin outlined font with glow) sits behind him at the top ("SECRET INGREDIENT").
- The background is darkened about 40% so the neon pops. Optional buzz-hum SFX.

**6. glitch-hud: sci-fi HUD and glitches**
- A thin cyan HUD overlay: corner brackets, a face-tracking reticle box (from the face box), small mono labels ("REC", "SCAN 98%", a timestamp) and scanlines.
- RGB-split and block-shift glitch on cuts and keywords (3-5 frames).
- Keywords appear as typed terminal text with a cursor. Glitch SFX on hits.

**7. card-flip-3d: flipping 3D card**
- The video sits inside a rounded card (about 88% width) on a dark background.
- On section changes the card flips 180° around the Y axis (perspective transform over 10 frames). The back side shows a title or key point, then it flips back to him.
- Soft shadow, slight hover float.

**8. infinite-zoom: frames inside frames**
- The frame shrinks into a smaller rounded frame that sits inside the next shot (picture-in-picture recursion).
- Continuous zoom-through transitions: zoom into the inner frame until it fills the screen, about 0.6 s, ease-in-out.
- Used at every section change. A whoosh on each zoom.

**9. ui-depth-reel: floating app windows**
- Floating UI windows (screenshots or recordings Dev supplies, or mock UI Claude draws for generic concepts) hover around him in 3D. Some sit behind him (matte layer), some in front at his sides.
- Parallax drift, soft shadows, a slight perspective tilt, and the window related to the current line comes forward.
- Never use fake brand UI. Use real screenshots from Dev, or clearly generic mockups.

**10. news-broadcast: breaking-news package**
- A lower third with a red "BREAKING" tag plus a headline bar, a scrolling ticker at the bottom, a channel-style bug top-right with Dev's page name, and a LIVE dot.
- The intro is a spinning globe or swoosh sting (0.8 s). Headline bars wipe in left to right.
- He's framed slightly smaller over a blurred studio background. Use a news-sting SFX.
- Never imitate a real channel's logo or name. Use Dev's own brand.

**11. explainer-panel-reel: step-by-step diagram**
- The top half holds a panel with a step diagram (nodes and arrows) that builds step by step as he speaks; the bottom half is him. Or the panel sits beside him on a dark glass card.
- The active step is highlighted and the others are dimmed. All steps stay visible, with no scrolling.
- This is the style already used in the RAG reel.

**12. swiss-grid: Swiss poster design**
- A strict grid on an off-white or bold red background, with his cut-out placed in one grid cell or bleeding across.
- Helvetica/Inter Bold, huge numbers, flush-left text blocks and thin rules.
- Elements snap in on the grid with hard cuts or short slides. Minimal color (black, white, one red).

**13. scrapbook-collage: paper zine collage**
- His cut-out has a white sticker border on a paper texture background, with torn-paper edges, tape strips, hand-drawn arrows and circles, and ransom-note style cut-out letters for the keywords.
- Elements stop-motion in at 12 fps steps with a slight jitter. Paper-rustle SFX.

**14. cutout-grid: pop-art grid of you**
- A 2×2 or 3×3 grid of his cut-out on bold flat color tiles (Warhol style), each tile tinted or posterized differently.
- Tiles pop in sequence on the beat. The center tile shows the live talking shot. Keyword text spans the grid.

**15. ranking-format: 3D countdown ranking**
- Big 3D extruded numbers (#5 → #1) fly in toward the camera with a whoosh. Each item gets a title card and its visual (Dev's screenshots or logos).
- A progress ladder (5 → 1) on the side shows the current rank.
- #1 gets a gold treatment, confetti and an impact SFX. Good for "top 5 tools" reels.

## How Dev asks
- "Use [style] on this clip": render that style.
- "All styles" or "show me options": 5-6 s of each style on the same hook line, sent as one comparison video plus a contact sheet. Then do the full edit in the chosen style.
- Styles can combine: a base style plus transitions from `vaibhav-shetty-editing-style` (e.g. ranking-format numbers with light-leak transitions).

## Assets
- Generated in code: glass, extrusions, neon, HUD, grids, paper textures, tickers, numbers.
- From Dev: the clip, screenshots or recordings for UI windows and rankings, and real logos. Never invent brand assets or news-channel branding.