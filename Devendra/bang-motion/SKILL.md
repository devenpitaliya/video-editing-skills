---
name: "bang-motion"
description: "Browser motion graphics that move like video, not slides: openers, promos, bumpers, kinetic typography, explainers. Output is one autoplaying index.html (GSAP), with MP4 export available."
---

# Bang Motion (wrapper for bangtutorial/bang-motion, MIT, v1.19.0)

Use this when Dev asks for a motion graphic, opener, promo, intro/outro, bumper/logo sting, kinetic typography, lower third, or an animated explainer. Also use it when a web animation "looks like a PPT" and needs to feel cinematic, or when an HTML animation needs rendering to MP4.

The real skill lives in the upstream repo: SKILL.md plus references/, assets/ starters and scripts/. This wrapper fetches the repo and follows it.

## Step 1: fetch the package (once per session)

```bash
mkdir -p ~/skills-src && cd ~/skills-src
[ -d bang-motion ] || git clone https://github.com/bangtutorial/bang-motion.git
cd bang-motion && git checkout -q c1aa65e921c970d858705fcb4a53a8294d1a4131 2>/dev/null || true
```

If the pinned commit is gone, stay on the default branch and say which version (from .claude-plugin/plugin.json) you used.

## Step 2: read before writing any code

1. Read `SKILL.md` in full. It is in Indonesian, so translate it for yourself. Its laws are binding: anti-PPT structural checks, deterministic timeline, style taken from the brand, living text and a background that stays under the text, and the pre-handoff checklist.
2. Read `references/anti-ppt.md` before designing any scene.
3. Then read by job type:
   - opener/promo/bumper/kinetic type: `references/opener-konsep.md` + `references/techniques.md`, start from `assets/starter-opener.html`
   - explainer: `references/explainer.md` (follow its "Langkah nol"), start from the matching `assets/starter-explainer-*.html`
   - cartoon stage explainer: `references/kartun-panggung.md` + `assets/starter-explainer-panggung.html`
   - structure questions: `references/architecture.md`

## Step 3: workflow (summary of upstream)

1. Identify the job type. Ask one combined question covering only what can't be derived: aspect ratio, duration, VO/music, and the style (for explainers).
2. Write the style brief and a rundown table (`sec | scene | line | visual`) and show both to Dev before writing code. The brief covers theme, 3 candidate concepts with one picked, palette hex values from the brand with their source, a display font with character (not Inter/Poppins/Roboto/Montserrat), background motion, a motion signature, and one hero moment.
3. Copy the right starter and immediately swap its placeholder grey, fonts and background for the brief's choices.
4. Build the scenes using techniques.md recipes. Keep everything a pure function of `tl.time()`: no `Date.now()` or `Math.random()`.
5. Verify visually. Snap 6 to 20 key seconds with `scripts/snap.mjs` (needs node + puppeteer; install if missing), make a contact sheet, look at it, fix, and re-snap.
6. Deliver ONE self-contained `index.html` with inline CSS/JS, CDN libraries, no player UI, autoplay and loop (`?debug=1` gives the scrub panel). Export MP4 only when asked, via `scripts/export-frames.mjs` + ffmpeg.
7. For explainers, the closing message includes the full VO script and asks Dev to send the recorded audio back for sync.

## Dev's defaults

- Most output is for Instagram reels, so ask about 9:16 versus the upstream 16:9 default. Keep text at 30 px or larger on a 1080 stage.
- Keep on-screen copy and replies in English unless Dev asks otherwise; the upstream Indonesian is reference only.
- For Consano Homoeopathy videos, put the official logo (transparent background) in a top corner of every scene and on the end card.
- Send the final index.html (and MP4 if made) with SendUserFile.