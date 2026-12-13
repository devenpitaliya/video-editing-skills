---
name: "talking-head-reel-edit"
description: "Edit Dev's own talking-head clips into Instagram reels: 51 ready effects (claude-video-effects) plus custom cutout effects, point-and-reveal diagrams, captions, sound."
---

# Talking-head reel editing

Use when Dev sends footage of himself (attached, or a Drive link fetched with the Google Drive connector) and wants it edited into a reel. For reels with no footage of him, use `insta-ai-reels`. This skill borrows its brand look, captions, safe zones, sound mix and the notebook/avatar engines from there.

Effects 1-6 are adapted from the "6 Claude prompts that edit my reels" pack (@brodyautomates, originally Remotion components). Here they're rebuilt in Python/PIL/ffmpeg so they run in the cloud workspace. On Dev's own machine, the Remotion route also works: `npx create-video@latest`, put the clip in as clip.mp4, run Claude Code in that folder.

## Effects engine: use this first (51 ready effects, tested in the cloud workspace)

Vibha Ramprakash's `claude-video-effects` (MIT; models and fonts bundled, so nothing to download) is the default engine. Only hand-build an effect (library below) when none of these fit.

```bash
git clone -q --depth 1 https://github.com/Vibha-Ramprakash/claude-video-effects.git /home/claude/fx
pip install --break-system-packages -q mediapipe opencv-python-headless pillow numpy
FX=/home/claude/fx/scripts/fx.py
# check frames first (mid-point of each effect), look at the PNGs:
python3 $FX --plan plan.json clip.mp4 out/check.png --still 4.5,15.2
# render (keeps the original audio, 1080p):
python3 $FX --plan plan.json clip.mp4 out/clip_effects.mp4
```
A MediaPipe traceback printed at exit (`TypeError: 'NoneType' object is not callable` in `__del__`) is harmless cleanup noise; the output is fine. Don't run `scripts/setup.sh` here (it builds a venv); just pip install as above.

The plan file is a list `{"effects": [{"fx": name, "start": s, "end": s, ...options}]}`; effects run in listed order (camera effects first). Windows of 1.5-4 s look best; zoom is capped at 2x. Read `/home/claude/fx/SKILL.md` for each effect's options.

Effects that fit Dev's AI/tech reels:
- **Concept and keyword hits:** `backdrop-word` (giant word behind his head), `huge-strike` (word crossed out, e.g. "PROMPTING" -> struck), `crayon-write`, `led-sign`, `spotlight` / `glitter-spotlight`, `red-collage`, `match-cut`
- **Explaining steps:** `checklist` (Claude-style task list ticking green), `todo`, `apple-toggles`, `the-bill`, `lineup`, `split-headline`, `headline-box`, `headline-wall`, `tape-label`
- **Numbers (real ones only):** `liquid-glass-graph` (and `look=bento`), `over-the-shoulder-zoom`, `select-resize`, `countdown-flip`
- **Camera and energy:** `lean-in` (punch-in on a word), `locked-on`, `slow-push`, `rabbit-hole`, `dot-reveal`, `pause-point` (freeze plus hand-drawn arrow), `reject-stamp`, `uninstall`
- **Social and CTA:** `comment-box` (types a keyword, good for "comment RAG"), `tap` (Follow -> Following), `messages`, `reel-frame`, `cover-star`
- **Needs his own reel covers or screenshots in a folder:** `orbit`, `noise`, `phone-fan`, `profile-wall`, `place-in-grid`, `carousel-spin`, `fan-build`, `check-pills`, `broll-split`
- **Grades:** `moody`, `swipe` (before/after), `timeline`

What it doesn't do: sound and captions. Add those with this skill's pipeline (captions from the sherpa transcript, the mix from `insta-ai-reels`) by muxing over the effects render. Its `words.py` uses faster-whisper, which needs HuggingFace (blocked here), so get word times from sherpa-onnx instead (see Setup). Its `tier-list` puts "Claude" in S tier by default, so set `item`/`others` to Dev's real ranking.

Recipe for the point-and-reveal (effect 7 below) with this engine: `lean-in` on the first cue, then the custom diagram overlay; on the second cue `locked-on` or `slow-push`, then the full diagram takeover rendered by the custom compositor.

