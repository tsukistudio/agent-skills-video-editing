# Transitions — wipes and slides: full recipes

Full recipes, component credits and sources for Slide / Push, Wipe, Gradient (Luma) Wipe, Cover and Reveal, Soft-Edge Wipe, Color-Distance Blend, Diagonal Wipe and Corner Wipe, summarised in transitions.md.

Shared mechanics (CapCut apply steps, HyperFrames `.scene` background, Remotion overlap and shader flags, xfade normalisation and offset) are stated once in transitions.md.

## Slide / Push

<a id="slide-push"></a>B pushes A out of frame (push), slides over it (cover) or A slides away to reveal B (reveal).

Built on [Directional Wipe](https://github.com/heygen-com/hyperframes/tree/main/registry/components/directional-wipe) by HeyGen (HyperFrames), Apache-2.0. The write-up and recipes are varg's.

Hard-edged panels move in one direction; reads like swiping between cards or pages.

- **When:** Lists, steps, app demos, editorial and corporate explainers; "next point".
- **Watch out:** Mixing directions randomly; keep one direction for "forward".
- **Timing:** 0.3–0.5 s (CapCut Slide/Left/Right 0.47 s), power3.inOut
- **Also called:** Slide, Left, Right, Up, Push Away 2, push transition, cover, reveal
- **Card:** https://skills.varg.ai/skills/slide-push/

### FFmpeg

```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
"[0:v]fps=30,settb=AVTB,format=yuv420p[a];[1:v]fps=30,settb=AVTB,format=yuv420p[b];\
[a][b]xfade=transition=slideleft:duration=0.4:offset=4.6[v];\
[0:a][1:a]acrossfade=d=0.4[au]" \
  -map "[v]" -map "[au]" -c:v libx264 -crf 18 -c:a aac out.mp4
```
Push = `slideleft|slideright|slideup|slidedown`; cover = `coverleft…coverdown`; reveal = `revealleft…revealdown`; soft-edged wipe = `smoothleft…`.

### HyperFrames

```js
tl.to("#s1", { x: -1920, duration: 0.5, ease: "power3.inOut" }, T);
tl.fromTo("#s2", { x: 1920, opacity: 1 }, { x: 0, duration: 0.5, ease: "power3.inOut" }, T);
```
Blocks: `directional-wipe`, `transitions-push`, `transitions-cover`; elastic: `rubber-band-bumper`.

### Remotion

```tsx
import {TransitionSeries, linearTiming, springTiming} from '@remotion/transitions';
import {slide} from '@remotion/transitions/slide';

<TransitionSeries>
  <TransitionSeries.Sequence durationInFrames={90}><ShotA /></TransitionSeries.Sequence>
  <TransitionSeries.Transition presentation={slide({direction: 'from-right'})} timing={springTiming({config: {damping: 200}, durationInFrames: 15})} />
  <TransitionSeries.Sequence durationInFrames={90}><ShotB /></TransitionSeries.Sequence>
</TransitionSeries>
```
`slide()` is also the default presentation; directions: from-left, from-right, from-top, from-bottom.

### CapCut

Transitions tab → Slide → Slide, Left, Right, Up, Push Away 2, Corner Slide.

### Components

- Directional Wipe (hyperframes): `npx hyperframes add directional-wipe` · https://skills.varg.ai/component/hf.directional-wipe/
- Push Transitions (hyperframes): `npx hyperframes add transitions-push` · https://skills.varg.ai/component/hf.transitions-push/
- Cover Transitions (hyperframes): `npx hyperframes add transitions-cover` · https://skills.varg.ai/component/hf.transitions-cover/
- Slide Swap (remocn): `npx shadcn@latest add @remocn/slide-swap` · https://skills.varg.ai/component/remocn.slide-swap/
- Rubber Band Bumper (hyperframes): `npx hyperframes add rubber-band-bumper` · https://skills.varg.ai/component/hf.rubber-band-bumper/

Sources: [FFmpeg filters: xfade](https://ffmpeg.org/ffmpeg-filters.html#xfade) · [Remotion: presentations](https://www.remotion.dev/docs/transitions/presentations) · [CapCut Help: transitions](https://www.capcut.com/help/transitions-in-capcut) · [CapCut: transition categories](https://capcut.com/resource/add-video-transition-online) · [CapCut transition names + default durations (VectCut metadata)](https://github.com/sun-guannan/VectCutAPI/blob/main/pyJianYingDraft/metadata/capcut_transition_meta.py) · [CapCut transition names incl. Pro (pyCapCut metadata)](https://github.com/GuanYixuan/pyCapCut/blob/main/pycapcut/metadata/transition_meta.py)

## Wipe

<a id="wipe"></a>A moving edge replaces A with B across the frame while both images stay still.

Built on [Directional Wipe](https://github.com/heygen-com/hyperframes/tree/main/registry/components/directional-wipe) by HeyGen (HyperFrames), Apache-2.0. The write-up and recipes are varg's.

A straight (or soft) line travels across; on one side A, on the other B.

- **When:** Classic "meanwhile", retro TV, comparisons and before/after.
- **Watch out:** Diagonal and corner wipes in serious content can look dated.
- **Timing:** 0.4–0.8 s (CapCut Wipe Left/Right 0.47 s), linear or ease-in-out
- **Also called:** Wipe Left, Wipe Right, Wipe Up, linear wipe, edge wipe
- **Card:** https://skills.varg.ai/skills/wipe/

### FFmpeg

```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
"[0:v]fps=30,settb=AVTB,format=yuv420p[a];[1:v]fps=30,settb=AVTB,format=yuv420p[b];\
[a][b]xfade=transition=wipeleft:duration=0.5:offset=4.5[v];\
[0:a][1:a]acrossfade=d=0.5[au]" \
  -map "[v]" -map "[au]" -c:v libx264 -crf 18 -c:a aac out.mp4
```
Others: wiperight, wipeup, wipedown, wipetl/wipetr/wipebl/wipebr, diagtl…diagbr, smoothleft… (soft edge).

### HyperFrames

Clip-path wipe on the incoming wrapper:
```js
tl.fromTo("#s2", { clipPath: "polygon(0 0,0 0,0 100%,0 100%)", opacity: 1 },
  { clipPath: "polygon(0 0,100% 0,100% 100%,0 100%)", duration: 0.5, ease: "power2.inOut" }, T);
```
Comparison divider: `before-after-wipe`.

### Remotion

```tsx
import {TransitionSeries, linearTiming, springTiming} from '@remotion/transitions';
import {wipe} from '@remotion/transitions/wipe';

<TransitionSeries>
  <TransitionSeries.Sequence durationInFrames={90}><ShotA /></TransitionSeries.Sequence>
  <TransitionSeries.Transition presentation={wipe({direction: 'from-left'})} timing={linearTiming({durationInFrames: 20})} />
  <TransitionSeries.Sequence durationInFrames={90}><ShotB /></TransitionSeries.Sequence>
</TransitionSeries>
```
wipe() directions include diagonals: from-top-left, from-top-right, from-bottom-left, from-bottom-right.

### CapCut

Transitions tab → Slide / Basic → Wipe Left, Wipe Right, Wipe Up.

### Components

- Directional Wipe (hyperframes): `npx hyperframes add directional-wipe` · https://skills.varg.ai/component/hf.directional-wipe/
- Before After Wipe (hyperframes): `npx hyperframes add before-after-wipe` · https://skills.varg.ai/component/hf.before-after-wipe/
- DirectionalWarp (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.directional-warp/
- Wind (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.wind/
- Caret Wipe (remocn): `npx shadcn@latest add @remocn/caret-wipe` · https://skills.varg.ai/component/remocn.caret-wipe/
- Wave Wipe (remocn): `npx shadcn@latest add @remocn/wave-wipe` · https://skills.varg.ai/component/remocn.wave-wipe/

Sources: [FFmpeg filters: xfade](https://ffmpeg.org/ffmpeg-filters.html#xfade) · [Remotion: presentations](https://www.remotion.dev/docs/transitions/presentations) · [CapCut Help: transitions](https://www.capcut.com/help/transitions-in-capcut) · [CapCut: transition categories](https://capcut.com/resource/add-video-transition-online) · [CapCut transition names + default durations (VectCut metadata)](https://github.com/sun-guannan/VectCutAPI/blob/main/pyJianYingDraft/metadata/capcut_transition_meta.py)

## Gradient (Luma) Wipe

<a id="luma-gradient-wipe"></a>B appears in the order of a grayscale map (gradient, noise or the image's own brightness).

Built on [Domain Warp Dissolve](https://github.com/heygen-com/hyperframes/tree/main/registry/blocks/domain-warp-dissolve) by HeyGen (HyperFrames), Apache-2.0. The write-up and recipes are varg's.

Dark-to-light areas switch first, giving soft, organic or shaped reveals instead of one straight edge.

- **When:** Elegant scene changes, nature, dreamy edits; custom shapes from any grayscale matte.
- **Watch out:** Noisy mattes on noisy footage look like compression artefacts.
- **Timing:** 0.6–1.2 s (CapCut Gradient Wipe 0.47 s)
- **Also called:** Gradient Wipe, luma wipe, luma fade, noise dissolve, Dissolve II
- **Card:** https://skills.varg.ai/skills/luma-gradient-wipe/

### FFmpeg

Soft diagonal luma wipe with an xfade custom expression (0.15 softness band):
```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
"[0:v]fps=30,settb=AVTB,format=yuv420p[a];[1:v]fps=30,settb=AVTB,format=yuv420p[b];\
 [a][b]xfade=transition=custom:duration=0.8:offset=4.2:\
expr='A*clip(((X/W+Y/H)/2-(1-P)*1.15+0.15)/0.15,0,1)+B*(1-clip(((X/W+Y/H)/2-(1-P)*1.15+0.15)/0.15,0,1))'[v]" -map "[v]" out.mp4
```
For an arbitrary matte use `maskedmerge` with a thresholded matte video, or GL `LumaWipe` via editly (1.x `luma`).

### HyperFrames

Shader `domain-warp` from `@hyperframes/shader-transitions` placed at the cut (t = 4 s):
```html
<div id="s1" class="scene" style="background:#0a0a0a"><video src="a.mp4" muted playsinline></video></div>
<div id="s2" class="scene" style="background:#0a0a0a"><video src="b.mp4" muted playsinline></video></div>
<script src="https://cdn.jsdelivr.net/npm/@hyperframes/shader-transitions/dist/index.global.js"></script>
<script>
  const tl = HyperShader.init({ bgColor: "#0a0a0a", scenes: ["s1", "s2"],
    transitions: [{ time: 4, shader: "domain-warp", duration: 0.8 }] });
  window.__timelines = window.__timelines || {}; window.__timelines["main"] = tl;
</script>
```
Or install the ready block: `npx hyperframes add domain-warp-dissolve`.

### Remotion

```tsx
import {TransitionSeries, linearTiming, springTiming} from '@remotion/transitions';
import {dissolve} from '@remotion/transitions/dissolve';

<TransitionSeries>
  <TransitionSeries.Sequence durationInFrames={90}><ShotA /></TransitionSeries.Sequence>
  <TransitionSeries.Transition presentation={dissolve({})} timing={linearTiming({durationInFrames: 24})} />
  <TransitionSeries.Sequence durationInFrames={90}><ShotB /></TransitionSeries.Sequence>
</TransitionSeries>
```
Remotion's `dissolve` is a shader dissolve with a glowing edge (lineWidth, spreadColor, hotColor), not a plain crossfade.

### CapCut

Transitions tab → Basic / Mask → Gradient Wipe, Dissolve II, Dissolve III.

### Components

- Domain Warp Dissolve (hyperframes): `npx hyperframes add domain-warp-dissolve` · https://skills.varg.ai/component/hf.domain-warp-dissolve/
- Perlin Dissolve (remocn): `npx shadcn@latest add @remocn/perlin-dissolve` · https://skills.varg.ai/component/remocn.perlin-dissolve/
- Warp Dissolve (remocn): `npx shadcn@latest add @remocn/warp-dissolve` · https://skills.varg.ai/component/remocn.warp-dissolve/
- Grain Dissolve (remocn): `npx shadcn@latest add @remocn/grain-dissolve` · https://skills.varg.ai/component/remocn.grain-dissolve/
- LuminanceMelt (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.luminance-melt/

Sources: [FFmpeg filters: xfade](https://ffmpeg.org/ffmpeg-filters.html#xfade) · [Remotion: presentations](https://www.remotion.dev/docs/transitions/presentations) · [HyperFrames: @hyperframes/shader-transitions](https://hyperframes.heygen.com/packages/shader-transitions) · [CapCut Help: transitions](https://www.capcut.com/help/transitions-in-capcut) · [CapCut: transition categories](https://capcut.com/resource/add-video-transition-online) · [CapCut transition names + default durations (VectCut metadata)](https://github.com/sun-guannan/VectCutAPI/blob/main/pyJianYingDraft/metadata/capcut_transition_meta.py)

## Cover and Reveal

<a id="xfade-cover-reveal"></a>B slides in over a still A (cover), or A slides away to uncover B (reveal). Variants: cover*/reveal* in four directions.

Built on [Cover Transitions](https://github.com/heygen-com/hyperframes/tree/main/registry/blocks/transitions-cover) by HeyGen (HyperFrames), Apache-2.0. The write-up and recipes are varg's.

One shot stays put while the other moves over or off it, like a card sliding over a card.

- **When:** Stacking scenes in a product walkthrough, deck-style explainers, card-based layouts.
- **Watch out:** Covering with a shot whose edge has no shadow — the layers look flat; add a soft shadow in HTML engines.
- **Timing:** 0.4–0.6 s, ease-out on cover, ease-in on reveal.
- **Also called:** Cover (CapCut), Uncover, Slide over
- **Card:** https://skills.varg.ai/skills/xfade-cover-reveal/

### FFmpeg

```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
 "[0:v]fps=30,scale=1920:1080,setsar=1,settb=AVTB,format=yuv420p[a];[1:v]fps=30,scale=1920:1080,setsar=1,settb=AVTB,format=yuv420p[b];\
  [a][b]xfade=transition=coverleft:duration=0.5:offset=4.5[v];[0:a][1:a]acrossfade=d=0.5[a]" \
 -map "[v]" -map "[a]" out.mp4
```

### HyperFrames

`npx hyperframes add transitions-cover` shows the family; tween the top clip's x with a box-shadow on it.

### CapCut

Transitions → Slide → **Cover** / **Uncover**.

### Components

- Cover Transitions (hyperframes): `npx hyperframes add transitions-cover` · https://skills.varg.ai/component/hf.transitions-cover/

Sources: [FFmpeg filters: xfade](https://ffmpeg.org/ffmpeg-filters.html#xfade) · [FFmpeg xfade gallery (trac wiki)](https://trac.ffmpeg.org/wiki/Xfade)

## Soft-Edge Wipe

<a id="xfade-smooth-wipe"></a>A wipe with a wide, feathered edge so the two shots blend along a gradient. Variants: smoothleft/right/up/down.

Built on [Colorama Wipe](https://github.com/heygen-com/hyperframes/tree/main/registry/components/colorama-wipe) by HeyGen (HyperFrames), Apache-2.0. The write-up and recipes are varg's.

A blurred band moves across the frame, mixing A and B inside it.

- **When:** When a hard wipe is too graphic but a dissolve is too slow: travel, landscapes, lifestyle b-roll.
- **Watch out:** Using it between two busy shots: the blend band turns to mush.
- **Timing:** 0.6–1 s.
- **Also called:** Gradient wipe, Feather wipe
- **Card:** https://skills.varg.ai/skills/xfade-smooth-wipe/

### FFmpeg

```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
 "[0:v]fps=30,scale=1920:1080,setsar=1,settb=AVTB,format=yuv420p[a];[1:v]fps=30,scale=1920:1080,setsar=1,settb=AVTB,format=yuv420p[b];\
  [a][b]xfade=transition=smoothleft:duration=0.5:offset=4.5[v];[0:a][1:a]acrossfade=d=0.5[a]" \
 -map "[v]" -map "[a]" out.mp4
```

### HyperFrames

Mask the incoming clip with an animated linear-gradient: `maskImage: linear-gradient(90deg, #000 40%, transparent 60%)` and tween the mask position.

### CapCut

Transitions → Basic → **Gradient wipe**.

### Components

- Colorama Wipe (hyperframes): `npx hyperframes add colorama-wipe` · https://skills.varg.ai/component/hf.colorama-wipe/

Sources: [FFmpeg filters: xfade](https://ffmpeg.org/ffmpeg-filters.html#xfade) · [FFmpeg xfade gallery (trac wiki)](https://trac.ffmpeg.org/wiki/Xfade)

## Color-Distance Blend

<a id="xfade-distance"></a>A blend that swaps pixels by how different their colours are, so similar areas change first.

Built on [Cross Warp Morph](https://github.com/heygen-com/hyperframes/tree/main/registry/blocks/cross-warp-morph) by HeyGen (HyperFrames), Apache-2.0. The write-up and recipes are varg's.

Shapes of B emerge where A and B already share colours, then the rest follows: a soft, organic morph.

- **When:** Two shots with matching palettes or composition: sky to sky, face to face.
- **Watch out:** Using it on unrelated shots, where it looks like a muddy dissolve.
- **Timing:** 0.8–1.2 s.
- **Also called:** Morph blend
- **Card:** https://skills.varg.ai/skills/xfade-distance/

### FFmpeg

```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
 "[0:v]fps=30,scale=1920:1080,setsar=1,settb=AVTB,format=yuv420p[a];[1:v]fps=30,scale=1920:1080,setsar=1,settb=AVTB,format=yuv420p[b];\
  [a][b]xfade=transition=distance:duration=0.5:offset=4.5[v];[0:a][1:a]acrossfade=d=0.5[a]" \
 -map "[v]" -map "[a]" out.mp4
```

### HyperFrames

Closest: the `cross-warp-morph` or `domain-warp-dissolve` shader transitions.

### Components

- Cross Warp Morph (hyperframes): `npx hyperframes add cross-warp-morph` · https://skills.varg.ai/component/hf.cross-warp-morph/
- Morph (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.morph/

Sources: [FFmpeg filters: xfade](https://ffmpeg.org/ffmpeg-filters.html#xfade) · [FFmpeg xfade gallery (trac wiki)](https://trac.ffmpeg.org/wiki/Xfade)

## Diagonal Wipe

<a id="xfade-diagonal-wipe"></a>A wipe that enters from a corner on a diagonal. Variants: diagtl, diagtr, diagbl, diagbr.

Built on [DirectionalWarp](https://github.com/gl-transitions/gl-transitions/blob/master/transitions/DirectionalWarp.glsl) by pschroen (gl-transitions), MIT. The write-up and recipes are varg's.

A slanted edge sweeps from one corner to the opposite one.

- **When:** Sports, energetic promos, splitting attention between two subjects.
- **Watch out:** Following a diagonal wipe with a horizontal one — pick one geometry per video.
- **Timing:** 0.4–0.6 s.
- **Also called:** Diagonal (CapCut), Slash wipe
- **Card:** https://skills.varg.ai/skills/xfade-diagonal-wipe/

### FFmpeg

```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
 "[0:v]fps=30,scale=1920:1080,setsar=1,settb=AVTB,format=yuv420p[a];[1:v]fps=30,scale=1920:1080,setsar=1,settb=AVTB,format=yuv420p[b];\
  [a][b]xfade=transition=diagtl:duration=0.5:offset=4.5[v];[0:a][1:a]acrossfade=d=0.5[a]" \
 -map "[v]" -map "[a]" out.mp4
```

### HyperFrames

Clip-path polygon tween from a corner, or `glt.directional-warp` for a smeared diagonal.

### Remotion

```tsx
<TransitionSeries.Transition presentation={wipe({ direction: 'from-top-left' })} timing={linearTiming({ durationInFrames: 15 })} />
```

### CapCut

Transitions → Slide → **Diagonal wipe**.

### Components

- DirectionalWarp (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.directional-warp/

Sources: [FFmpeg filters: xfade](https://ffmpeg.org/ffmpeg-filters.html#xfade) · [FFmpeg xfade gallery (trac wiki)](https://trac.ffmpeg.org/wiki/Xfade) · [Remotion transition presentations](https://www.remotion.dev/docs/transitions/presentations)

## Corner Wipe

<a id="xfade-corner-wipe"></a>A rectangle grows from one corner until B fills the frame. Variants: wipetl, wipetr, wipebl, wipebr.

The new shot appears as a box anchored to a corner that expands to full screen.

- **When:** Picture-in-picture moments, reveals that start from a UI corner, retro TV edits.
- **Watch out:** Starting from a corner where nothing happens in shot B.
- **Timing:** 0.5–0.7 s.
- **Also called:** Corner reveal
- **Card:** https://skills.varg.ai/skills/xfade-corner-wipe/

### FFmpeg

```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
 "[0:v]fps=30,scale=1920:1080,setsar=1,settb=AVTB,format=yuv420p[a];[1:v]fps=30,scale=1920:1080,setsar=1,settb=AVTB,format=yuv420p[b];\
  [a][b]xfade=transition=wipetl:duration=0.5:offset=4.5[v];[0:a][1:a]acrossfade=d=0.5[a]" \
 -map "[v]" -map "[a]" out.mp4
```

### HyperFrames

Clip-path `inset(0 100% 100% 0)` → `inset(0)` with ease-out.

Sources: [FFmpeg filters: xfade](https://ffmpeg.org/ffmpeg-filters.html#xfade) · [FFmpeg xfade gallery (trac wiki)](https://trac.ffmpeg.org/wiki/Xfade)
