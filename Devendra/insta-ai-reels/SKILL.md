---
name: "insta-ai-reels"
description: "Make Dev's daily Instagram content on AI/software: one carousel post + one vertical reel (notebook-sketch explainer or cartoon-avatar presenter), with voice, music, captions, and a ready caption."
---

# Instagram AI reels + posts

Daily output for Dev's AI/software Instagram page. Every run delivers TWO things:
1. **A post**: a carousel (6-8 slides, 1080x1350) on one topic.
2. **A reel**: 1080x1920 vertical video, 45-75 s, on one AI concept or AI/software update.

Never publish on Instagram without Dev's explicit "post it" for that specific item. Deliver the files plus caption and wait for his answer. On an unattended (scheduled) run, deliver and stop.

Lessons this skill is built on: HeyGen HyperFrames skills (story, motion, sound, vertical, captions), Remotion agent skills, the MoneyPrinterTurbo pipeline (script -> TTS -> visuals -> subtitles -> music -> MP4), Rhubarb lip sync, and 2026 Reels ranking signals (watch time/completion first, then DM sends per reach, then likes per reach; saves weigh well above likes).

## 1. Pick the topics

- Search the web for AI/software news from the last 48 h (model launches, agent tools, big open-source releases, Indian tech/AI jobs news). Search for each candidate separately and confirm it from the primary source (company blog, GitHub, docs).
- Keep an evergreen bank: RAG, agents, MCP, embeddings, vector DBs, fine-tuning vs RAG, tokens and context windows, hallucinations, transformers/attention, prompt engineering, function calling, LLM evals, guardrails, quantization, LoRA, diffusion models, system design for GenAI, AI interview questions, Git, Docker, APIs, CI/CD.
- Avoid repeats: keep a log doc in Google Drive named `insta-topic-log` (date | format | topic | hook). Read it first and append after delivering. If Drive isn't connected, search past chats for earlier topics.
- The reel and the post use different topics unless Dev asks otherwise.

## 2. Choose the reel format

| Topic type | Format |
|---|---|
| Explaining a concept, architecture, or how something works | **Notebook-sketch**: a pen draws diagrams on ruled paper (engine in Appendix A) |
| News, an update, opinion, tips, career, a tool roundup | **Cartoon avatar presenter** (section 6) with kinetic text, icons, screenshots, transitions |

Mixing is fine: an avatar intro, then a notebook segment for the diagram.

## 3. Script rules

- **Hook in the first 1.5 s.** Frame 0 is the thumbnail and must never be blank paper. Open with a relatable situation ("Imagine it's your first day..."), a contrarian line ("Your AI isn't lying. It's guessing."), or the result first. Bold hook text sits on screen from frame 0.
- **One worked example** carried from hook to payoff, e.g. the same "how many paid leaves?" question passing through every RAG step. No tour of facts.
- Explainer arc: situation -> problem -> idea named -> steps (one diagram that grows, each part appearing when the voice names it) -> twist or deeper level -> one-line recap -> CTA.
- About 19 spoken words per scene, 6-8 scenes, 45-75 s total. Short punchy sentences, plain English, Indian-English friendly, no jargon without a picture.
- Banned words: unlock, seamless, supercharge, game-changer, revolutionize, effortless.
- End with a reason to save or send: "Save this for your next interview", "Send this to the friend who still thinks...".
- Facts trace to a source. Example numbers are marked illustrative.

## 4. Voice (free, offline)

- Kokoro TTS, voice `am_puck` (measured ~5 semitones pitch variation, about 55% more expressive than `am_michael`). Write the script as a list of `(sentence, speed 0.95-1.1, pause_after 0.15-0.5 s)`. Vary speed: slow on the hook and reveals, faster on lists. Use `?`, `!`, and `...` for intonation. Write "L L M" so it's spelled out.
- Generate per sentence, trim silences, add pauses, and record each sentence's start/end. Those timings drive both animation sync and captions (Appendix C).
- If Dev gives a cloned-voice MP3 (e.g. ElevenLabs), use it instead and get timings with Rhubarb or a transcript.

## 5. Vertical layout and captions

- 1080x1920, 30 fps. Instagram UI covers the top ~170 px and below ~1330 px, plus the right action rail. Keep all words and key visuals inside y 200-1150, x 120-960.
- Burned-in captions (many viewers watch muted): 2-5 words per chunk, Inter ExtraBold 54, yellow on a dark rounded pill, centred at y~1250, one chunk at a time, synced to sentence timings.
- Big type: titles 84-110 px, labels 36-52 px, nothing under 28 px. At most ~5 words per claim line.

## 6. Cartoon avatar presenter (build once, reuse every day)