## Hard rules
- **Never invent numbers.** Every figure shown (stats, before/after, chart values, totals) comes from a data file Dev provides or approves (`numbers.yaml` / `chart.yaml`). If there's no source, ask.
- **Never cover his face or hair** with graphics. Check every frame against the face box and the person matte, and shift the layout or footage when something collides.
- **Never draw brand logos.** Use only real logo files Dev supplies.
- Keep words and key visuals inside y 200-1150 and x 120-960 (1080x1920). Captions sit at y~1250.
- Show a preview (contact sheet of the densest frames plus 5-10 s test renders of each effect) before the full render, and ask Dev to confirm cue points when they're uncertain.

## Setup (verified working in the cloud workspace)
```bash
pip install --break-system-packages -q "rembg[cpu]" opencv-python-headless sherpa-onnx soundfile scipy
# person matte: rembg 'u2net_human_seg' (best, ~1.1 s/frame at 540 px) or 'u2netp' (~0.5 s/frame); models auto-download from GitHub
# face box: OpenCV YuNet
curl -sSL -o yunet.onnx https://media.githubusercontent.com/media/opencv/opencv_zoo/main/models/face_detection_yunet/face_detection_yunet_2023mar.onnx
# fallback face: haarcascade from raw.githubusercontent.com/opencv/opencv/4.x/data/haarcascades/haarcascade_frontalface_default.xml
# speech to text: sherpa-onnx models from GitHub releases (HuggingFace, Google storage and openaipublic are blocked)
curl -sSL -o st.tar.bz2 https://github.com/k2-fsa/sherpa-onnx/releases/download/asr-models/sherpa-onnx-whisper-tiny.en.tar.bz2 && tar xjf st.tar.bz2
```
- Whisper via sherpa-onnx (`OfflineRecognizer.from_whisper`, int8 encoder/decoder) gives accurate text but no timestamps. For word timing, split the audio on silences (`ffmpeg -af silencedetect=noise=-35dB:d=0.25`), transcribe each chunk, and spread the words across the chunk by character count (about 0.2-0.3 s accuracy, enough for captions and cues). A sherpa-onnx transducer model from the same GitHub releases page can give token timestamps; check one works before relying on it. If Dev gives a script, align the script text to the chunks.
- MediaPipe doesn't work here: new versions fetch models from blocked Google storage, and old versions don't support Python 3.13. There's no hand or pose detection, so gesture and pointing moments come from the transcript cues or from Dev ("thumbs up at 0:12", "point left first").

