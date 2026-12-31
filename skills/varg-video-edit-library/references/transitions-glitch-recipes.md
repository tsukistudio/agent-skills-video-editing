# Transitions — glitch: full recipes

Full recipes, component credits and sources for Glitch, Chromatic Split, Pixelate and Pixel Dissolve, summarised in transitions.md.

Shared mechanics (CapCut apply steps, HyperFrames `.scene` background, Remotion overlap and shader flags, xfade normalisation and offset) are stated once in transitions.md.

## Glitch

<a id="glitch-transition"></a>The frame tears into displaced slices, colour channels split and noise flickers as A breaks into B.

Built on [Glitch](https://github.com/heygen-com/hyperframes/tree/main/registry/blocks/glitch) by HeyGen (HyperFrames), Apache-2.0. The write-up and recipes are varg's.

Horizontal slice offsets, RGB fringes, block noise and a flicker for a few frames around the cut.

- **When:** Tech, gaming, cyber, music and edgy fashion pieces; "signal lost" moments.
- **Watch out:** Corporate or calm content; long glitches stop reading as an artefact.
- **Timing:** 0.2–0.5 s (CapCut Glitch 0.47 s, RGB Glitch 1.0 s); keep under ~20 frames
- **Also called:** Glitch, RGB Glitch, Color Glitch, Urban Glitch, Signal Glitch 2, TV Flickers, digital glitch, datamosh
- **Card:** https://skills.varg.ai/skills/glitch-transition/

### FFmpeg

Hard cut with RGB split + temporal noise for 0.3 s around it (both filters support `enable`):
```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
"[0:v]trim=0:4,setpts=PTS-STARTPTS[x];[1:v]trim=0:4,setpts=PTS-STARTPTS[y];\
 [x][y]concat=n=2:v=1:a=0,\
rgbashift=rh=-24:bh=24:enable='between(t,3.85,4.15)',\
noise=alls=60:allf=t:enable='between(t,3.85,4.15)'[v]" -map "[v]" out.mp4
```
Add `xfade=transition=pixelize` or `hlslice` for blockier tearing.

### HyperFrames

Shader `glitch` from `@hyperframes/shader-transitions` placed at the cut (t = 4 s):
```html
<div id="s1" class="scene" style="background:#0a0a0a"><video src="a.mp4" muted playsinline></video></div>
<div id="s2" class="scene" style="background:#0a0a0a"><video src="b.mp4" muted playsinline></video></div>
<script src="https://cdn.jsdelivr.net/npm/@hyperframes/shader-transitions/dist/index.global.js"></script>
<script>
  const tl = HyperShader.init({ bgColor: "#0a0a0a", scenes: ["s1", "s2"],
    transitions: [{ time: 4, shader: "glitch", duration: 0.5 }] });
  window.__timelines = window.__timelines || {}; window.__timelines["main"] = tl;
</script>
```
Or install the ready block: `npx hyperframes add glitch`.

### Remotion

remocn `glitchCut()` presentation, 12 frames recommended:
```tsx
import {glitchCut} from '@/components/remocn/glitch-cut';
<TransitionSeries.Transition timing={linearTiming({durationInFrames: 12})} presentation={glitchCut()} />
```
It needs HTML-in-canvas for the full effect (CSS fallback elsewhere); render with `--gl=angle`. GL: `GlitchMemories`, `GlitchDisplace`, `StripDatamoshGlitch`.

### CapCut

Transitions tab → Glitch → Glitch, RGB Glitch, Color Glitch, Urban Glitch, Signal Glitch 2, TV Flickers.

### Components

- Glitch (hyperframes): `npx hyperframes add glitch` · https://skills.varg.ai/component/hf.glitch/
- Glitch Cut (remocn): `npx shadcn@latest add @remocn/glitch-cut` · https://skills.varg.ai/component/remocn.glitch-cut/
- GlitchMemories (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.glitch-memories/
- GlitchDisplace (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.glitch-displace/
- StripDatamoshGlitch (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.strip-datamosh-glitch/
- Pixel Sort (remocn): `npx shadcn@latest add @remocn/pixel-sort` · https://skills.varg.ai/component/remocn.pixel-sort/
- Displacement (remocn): `npx shadcn@latest add @remocn/displacement` · https://skills.varg.ai/component/remocn.displacement/

Sources: [FFmpeg filters: rgbashift](https://ffmpeg.org/ffmpeg-filters.html#rgbashift) · [remocn: Glitch Cut](https://remocn.dev/docs/transitions/glitch-cut) · [HyperFrames: @hyperframes/shader-transitions](https://hyperframes.heygen.com/packages/shader-transitions) · [CapCut Help: transitions](https://www.capcut.com/help/transitions-in-capcut) · [CapCut: transition categories](https://capcut.com/resource/add-video-transition-online) · [CapCut transition names + default durations (VectCut metadata)](https://github.com/sun-guannan/VectCutAPI/blob/main/pyJianYingDraft/metadata/capcut_transition_meta.py) · [CapCut transition names incl. Pro (pyCapCut metadata)](https://github.com/GuanYixuan/pyCapCut/blob/main/pycapcut/metadata/transition_meta.py)

## Chromatic Split

<a id="chromatic-split"></a>Red, green and blue channels pull apart around the cut, then snap back together on the new shot.

Built on [Chromatic Aberration Wipe](https://github.com/heygen-com/hyperframes/tree/main/registry/components/chromatic-aberration-wipe) by HeyGen (HyperFrames), Apache-2.0. The write-up and recipes are varg's.

Colour ghosts offset horizontally or radially for a few frames, with a slight zoom.

- **When:** Fashion, music, tech promos; as a lighter alternative to a full glitch.
- **Watch out:** Large offsets on text; keep the split brief.
- **Timing:** 0.2–0.5 s; peak offset on the cut
- **Also called:** RGB split, chromatic aberration transition, colour fringe, Rainbow Warp
- **Card:** https://skills.varg.ai/skills/chromatic-split/

### FFmpeg

Channel split ramping around a cut (rgbashift supports runtime `enable`; offsets are fixed per window, so stack 2 windows for a ramp):
```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
"[0:v][1:v]concat=n=2:v=1:a=0,\
rgbashift=rh=-10:bh=10:enable='between(t,3.8,3.9)+between(t,4.1,4.2)',\
rgbashift=rh=-30:bh=30:gv=6:enable='between(t,3.9,4.1)'[v]" -map "[v]" out.mp4
```

### HyperFrames

Shader `chromatic-split` from `@hyperframes/shader-transitions` placed at the cut (t = 4 s):
```html
<div id="s1" class="scene" style="background:#0a0a0a"><video src="a.mp4" muted playsinline></video></div>
<div id="s2" class="scene" style="background:#0a0a0a"><video src="b.mp4" muted playsinline></video></div>
<script src="https://cdn.jsdelivr.net/npm/@hyperframes/shader-transitions/dist/index.global.js"></script>
<script>
  const tl = HyperShader.init({ bgColor: "#0a0a0a", scenes: ["s1", "s2"],
    transitions: [{ time: 4, shader: "chromatic-split", duration: 0.5 }] });
  window.__timelines = window.__timelines || {}; window.__timelines["main"] = tl;
</script>
```
Or install the ready block: `npx hyperframes add chromatic-radial-split`. Slide variant: `npx hyperframes add chromatic-aberration-wipe`.

### Remotion

Custom presentation rendering three copies of `children` with `mixBlendMode: 'screen'`, tinted R/G/B via CSS filters and offset by `presentationProgress`; or `@remotion/effects/chromatic-aberration` on a canvas-based `<Video>`.

### CapCut

Transitions tab → Glitch / Distortion → RGB Glitch, Rainbow Warp. Or Effects → Video effects → an RGB split effect for a few frames.

### Components

- Chromatic Aberration Wipe (hyperframes): `npx hyperframes add chromatic-aberration-wipe` · https://skills.varg.ai/component/hf.chromatic-aberration-wipe/
- Chromatic Radial Split (hyperframes): `npx hyperframes add chromatic-radial-split` · https://skills.varg.ai/component/hf.chromatic-radial-split/
- Gravitational Lens (hyperframes): `npx hyperframes add gravitational-lens` · https://skills.varg.ai/component/hf.gravitational-lens/

Sources: [FFmpeg filters: rgbashift](https://ffmpeg.org/ffmpeg-filters.html#rgbashift) · [HyperFrames: @hyperframes/shader-transitions](https://hyperframes.heygen.com/packages/shader-transitions) · [CapCut Help: transitions](https://www.capcut.com/help/transitions-in-capcut) · [CapCut: transition categories](https://capcut.com/resource/add-video-transition-online) · [CapCut transition names + default durations (VectCut metadata)](https://github.com/sun-guannan/VectCutAPI/blob/main/pyJianYingDraft/metadata/capcut_transition_meta.py)

## Pixelate

<a id="pixelate-mosaic"></a>A breaks into ever larger pixels, swaps at the coarsest point, and B sharpens back.

Built on [Pixelize](https://github.com/gl-transitions/gl-transitions/blob/master/transitions/Pixelize.glsl) by gre (gl-transitions), MIT. The write-up and recipes are varg's.

Blocky mosaic grows then shrinks; reads as digital or retro gaming.

- **When:** Gaming, retro, tech, censorship gags.
- **Watch out:** Serious brand films; very large blocks on vertical video lose the subject.
- **Timing:** 0.4–0.8 s (CapCut Mosaic 0.47 s)
- **Also called:** Mosaic, pixelize, 8-bit transition, pixel dissolve
- **Card:** https://skills.varg.ai/skills/pixelate-mosaic/

### FFmpeg

```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
"[0:v]fps=30,settb=AVTB,format=yuv420p[a];[1:v]fps=30,settb=AVTB,format=yuv420p[b];\
[a][b]xfade=transition=pixelize:duration=0.6:offset=4.4[v];\
[0:a][1:a]acrossfade=d=0.6[au]" \
  -map "[v]" -map "[au]" -c:v libx264 -crf 18 -c:a aac out.mp4
```

### HyperFrames

`npx hyperframes add grid-pixelate-wipe`; dithered: `ordered-dither-pass`.

### Remotion

`glTransition({name: 'pixelize'})` (1.x name; `Pixelize` in 2.0) or `@remotion/effects/pixelate` driven by `interpolate()` on a canvas-based `<Video>`.

### CapCut

Transitions tab → Glitch / Basic → Mosaic, Blocks.

### Components

- Pixelize (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.pixelize/
- Mosaic (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.mosaic/
- Grid Pixelate Wipe (hyperframes): `npx hyperframes add grid-pixelate-wipe` · https://skills.varg.ai/component/hf.grid-pixelate-wipe/
- Ordered Dither Pass (hyperframes): `npx hyperframes add ordered-dither-pass` · https://skills.varg.ai/component/hf.ordered-dither-pass/
- Dither Dissolve (remocn): `npx shadcn@latest add @remocn/dither-dissolve` · https://skills.varg.ai/component/remocn.dither-dissolve/

Sources: [FFmpeg filters: xfade](https://ffmpeg.org/ffmpeg-filters.html#xfade) · [@gl-transitions/remotion (README)](https://github.com/gl-transitions/gl-transitions/tree/master/packages/remotion) · [CapCut Help: transitions](https://www.capcut.com/help/transitions-in-capcut) · [CapCut: transition categories](https://capcut.com/resource/add-video-transition-online) · [CapCut transition names + default durations (VectCut metadata)](https://github.com/sun-guannan/VectCutAPI/blob/main/pyJianYingDraft/metadata/capcut_transition_meta.py)

## Pixel Dissolve

<a id="xfade-pixel-dissolve"></a>A dithered dissolve: B appears pixel by pixel in random noise instead of a smooth fade.

Built on [Dither Dissolve](https://remocn.dev/r/dither-dissolve.json) by Kapish Dima (remocn), MIT. The write-up and recipes are varg's.

Speckles of the new shot spread over the old one like digital noise until it is gone.

- **When:** Retro, glitchy or game-styled edits; a lo-fi alternative to a cross dissolve.
- **Watch out:** Small output sizes: below 720p the noise looks like a compression error.
- **Timing:** 0.5–0.8 s.
- **Also called:** Noise dissolve, Dither dissolve
- **Card:** https://skills.varg.ai/skills/xfade-pixel-dissolve/

### FFmpeg

```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
 "[0:v]fps=30,scale=1920:1080,setsar=1,settb=AVTB,format=yuv420p[a];[1:v]fps=30,scale=1920:1080,setsar=1,settb=AVTB,format=yuv420p[b];\
  [a][b]xfade=transition=dissolve:duration=0.5:offset=4.5[v];[0:a][1:a]acrossfade=d=0.5[a]" \
 -map "[v]" -map "[a]" out.mp4
```

### HyperFrames

`npx hyperframes add ordered-dither-pass` for a Bayer dither, or `halftone-dissolve`.

### Components

- Dither Dissolve (remocn): `npx shadcn@latest add @remocn/dither-dissolve` · https://skills.varg.ai/component/remocn.dither-dissolve/
- Ordered Dither Pass (hyperframes): `npx hyperframes add ordered-dither-pass` · https://skills.varg.ai/component/hf.ordered-dither-pass/

Sources: [FFmpeg filters: xfade](https://ffmpeg.org/ffmpeg-filters.html#xfade) · [FFmpeg xfade gallery (trac wiki)](https://trac.ffmpeg.org/wiki/Xfade)