- **Character:** one consistent 2D mascot of Dev in flat vector style (round head, glasses optional, brand-colour hoodie), drawn as layered parts in PIL or SVG: body, head, eyes (open, half, closed), brows, and 9 mouth shapes matching Rhubarb's A-H and X. Optional: generate a reference portrait once with Kling `text_to_image` from Dev's photo (costs credits, so ask first), then redraw it as the layered rig.
- **Lip sync:** `rhubarb -f json -r phonetic voice.wav` gives mouthCues; draw the mouth shape for each frame's cue.
- **Life:** a blink every 2.5-5 s (seeded random); head bob of 2-4 px following voice loudness; small head tilt on questions; arm/pointer gestures keyed to the words being explained. Offset parts (the head leads, the body follows); never move everything in unison.
- **Layout:** avatar in the lower-middle (y 700-1150) or as a corner bubble while a diagram plays. Topic visuals above: kinetic headline, icons, real screenshots or logos from the source (never redraw a brand logo), stat cards.
- **Transitions** (3-5 kinds per video, each with a cause): whip pan (0.2 s smear), punch-in on the key word, an object growing to become the next scene, blur swap, colour flood. Nothing fades and slides up every time; no floating or breathing loops on text.

## 7. Motion rules (both formats)

- Arrivals ease out with a long tail (expo/power4 out); exits are 40-50% shorter than entrances. Next element starts when the previous is 30-50% done.
- A new visual beat every 2-4 s. Hold the payoff 0.3-0.7 s before it lands.
- Notebook style: reveal each part when the voice says it (use the sentence timings); data packets (moving dots) show communication along arrows; highlighter swipes on the key line.

## 8. Sound mix (Appendix B)

- Music bed: soft lo-fi in code (Fmaj7-Em7-Dm7-Cmaj7, 84 bpm), roughly 10 dB under the voice, ducked another 45% while the voice speaks, fade in 1 s and out 2.5 s.
- SFX with a cause only: pen scratch while drawing, a whoosh on scene cuts (2-3 variants, rotated), a pop when a badge or number lands.
- Light voice compression. Final loudness around -14 LUFS with no clipping. Measure with `ffmpeg -af ebur128`.

## 9. Build, check, render

1. Setup (once per workspace, see below).
2. Script -> voice -> `meta.json` (scene durations and sentence timings).
3. Scenes as code -> preview frames at the densest moments and the last frame, as a contact sheet. Look at them: overlaps, text outside the safe band, wrong highlight positions, empty areas.
4. Render scenes in parallel (`xargs -P 2`), concat with `-c copy`, mux audio. Target under 2 minutes of render time.
5. **Append the standard closing (every reel).** Fetch Dev's closing clip from Google Drive: `decoded-with-dev-closing-sfx-only.mp4`, file id `1vtulxhvF3RybyiDSvHTeZD1mGp3auSbA` (4.6 s, 1080x1920, 30 fps, sound effects only: lens lands, portrait, "Decoded with Dev", a hand pointer clicks Follow and it flips to Following). Download it with the Drive connector (`download_file_content`) and copy it into the work folder. The reel's music bed ends with its 2.5 s fade before the closing starts; don't lay music under the closing. Join with the concat filter so fps and audio formats match:
   `ffmpeg -i final.mp4 -i closing.mp4 -filter_complex "[0:v]fps=30,scale=1080:1920,setsar=1[v0];[1:v]fps=30,setsar=1[v1];[0:a]aresample=44100,aformat=channel_layouts=stereo[a0];[1:a]aresample=44100,aformat=channel_layouts=stereo[a1];[v0][a0][v1][a1]concat=n=2:v=1:a=1[v][a]" -map "[v]" -map "[a]" -c:v libx264 -preset veryfast -crf 18 -pix_fmt yuv420p -c:a aac -b:a 192k -movflags +faststart final_with_closing.mp4`
   Since the closing already asks viewers to follow, the voiceover doesn't need to repeat "follow for more". Only skip the closing if Dev says so for that reel.
6. Check: ffprobe gives 1080x1920 with audio; loudness is in range; extract 5 frames (including one from the closing) and view them.

Setup:
```bash
pip install --break-system-packages -q kokoro-onnx soundfile fonttools brotli librosa scipy
mkdir -p /home/claude/tts /home/claude/fonts && cd /home/claude/tts
curl -sSL -o voices.bin https://github.com/thewh1teagle/kokoro-onnx/releases/download/model-files-v1.0/voices-v1.0.bin
curl -sSL -o kokoro.onnx https://github.com/thewh1teagle/kokoro-onnx/releases/download/model-files-v1.0/kokoro-v1.0.onnx
curl -sSL -o rh.zip https://github.com/DanielSWolf/rhubarb-lip-sync/releases/download/v1.14.0/Rhubarb-Lip-Sync-1.14.0-Linux.zip && unzip -q rh.zip
cd /home/claude/fonts && npm pack @fontsource/caveat @fontsource/patrick-hand -q && for f in *.tgz; do tar xzf $f --one-top-level; done
python3 -c "
from fontTools.ttLib import TTFont
for n,p in [('caveat-bold','fontsource-caveat-5.3.0/package/files/caveat-latin-700-normal.woff2'),('patrick','fontsource-patrick-hand-5.3.0/package/files/patrick-hand-latin-400-normal.woff2')]:
    f=TTFont(p); f.flavor=None; f.save(n+'.ttf')"
```
(Fontsource version folders may differ; glob for them. Inter ExtraBold is at /usr/share/fonts/opentype/inter/.) The shell can reach GitHub, npm, and PyPI only. Stock media sites need Dev's Chrome.