## Pipeline
1. **Ingest:** ffprobe it. Normalize to 1080x1920, 30 fps (scale and center-crop; if he's off-centre, keep his face in the upper-middle third). Extract audio as 16 kHz mono for ASR and 48 kHz for the mix.
2. **Transcript and cut list:** transcribe; find silences longer than 0.35 s and filler (um, uh, repeated starts) and turn them into jump cuts. Keep 0.08 s of air at each edit. Move the strongest line to the front as a cold-open hook if Dev agrees. Write `edl.json` (source in/out per kept segment) and remap all cue times to the edited timeline.
3. **Per-frame analysis, cached in `analysis/`:** face box with YuNet at 540 px wide on every frame, smoothed with EMA alpha 0.3 and scaled back up. Person matte with rembg on every 2nd frame at 512 px, linearly interpolated between, upscaled, feathered 2 px, saved as PNG frames. This is the slow step (about 1 s per matte frame), so start it first, in the background and in parallel chunks.
4. **Compose each frame in PIL at 1x** (supersample only the graphics layer if needed). Layer order: background (original, blurred or replaced) -> graphics BEHIND him -> his cutout (original pixels x matte) -> graphics IN FRONT -> captions. Write raw frames to ffmpeg libx264 CRF 19 veryfast, in parallel chunks.
5. **Sound:** light compression and normalisation on the voice, music bed ducked under speech, SFX tied to each effect (whoosh, pop, ding, impact, camera shutter on a freeze). Final loudness about -14 LUFS. Use the mix code in `insta-ai-reels`.
6. **Check:** ffprobe gives 1080x1920 with audio, the duration matches the EDL, loudness is right; view frames at each effect's peak; run the face/hair overlap check.

## Effects library (custom, hand-built when the engine above has no match)

**1. Over-the-shoulder cards (two real numbers).** Two dark glass cards drawn BEHIND his cutout, so his shoulders overlap their bottom edges. Card bottoms sit on the shoulder line: face bottom + 0.55 x face height. Left card shows {before}; right card shows {after}, counting up from the before value over 24 frames with ease-out, then a green delta pill pops in. Values come from `numbers.yaml` only.

**2. Glass chart on chest.** A frosted card placed on his chest, its top at least 40 px below the chin on every frame. Glass recipe: crop the background behind the card, Gaussian blur radius ~22, white gradient overlay at 20% -> 6% alpha, 2 px white border, rounded corners. Inside: "{title} · {period}", a big total counting from 0 (ease-out), bars from `chart.yaml` springing up one after another (overshoot spring, staggered about 4 frames). Green only for positive changes.

**3. Freeze-frame sticker.** At the gesture moment (thumbs up or a key line, timestamp from Dev or a cue): white flash for 2 frames, freeze, background greyed and blurred, his cutout pops forward as a sticker (14 px white outline from the dilated matte, soft drop shadow, tilted -2.5 degrees, scale 1.0 -> 1.06 with back-ease), plus a coral name tag under his chin, never over his face or hand. Hold 1.3 s, fade the sticker out, resume. SFX: shutter plus pop.

**4. Tier list.** Step 1: rank Dev's items S-D for his audience, one line of reasoning each, and save to `tiers.md` exactly as written for him to approve. Step 2: shift the footage up so his face sits in the top third; a dark glass panel under his chin with five coloured tier rows; tiles fly in from the right one at a time using logo files from `logos/` (never drawn); the S tier lands last with a glow; a pill above reads "Ranking..." then "Ranked ✓".

**5. Text behind head.** A 2-5 character word in heavy condensed type (Archivo Black/Condensed 900 if available via npm @fontsource, else Inter Black), as large as fits 750 px wide. Place it so his head overlaps no more than 20% of the letter height on the worst frame, shifting the footage down if needed. Draw order: clip, word, cutout. The word rises from behind his head over 13 frames, then holds. Check every letter stays at least 70% visible on every frame and report if not.

**6. Colour-grade wipe.** Bottom layer: the flat clip. Top layer: the graded clip (Dev's, or a draft at saturation 1.18, contrast 1.1, brightness 0.98 via the ffmpeg `eq` filter), clipped left of a white vertical divider that sweeps left to right over 32 frames. A round handle at shoulder height; an "AFTER" chip top-left, and a "BEFORE" chip top-right that fades before the divider reaches it.

**7. Point and reveal (e.g. simple RAG vs advanced RAG).** Cue lines come from the transcript ("this is simple RAG" / "this is advanced RAG"); the side he points to comes from Dev, or from the free space in the frame.
- First reveal: the diagram pops in on the pointed side with a back-ease bounce plus pop SFX; a thin animated line from near his hand to the diagram; nodes build as he names them (Query -> Retriever -> Top chunks -> LLM -> Answer); slow push-in on him.
- Second reveal (the bigger concept): whoosh plus whip-pan toward the pointed side (horizontal smear by squash-resize), punch-in, white flash plus impact, then the larger diagram takes most of the screen (Query rewrite -> Hybrid search (vector + keyword) -> Re-ranker -> Context compression -> LLM -> Self-check -> Answer). He shrinks into a corner bubble (the avatar bubble code from `insta-ai-reels`) and keeps talking; nodes light up as named, with packets flowing along the edges; it zooms back to full frame when he finishes.
- Optional: a 1 s "Simple vs Advanced" split screen.

**8. Everyday finishers.** Background replace or blur via the matte (animated brand gradient, notebook paper or tech grid); punch-in zooms of 1.0 -> 1.12 on key lines, alternating wide and close every 3-5 s; keyword pops beside his head that never overlap the face box; name-tag lower third; progress bar; colour-sweep wipes between sections; end card with an animated "+ Follow" -> "Following ✓" tap; burned-in captions (2-5 words per chunk, key terms in yellow).

## Shooting brief to give Dev
Phone vertical at eye level, 1080p or higher; face a window, with a plain wall behind him; mic close to his mouth; stand slightly off-centre, leaving space on the side he'll point to; point clearly and hold about 1 s; pause between points; hold a thumbs up for a beat if he wants the freeze sticker; 1-3 min of raw footage for a 60 s reel. Send the script or bullet points if he has them.