## 10. The carousel post

- 1080x1350 PNG slides, same notebook look (ruled paper, Caveat titles, Patrick Hand body, ink colours), drawn with the Appendix A primitives at p=1 (static).
- Slide 1: the hook in at most 8 big words plus a small sketch. Slides 2-6: one idea per slide, a diagram over text, at most 25 words. Second-to-last: a one-glance cheat sheet (the most saved slide). Last: "Save this + send to a friend who's learning AI" and the handle.
- Deliver all slides together, plus a stitched PDF and the caption.

## 11. Caption and delivery

Caption formula: hook line (with one emoji at most) -> 3-6 short lines of value (emoji bullets are fine) -> why it matters -> CTA (save/send/comment keyword only if Dev will really follow up) -> 10-15 hashtags mixing broad and niche (#artificialintelligence #generativeai #llm #aiagents #rag #machinelearning #techreels #softwareengineer #learnai #aiexplained #indiantech + topic-specific). Also give: cover text (at most 5 words), the on-screen hook, and the best posting time (IST evenings 7-9 pm or weekday lunch, adjusted to his insights once available).

Delivery message: the files, the caption in a copy-ready block, and one line on the topic choice. Then wait. Upload to Instagram in Dev's Chrome only after he says "post" for that item. Write the caption in Dev's voice: direct, no AI-sounding phrases.

## Appendix A: notebook engine (`engine2.py`)

The API is in 1080x1920 units, rendered at 2x supersampling. Elements: `Stroke` (wobbly hand line), `Text` (written left to right with a pen following the tip), `Highlight`, `Packet` (moving dot along a path), `Dot`. Builders: `line, poly, box, arrow(ctrl= for curves; returns (els, path)), ellipse, cylinder, doc, check, cross, dashed, title, bubble(tail='bl'|'br')`. `Captions(sents)` draws caption chunks. `render_scene(els, dur, out, caps=caps)` renders an MP4 and writes `out.pen.json` (drawing intervals for the scratch SFX). Pass `preview_times=[...]` for JPG previews. Scenes are functions returning element lists, timed from sentence starts: `a = lambda i, f=0: s[i]['start'] + f*(s[i]['end']-s[i]['start'])`.

```python
import math, random
from PIL import Image, ImageDraw, ImageFont

W, H, S, FPS = 1080, 1920, 2, 30
LEAD = 0.0
INK = (32, 42, 68); BLUE = (37, 99, 200); RED = (205, 55, 45); GREEN = (28, 135, 75)
ORANGE = (225, 120, 20); GREY = (125, 125, 140); PURPLE = (120, 70, 180); YEL = (255, 222, 60)
F_TITLE = "/home/claude/fonts/caveat-bold.ttf"
F_BODY = "/home/claude/fonts/patrick.ttf"
F_CAP = "/usr/share/fonts/opentype/inter/Inter-ExtraBold.otf"
_fc = {}
def font(path, size):
    k = (path, size)
    if k not in _fc: _fc[k] = ImageFont.truetype(path, int(size * S))
    return _fc[k]

def paper():
    im = Image.new("RGB", (W * S, H * S), (251, 248, 238))
    d = ImageDraw.Draw(im)
    for y in range(230, H, 62):
        d.line([(0, y * S), (W * S, y * S)], fill=(208, 224, 243), width=3)
    d.line([(100 * S, 0), (100 * S, H * S)], fill=(235, 165, 160), width=3 * S)
    for y in range(90, H, 150):
        d.ellipse([(32 * S, (y - 16) * S), (64 * S, (y + 16) * S)], fill=(225, 220, 208))
        d.ellipse([(38 * S, (y - 10) * S), (58 * S, (y + 10) * S)], fill=(200, 194, 180))
    return im

def pen_img():
    L = 230 * S; T = 26 * S
    im = Image.new("RGBA", (L + 40 * S, L + 40 * S), (0, 0, 0, 0))
    d = ImageDraw.Draw(im)
    a = math.radians(-50)
    ux, uy = math.cos(a), math.sin(a); nx, ny = -uy, ux
    tip = (10 * S, L + 30 * S)
    def P(s, n): return (tip[0] + ux * s + nx * n, tip[1] + uy * s + ny * n)
    d.polygon([P(0, 0), P(40 * S, -T / 2 + 4 * S), P(40 * S, T / 2 - 4 * S)], fill=(60, 60, 70, 255))
    d.polygon([P(40 * S, -T / 2), P(L, -T / 2), P(L, T / 2), P(40 * S, T / 2)], fill=(40, 70, 150, 255))
    d.polygon([P(40 * S, -T / 2), P(70 * S, -T / 2), P(70 * S, T / 2), P(40 * S, T / 2)], fill=(200, 200, 210, 255))
    d.polygon([P(L - 10 * S, -T / 2), P(L, -T / 2), P(L, T / 2), P(L - 10 * S, T / 2)], fill=(20, 40, 100, 255))
    return im, tip
PEN, PEN_TIP = None, None

class El:
    persistent = True
    def __init__(self, t0, dur):
        self.t0 = t0 + LEAD; self.dur = max(dur, 0.01)
    def p(self, t): return min(1.0, max(0.0, (t - self.t0) / self.dur))

def wobble_path(pts, amp=1.4, step=7, seed=None):
    rnd = random.Random(seed)
    out = []
    for i in range(len(pts) - 1):
        (x0, y0), (x1, y1) = pts[i], pts[i + 1]
        L = math.hypot(x1 - x0, y1 - y0)
        n = max(2, int(L / step))
        nx, ny = (-(y1 - y0) / L, (x1 - x0) / L) if L else (0, 0)
        f1, f2 = rnd.uniform(0.01, 0.03), rnd.uniform(0.05, 0.09)
        p1, p2 = rnd.uniform(0, 6.28), rnd.uniform(0, 6.28)
        for k in range(n + (1 if i == len(pts) - 2 else 0)):
            u = k / n
            s = u * L
            o = amp * (math.sin(s * f1 + p1) + 0.4 * math.sin(s * f2 + p2)) * math.sin(math.pi * u) ** 0.5
            out.append((x0 + (x1 - x0) * u + nx * o, y0 + (y1 - y0) * u + ny * o))
    return out

class Stroke(El):
    def __init__(self, pts, t0, dur, color=INK, width=4, wob=True, seed=None):
        super().__init__(t0, dur)
        self.pts = wobble_path(pts, seed=seed if seed is not None else random.random()) if wob else list(pts)
        self.pts = [(x * S, y * S) for x, y in self.pts]
        self.color, self.w = color, int(width * S)
        self.cum = [0.0]
        for i in range(1, len(self.pts)):
            self.cum.append(self.cum[-1] + math.dist(self.pts[i - 1], self.pts[i]))
    def partial(self, p):
        tgt = self.cum[-1] * p
        out = [self.pts[0]]
        for i in range(1, len(self.pts)):
            if self.cum[i] <= tgt: out.append(self.pts[i])
            else:
                a, b = self.pts[i - 1], self.pts[i]
                seg = self.cum[i] - self.cum[i - 1]
                u = (tgt - self.cum[i - 1]) / seg if seg else 0
                out.append((a[0] + (b[0] - a[0]) * u, a[1] + (b[1] - a[1]) * u)); break
        return out
    def draw(self, im, d, p):
        pts = self.partial(p)
        if len(pts) >= 2: d.line(pts, fill=self.color, width=self.w, joint="curve")
        r = self.w / 2
        for q in (pts[0], pts[-1]): d.ellipse([q[0] - r, q[1] - r, q[0] + r, q[1] + r], fill=self.color)
    def tip(self, p): return self.partial(p)[-1]

class Text(El):
    def __init__(self, x, y, s, t0, dur=None, size=44, color=INK, fnt=F_BODY, anchor="mm"):
        f = font(fnt, size)
        bb = f.getbbox(s)
        w, h = bb[2] - bb[0] + 8 * S, bb[3] - bb[1] + 16 * S
        self.img = Image.new("RGBA", (w, h), (0, 0, 0, 0))
        ImageDraw.Draw(self.img).text((4 * S - bb[0], 8 * S - bb[1]), s, font=f, fill=color + (255,))
        if dur is None: dur = 0.05 * len(s) + 0.2
        super().__init__(t0, dur)
        X, Y = x * S, y * S
        if anchor[0] == "m": X -= w / 2
        elif anchor[0] == "r": X -= w
        if anchor[1] == "m": Y -= h / 2
        elif anchor[1] == "b": Y -= h
        self.X, self.Y, self.w, self.h = int(X), int(Y), w, h
    def draw(self, im, d, p):
        cw = int(self.w * p)
        if cw <= 0: return
        c = self.img.crop((0, 0, cw, self.h))
        im.paste(c, (self.X, self.Y), c)
    def tip(self, p): return (self.X + self.w * p, self.Y + self.h * 0.75)

class Highlight(El):
    def __init__(self, x0, y0, x1, y1, t0, dur=0.5, color=YEL, alpha=105):
        super().__init__(t0, dur)
        self.b = (x0 * S, y0 * S, x1 * S, y1 * S); self.c, self.a = color, alpha
    def draw(self, im, d, p):
        x0, y0, x1, y1 = self.b
        xe = int(x0 + (x1 - x0) * p)
        if xe <= x0: return
        box = (int(x0), int(y0), xe, int(y1))
        m = Image.new("L", (box[2] - box[0], box[3] - box[1]), self.a)
        im.paste(self.c, box, m)
    def tip(self, p):
        x0, y0, x1, y1 = self.b
        return (x0 + (x1 - x0) * p, y1)

class Packet(El):
    persistent = False
    def __init__(self, pts, t0, dur, color=ORANGE, r=11, loops=1):
        super().__init__(t0, dur)
        self.st = Stroke(pts, 0, 1, wob=False); self.c, self.r, self.loops = color, r * S, loops
    def draw(self, im, d, p):
        if p <= 0 or p >= 1: return
        q = (p * self.loops) % 1.0
        x, y = self.st.tip(q)
        r = self.r
        d.ellipse([x - r * 1.7, y - r * 1.7, x + r * 1.7, y + r * 1.7], fill=tuple(int(c * .35 + 251 * .65) for c in self.c))
        d.ellipse([x - r, y - r, x + r, y + r], fill=self.c)

class Dot(El):
    def __init__(self, x, y, t0, r=8, color=GREY, dur=0.15):
        super().__init__(t0, dur); self.x, self.y, self.r, self.c = x * S, y * S, r * S, color
    def draw(self, im, d, p):
        r = self.r * p
        d.ellipse([self.x - r, self.y - r, self.x + r, self.y + r], fill=self.c)

def line(a, b, t0, dur=0.4, **k): return [Stroke([a, b], t0, dur, **k)]
def poly(pts, t0, dur=0.6, **k): return [Stroke(pts, t0, dur, **k)]
def box(cx, cy, w, h, t0, dur=0.8, color=INK, width=4):
    x0, y0, x1, y1 = cx - w / 2, cy - h / 2, cx + w / 2, cy + h / 2
    o = 7
    pts = [(x0 - o, y0 + 2), (x1 + 3, y0 - 1), (x1 + 1, y1 + 2), (x0 + 2, y1 - 1), (x0 - 1, y0 - o)]
    return [Stroke(pts, t0, dur, color=color, width=width)]
def bezier(a, c, b, n=40):
    return [((1 - u) ** 2 * a[0] + 2 * (1 - u) * u * c[0] + u * u * b[0],
             (1 - u) ** 2 * a[1] + 2 * (1 - u) * u * c[1] + u * u * b[1]) for u in [i / n for i in range(n + 1)]]
def arrow(a, b, t0, dur=0.5, color=INK, width=4, ctrl=None, head=22):
    pts = bezier(a, ctrl, b) if ctrl else [a, b]
    st = Stroke(pts, t0, dur, color=color, width=width, wob=ctrl is None)
    p2 = pts[-1]; p1 = pts[-4] if ctrl else a
    ang = math.atan2(p2[1] - p1[1], p2[0] - p1[0])
    h1 = (p2[0] - head * math.cos(ang - 0.45), p2[1] - head * math.sin(ang - 0.45))
    h2 = (p2[0] - head * math.cos(ang + 0.45), p2[1] - head * math.sin(ang + 0.45))
    return [st, Stroke([h1, p2, h2], t0 + dur, 0.18, color=color, width=width, wob=False)], pts
def ellipse(cx, cy, rx, ry, t0, dur=0.7, color=INK, width=4, a0=-100, sweep=375):
    pts = [(cx + rx * math.cos(math.radians(a0 + sweep * i / 60)), cy + ry * math.sin(math.radians(a0 + sweep * i / 60))) for i in range(61)]
    return [Stroke(pts, t0, dur, color=color, width=width, wob=False)]
def cylinder(cx, cy, w, h, t0, dur=1.2, color=INK):
    rx, ry = w / 2, 22
    top = cy - h / 2; bot = cy + h / 2
    e = ellipse(cx, top, rx, ry, t0, dur * .35, color, a0=180, sweep=360)
    s1 = Stroke([(cx - rx, top), (cx - rx, bot)], t0 + dur * .35, dur * .15, color=color)
    arc = [(cx + rx * math.cos(math.radians(180 - 180 * i / 40)), bot + ry * math.sin(math.radians(180 - 180 * i / 40))) for i in range(41)]
    s2 = Stroke(arc, t0 + dur * .5, dur * .3, color=color, wob=False)
    s3 = Stroke([(cx + rx, bot), (cx + rx, top)], t0 + dur * .8, dur * .15, color=color)
    return e + [s1, s2, s3]
def doc(cx, cy, t0, w=110, h=140, dur=0.9, color=INK, lines=3):
    x0, y0, x1, y1 = cx - w / 2, cy - h / 2, cx + w / 2, cy + h / 2
    f = 28
    out = [Stroke([(x1 - f, y0), (x0, y0), (x0, y1), (x1, y1), (x1, y0 + f), (x1 - f, y0), (x1 - f, y0 + f), (x1, y0 + f)], t0, dur * .6, color=color)]
    for i in range(lines):
        yy = y0 + 45 + i * 26
        out.append(Stroke([(x0 + 18, yy), (x1 - 18 - (20 if i == lines - 1 else 0), yy)], t0 + dur * .6 + i * .1, .12, color=color, width=3))
    return out
def check(cx, cy, t0, s=1.0, color=GREEN):
    return [Stroke([(cx - 18 * s, cy), (cx - 4 * s, cy + 16 * s), (cx + 24 * s, cy - 20 * s)], t0, .3, color=color, width=6, wob=False)]
def cross(cx, cy, t0, s=1.0, color=RED):
    return [Stroke([(cx - 18 * s, cy - 18 * s), (cx + 18 * s, cy + 18 * s)], t0, .15, color=color, width=6, wob=False),
            Stroke([(cx + 18 * s, cy - 18 * s), (cx - 18 * s, cy + 18 * s)], t0 + .17, .15, color=color, width=6, wob=False)]
def dashed(a, b, t0, dur=0.6, color=INK, n=9, width=4):
    out = []
    for i in range(n):
        u0, u1 = i / n, (i + .55) / n
        out.append(Stroke([(a[0] + (b[0] - a[0]) * u0, a[1] + (b[1] - a[1]) * u0), (a[0] + (b[0] - a[0]) * u1, a[1] + (b[1] - a[1]) * u1)], t0 + dur * u0, dur / n * .55, color=color, width=width, wob=False))
    return out
def title(s, t0, color=INK, y=150, size=96):
    t = Text(W / 2 + 30, y, s, t0, size=size, color=color, fnt=F_TITLE, dur=0.035 * len(s) + 0.25)
    w = t.w / S
    return [t] + line((W / 2 + 30 - w / 2 + 10, y + size * .58), (W / 2 + 30 + w / 2 - 10, y + size * .54), t0 + t.dur, 0.3, color=ORANGE, width=6)
def bubble(cx, cy, w, h, t0, dur=0.8, color=INK, tail="bl"):
    x0, y0, x1, y1 = cx - w / 2, cy - h / 2, cx + w / 2, cy + h / 2
    r = 26
    pts = []
    for (ccx, ccy, a0) in [(x1 - r, y0 + r, -90), (x1 - r, y1 - r, 0), (x0 + r, y1 - r, 90), (x0 + r, y0 + r, 180)]:
        for i in range(9):
            a = math.radians(a0 + 90 * i / 8); pts.append((ccx + r * math.cos(a), ccy + r * math.sin(a)))
            if (ccx, ccy, a0) == (x0 + r, y1 - r, 90) and i == 0 and tail == "bl":
                pts[-1:] = [(x0 + 90, y1), (x0 + 30, y1 + 40), (x0 + 60, y1)]
            if (ccx, ccy, a0) == (x1 - r, y1 - r, 0) and i == 8 and tail == "br":
                pts[-1:] = [(x1 - 60, y1), (x1 - 30, y1 + 40), (x1 - 90, y1)]
    pts.append(pts[0])
    return [Stroke(pts, t0, dur, color=color, wob=False)]

def frame(els, t, base):
    im = base.copy(); d = ImageDraw.Draw(im)
    active = None
    for e in els:
        p = e.p(t)
        if p <= 0: continue
        e.draw(im, d, p)
        if e.persistent and p < 1 and hasattr(e, "tip") and not isinstance(e, Dot):
            if active is None or e.t0 >= active[0].t0: active = (e, p)
    if active:
        x, y = active[0].tip(active[1])
        im.paste(PEN, (int(x - PEN_TIP[0]), int(y - PEN_TIP[1])), PEN)
    return im

class Captions:
    def __init__(self, sents, y=1250):
        self.items = []
        f = font(F_CAP, 54)
        for s in sents:
            words = s["text"].split(); chunks = []; cur = []
            for w in words:
                cur.append(w)
                if len(" ".join(cur)) > 22 or w[-1] in ".?!:" and len(cur) >= 2:
                    chunks.append(" ".join(cur)); cur = []
            if cur:
                if chunks and len(cur) <= 1: chunks[-1] += " " + " ".join(cur)
                else: chunks.append(" ".join(cur))
            tot = sum(len(c) for c in chunks); t = s["start"]; span = s["end"] - s["start"]
            for c in chunks:
                d = span * len(c) / tot
                self.items.append((t, t + d, self._img(c, f))); t += d
        self.y = y
    def _img(self, s, f):
        bb = f.getbbox(s); w, h = bb[2] - bb[0], bb[3] - bb[1]
        pw, ph = 34 * S, 22 * S
        im = Image.new("RGBA", (w + 2 * pw, h + 2 * ph), (0, 0, 0, 0))
        d = ImageDraw.Draw(im)
        d.rounded_rectangle([0, 0, im.width - 1, im.height - 1], radius=24 * S, fill=(32, 42, 68, 235))
        d.text((pw - bb[0], ph - bb[1]), s, font=f, fill=(255, 222, 60, 255))
        return im
    def draw(self, im, t):
        for (a, b, ci) in self.items:
            if a <= t < b + 0.12:
                k = min(1.0, (t - a) / 0.12); sc = 0.9 + 0.1 * k
                c = ci if sc >= 1 else ci.resize((int(ci.width * sc), int(ci.height * sc)))
                im.paste(c, (int(W * S / 2 + 15 * S - c.width / 2), int(self.y * S - c.height / 2)), c)
                return

def render_scene(els, dur, out, fade_out=0.35, preview_times=None, caps=None):
    import subprocess, os, json
    global PEN, PEN_TIP
    PEN, PEN_TIP = pen_img()
    blank = paper()
    els = sorted(els, key=lambda e: e.t0)
    if preview_times:
        for i, t in enumerate(preview_times):
            fr = frame(els, t, blank)
            if caps: caps.draw(fr, t)
            fr.reduce(S).save(f"{out}_prev{i}.jpg", quality=88)
        return
    tmp = out + ".tmp.mp4"
    proc = subprocess.Popen(["ffmpeg", "-y", "-loglevel", "error", "-f", "rawvideo", "-pix_fmt", "rgb24", "-s", f"{W}x{H}", "-r", str(FPS), "-i", "-",
                             "-c:v", "libx264", "-crf", "20", "-preset", "veryfast", "-pix_fmt", "yuv420p", "-r", str(FPS), tmp], stdin=subprocess.PIPE)
    baked = blank.copy(); bd = ImageDraw.Draw(baked); done = set()
    blank1 = blank.reduce(S)
    n = int(round(dur * FPS))
    for fi in range(n):
        t = fi / FPS
        for i, e in enumerate(els):
            if i not in done and e.persistent and e.p(t) >= 1:
                e.draw(baked, bd, 1.0); done.add(i)
        live = [e for i, e in enumerate(els) if i not in done]
        fr = frame(live, t, baked)
        if caps: caps.draw(fr, t)
        im = fr.reduce(S)
        if t > dur - fade_out:
            a = min(1.0, (t - (dur - fade_out)) / fade_out)
            im = Image.blend(im, blank1, a)
        proc.stdin.write(im.tobytes())
    proc.stdin.close()
    if proc.wait() == 0: os.replace(tmp, out)
    json.dump([[e.t0, e.t0 + e.dur] for e in els if isinstance(e, (Stroke, Text)) and e.dur > 0.15], open(out + ".pen.json", "w"))
```

Scene entrypoint pattern: `python3 scenes.py <i> [prev]` builds `els = SCENES[i]()`, `caps = Captions(META[i]['sents'])`, then calls `render_scene(els, META[i]['dur'], f'out/scene{i}.mp4', caps=caps)`. Concat with `printf "file 'scene%d.mp4'\n" 0 1 2 ... > list.txt; ffmpeg -f concat -safe 0 -i list.txt -c copy v.mp4`, then `ffmpeg -i v.mp4 -i mix.wav -map 0:v -map 1:a -c:v copy -c:a aac -b:a 192k -shortest -movflags +faststart final.mp4`.

## Appendix B: audio mix (`mix.py`, set WORK)

```python
import json, os, numpy as np, soundfile as sf
from scipy.signal import butter, sosfilt, resample_poly
WORK = os.environ.get("WORK", "/home/claude/v2")
SR = 44100; FPS = 30
rng = np.random.default_rng(3)
meta = json.load(open(f"{WORK}/meta.json"))
offs, voice = [], []
t = 0.0
for i, m in enumerate(meta):
    n = int(round(m["dur"] * FPS)); L = n / FPS
    a, sr = sf.read(f"{WORK}/vo{i}.wav")
    a = resample_poly(a, SR, sr)
    seg = np.zeros(int(round(L * SR))); seg[:min(len(a), len(seg))] = a[:len(seg)]
    voice.append(seg); offs.append(t); t += L
voice = np.concatenate(voice); N = len(voice); total = N / SR
voice = voice / np.abs(voice).max() * 0.9
env = np.sqrt(np.convolve(voice ** 2, np.ones(882) / 882, "same"))
g = np.where(env > 0.12, (0.12 / np.maximum(env, 1e-6)) ** 0.4, 1.0)
voice = voice * np.convolve(g, np.ones(441) / 441, "same"); voice = voice / np.abs(voice).max() * 0.92
def lp(x, f): return sosfilt(butter(2, f, "low", fs=SR, output="sos"), x)
def hp(x, f): return sosfilt(butter(2, f, "high", fs=SR, output="sos"), x)
def bp(x, a, b): return sosfilt(butter(2, [a, b], "band", fs=SR, output="sos"), x)
bpm = 84; beat = 60 / bpm; bar = beat * 4
mus = np.zeros(N + SR * 3)
def add(sig, at):
    s = int(at * SR); e = min(len(mus), s + len(sig))
    if s < len(mus): mus[s:e] += sig[:e - s]
def keys(f, d=2.4, v=0.18):
    tt = np.arange(int(d * SR)) / SR
    s = (np.sin(2 * np.pi * f * tt) + .35 * np.sin(4 * np.pi * f * tt) + .08 * np.sin(6 * np.pi * f * tt))
    s *= np.exp(-tt * 1.6) * np.minimum(1, tt / .008) * (1 + .12 * np.sin(2 * np.pi * 4.5 * tt))
    return v * s
def mid(n): return 440 * 2 ** ((n - 69) / 12)
chords = [[53, 57, 60, 64], [52, 55, 59, 62], [50, 53, 57, 60], [48, 52, 55, 59]]
roots = [41, 40, 38, 36]
for b in range(int(total / bar) + 2):
    t0 = b * bar; ch = chords[b % 4]
    for k, n in enumerate(ch): add(keys(mid(n), 3.0, .07), t0 + k * .012)
    for k in (1, 3, 6): add(keys(mid(ch[(k * 3) % 4] + 12), .8, .035), t0 + k * beat / 2 + .01)
    for bb in (0, 2.5):
        tt = np.arange(int(beat * 1.3 * SR)) / SR
        add(.22 * np.sin(2 * np.pi * mid(roots[b % 4]) * tt) * np.exp(-tt * 2.2) * np.minimum(1, tt / .01), t0 + bb * beat)
    for q in range(4):
        tq = t0 + q * beat
        if q in (0, 2) or (q == 3 and b % 2):
            tt = np.arange(int(.35 * SR)) / SR
            f = 45 + 75 * np.exp(-tt * 30)
            add(.45 * np.sin(2 * np.pi * np.cumsum(f) / SR) * np.exp(-tt * 9), tq + (beat / 2 if q == 3 else 0))
        if q in (1, 3):
            nz = bp(rng.standard_normal(int(.18 * SR)), 900, 4000) * np.exp(-np.arange(int(.18 * SR)) / SR * 22)
            add(.16 * nz, tq)
        for h in range(2):
            nz = hp(rng.standard_normal(int(.05 * SR)), 7000) * np.exp(-np.arange(int(.05 * SR)) / SR * 80)
            add((.05 if h else .07) * nz, tq + h * beat / 2 + (.02 if h else 0))
mus = lp(mus[:N], 3800)
cr = np.zeros(N); idx = rng.integers(0, N, int(total * 6)); cr[idx] = rng.uniform(-.4, .4, len(idx))
mus += lp(hp(cr, 1500), 6000) * .15 + hp(rng.standard_normal(N), 3000) * .0025
mus = mus / np.abs(mus).max()
venv = np.sqrt(np.convolve(voice ** 2, np.ones(4410) / 4410, "same"))
venv = np.convolve(np.minimum(1, venv / .08), np.ones(8820) / 8820, "same")
mus *= 0.19 * (1 - 0.45 * venv)
fade = np.ones(N); fi = int(1.0 * SR); fo = int(2.5 * SR)
fade[:fi] = np.linspace(0, 1, fi); fade[-fo:] = np.linspace(1, 0, fo); mus *= fade
pen = np.zeros(N)
for i in range(len(meta)):
    for a, b in json.load(open(f"{WORK}/out/scene{i}.mp4.pen.json")):
        s, e = int((offs[i] + a) * SR), min(int((offs[i] + b) * SR), N)
        if e <= s: continue
        tt = np.arange(e - s) / SR
        am = np.clip(.55 + .45 * np.sin(2 * np.pi * rng.uniform(5, 9) * tt + rng.uniform(0, 6)), 0, 1) * np.minimum(1, np.minimum(tt, tt[::-1]) / .02)
        pen[s:e] = np.maximum(pen[s:e], am)
pen = bp(rng.standard_normal(N), 1800, 6500) * pen * .035
wh = np.zeros(N)
for o in offs[1:]:
    L = int(.6 * SR); s = int((o - .4) * SR)
    nz = rng.standard_normal(L); tt = np.linspace(0, 1, L); sw = np.zeros(L)
    lo, hi = rng.uniform(250, 400), rng.uniform(1000, 1400)
    for k in range(6):
        seg = slice(k * L // 6, (k + 1) * L // 6)
        sw[seg] = bp(nz, lo + 500 * k, hi + 900 * k)[seg]
    wh[s:s + L] += sw * np.sin(np.pi * tt) ** 2 * .12
mix = voice + mus + pen + wh
mix = np.tanh(mix * 1.1) / np.tanh(1.1)
mix = mix / np.abs(mix).max() * 0.95
sf.write(f"{WORK}/out/mix.wav", np.stack([mix, mix], 1), SR)
```

## Appendix C: voice generation pattern

```python
from kokoro_onnx import Kokoro
k = Kokoro("/home/claude/tts/kokoro.onnx", "/home/claude/tts/voices.bin")
# SCRIPT = [[(sentence, speed, pause), ...] per scene]
# per scene: lead 0.35 s silence; per sentence: a, sr = k.create(txt, voice="am_puck", speed=sp, lang="en-us");
# trim |a|<0.01 at the ends (keep 600 samples before, 1200 after); record {text ("L L M"->"LLM"), start, end};
# append the pause; write vo{i}.wav; meta[i] = {dur: len/sr + 0.25, sents: [...]}; dump meta.json
```