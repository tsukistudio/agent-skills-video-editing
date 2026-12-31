# Transitions — masks and shape reveals: full recipes

Full recipes, component credits and sources for Circle Iris, Heart Mask, Ink and Brush Reveal, Circle Crop Through Black and Box Crop Through Black, summarised in transitions.md.

Shared mechanics (CapCut apply steps, HyperFrames `.scene` background, Remotion overlap and shader flags, xfade normalisation and offset) are stated once in transitions.md.

## Circle Iris

<a id="circle-iris"></a>B opens from (or A closes into) a growing circle, like an old-cartoon iris or a lens opening.

Built on [SDF Iris](https://github.com/heygen-com/hyperframes/tree/main/registry/blocks/sdf-iris) by HeyGen (HyperFrames), Apache-2.0. The write-up and recipes are varg's.

A circular window expands from the subject or the centre until B fills the frame.

- **When:** Spotlighting a subject, playful and retro edits, focus on a product.
- **Watch out:** Off-centre irises that cut through faces; centre the circle on the subject.
- **Timing:** 0.5–0.8 s, ease-in-out (hold 2–6 frames as a dot for the cartoon iris)
- **Also called:** circle mask, iris wipe, iris in, iris out, circle open, Circular Slices II
- **Card:** https://skills.varg.ai/skills/circle-iris/

### FFmpeg

```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
"[0:v]fps=30,settb=AVTB,format=yuv420p[a];[1:v]fps=30,settb=AVTB,format=yuv420p[b];\
[a][b]xfade=transition=circleopen:duration=0.6:offset=4.4[v];\
[0:a][1:a]acrossfade=d=0.6[au]" \
  -map "[v]" -map "[au]" -c:v libx264 -crf 18 -c:a aac out.mp4
```
`circleclose` shrinks a circle; `circlecrop` irises out to black and back in. Off-centre: `transition=custom:expr='if(lt(hypot(X-800,Y-400),(1-P)*1600),B,A)'` (P runs 1→0 during xfade).

### HyperFrames

Shader `sdf-iris` from `@hyperframes/shader-transitions` placed at the cut (t = 4 s):
```html
<div id="s1" class="scene" style="background:#0a0a0a"><video src="a.mp4" muted playsinline></video></div>
<div id="s2" class="scene" style="background:#0a0a0a"><video src="b.mp4" muted playsinline></video></div>
<script src="https://cdn.jsdelivr.net/npm/@hyperframes/shader-transitions/dist/index.global.js"></script>
<script>
  const tl = HyperShader.init({ bgColor: "#0a0a0a", scenes: ["s1", "s2"],
    transitions: [{ time: 4, shader: "sdf-iris", duration: 0.7 }] });
  window.__timelines = window.__timelines || {}; window.__timelines["main"] = tl;
</script>
```
Or install the ready block: `npx hyperframes add sdf-iris`. CSS: `npx hyperframes add iris-reveal` (clip-path circle from an authored origin).

### Remotion

```tsx
import {TransitionSeries, linearTiming, springTiming} from '@remotion/transitions';
import {iris} from '@remotion/transitions/iris';

<TransitionSeries>
  <TransitionSeries.Sequence durationInFrames={90}><ShotA /></TransitionSeries.Sequence>
  <TransitionSeries.Transition presentation={iris({width: 1920, height: 1080})} timing={linearTiming({durationInFrames: 20})} />
  <TransitionSeries.Sequence durationInFrames={90}><ShotB /></TransitionSeries.Sequence>
</TransitionSeries>
```
`iris()` requires `width` and `height` (the composition size).

### CapCut

Transitions tab → Mask → circle-shaped mask transitions (e.g. Circular Slices II). Hand-made: add a Mask → Circle on B and keyframe its size from 0 to full.

### Components

- SDF Iris (hyperframes): `npx hyperframes add sdf-iris` · https://skills.varg.ai/component/hf.sdf-iris/
- Iris Reveal (hyperframes): `npx hyperframes add iris-reveal` · https://skills.varg.ai/component/hf.iris-reveal/
- Iris Wipe (remocn): `npx shadcn@latest add @remocn/iris-wipe` · https://skills.varg.ai/component/remocn.iris-wipe/
- Radial Transitions (hyperframes): `npx hyperframes add transitions-radial` · https://skills.varg.ai/component/hf.transitions-radial/

Sources: [FFmpeg filters: xfade](https://ffmpeg.org/ffmpeg-filters.html#xfade) · [Remotion: presentations](https://www.remotion.dev/docs/transitions/presentations) · [HyperFrames: @hyperframes/shader-transitions](https://hyperframes.heygen.com/packages/shader-transitions) · [CapCut Help: transitions](https://www.capcut.com/help/transitions-in-capcut) · [CapCut: transition categories](https://capcut.com/resource/add-video-transition-online) · [CapCut transition names + default durations (VectCut metadata)](https://github.com/sun-guannan/VectCutAPI/blob/main/pyJianYingDraft/metadata/capcut_transition_meta.py)

## Heart Mask

<a id="heart-mask"></a>B appears through a heart shape that grows to fill the frame. Social, playful and romantic.

A heart-shaped window opens from the centre and expands until B covers everything.

- **When:** Couples, weddings, Valentine's, "favourite" moments, social posts.
- **Watch out:** Anything serious or corporate.
- **Timing:** 0.5–0.8 s, ease-out
- **Also called:** heart wipe, heart transition, love transition
- **Card:** https://skills.varg.ai/skills/heart-mask/

### FFmpeg

xfade custom expression with an implicit heart curve (P runs 1→0, so the heart grows as P falls):
```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
"[0:v]fps=30,settb=AVTB,format=yuv420p[a];[1:v]fps=30,settb=AVTB,format=yuv420p[b];\
 [a][b]xfade=transition=custom:duration=0.7:offset=4.3:\
expr='if(lte(pow(pow((X-W/2)/(W*(1-P)+1),2)+pow((H/2-Y)/(W*(1-P)+1),2)-0.09,3)-pow((X-W/2)/(W*(1-P)+1),2)*pow((H/2-Y)/(W*(1-P)+1),3),0),B,A)'[v]" -map "[v]" out.mp4
```

### HyperFrames

Tween an SVG heart `clipPath` (or a CSS `mask-image` of a heart) on the incoming scene from scale 0 to 4, transform-origin centre.

### Remotion

`glTransition({name: 'heart'})` with @gl-transitions/remotion 0.1.0 (1.x name; `HeartWipe` in gl-transitions 2.0).

### CapCut

Transitions tab → Mask / Social media → heart-shaped transitions (names vary by version). Hand-made: Mask → Heart on B, keyframe its size.

Sources: [FFmpeg filters: xfade](https://ffmpeg.org/ffmpeg-filters.html#xfade) · [@gl-transitions/remotion (README)](https://github.com/gl-transitions/gl-transitions/tree/master/packages/remotion) · [gl-transitions 2.0 changelog (renames)](https://github.com/gl-transitions/gl-transitions/blob/master/packages/gl-transitions/CHANGELOG.md) · [CapCut Help: transitions](https://www.capcut.com/help/transitions-in-capcut) · [CapCut: transition categories](https://capcut.com/resource/add-video-transition-online) · [CapCut transition names + default durations (VectCut metadata)](https://github.com/sun-guannan/VectCutAPI/blob/main/pyJianYingDraft/metadata/capcut_transition_meta.py)

## Ink and Brush Reveal

<a id="ink-brush"></a>An organic ink blot, brush stroke or smoke plume spreads over A and B shows through the painted area.

Built on [Scribble Transition](https://github.com/heygen-com/hyperframes/tree/main/registry/blocks/hw-scribble-transition) by HeyGen (HyperFrames), Apache-2.0. The write-up and recipes are varg's.

Irregular, hand-made edges bloom across the frame, unlike geometric wipes.

- **When:** Art, travel, food, Asian-inspired themes, creative portfolios.
- **Watch out:** Tech and data content; low-resolution matte assets with visible pixel edges.
- **Timing:** 0.5–2.0 s (CapCut White Ink 0.47 s, Reveal Brush 2.0 s)
- **Also called:** White Ink, Reveal Brush, ink transition, brush stroke transition, paint reveal, Black smoke, White smoke
- **Card:** https://skills.varg.ai/skills/ink-brush/

### FFmpeg

Use an ink/brush matte video (white paint on black) as the mask:
```bash
ffmpeg -i a.mp4 -i b.mp4 -i ink_matte.mp4 -filter_complex \
"[0:v]fps=30,settb=AVTB,format=yuv420p,scale=1280:720[a];[1:v]fps=30,settb=AVTB,format=yuv420p,scale=1280:720[b];\
 [2:v]fps=30,settb=AVTB,format=yuv420p,scale=1280:720,format=gray,format=yuv420p[m];\
 [a][b][m]maskedmerge[v]" -map "[v]" out.mp4
```
(maskedmerge shows B where the matte is white; align the matte's start with `setpts=PTS-STARTPTS+<cut>/TB` and pad with black.)

### HyperFrames

`npx hyperframes add hw-scribble-transition` (scribble bands cover the frame, the host cuts beneath, then clear); smoke-like organic: `domain-warp-dissolve`.

### Remotion

`glTransition({name: 'luma', textures: {luma: staticFile('brush.png')}})` animates a luma matte image (1.x name `luma`, 2.0 `LumaWipe`); or a custom presentation using a matte `<Video>` as CSS `mask-image`.

### CapCut

Transitions tab → Mask / Overlay → White Ink, Reveal Brush, Black smoke, White smoke.

### Components

- Scribble Transition (hyperframes): `npx hyperframes add hw-scribble-transition` · https://skills.varg.ai/component/hf.hw-scribble-transition/
- Domain Warp Dissolve (hyperframes): `npx hyperframes add domain-warp-dissolve` · https://skills.varg.ai/component/hf.domain-warp-dissolve/
- Smoke Dissolve (remocn): `npx shadcn@latest add @remocn/smoke-dissolve` · https://skills.varg.ai/component/remocn.smoke-dissolve/
- Paper Tear (remocn): `npx shadcn@latest add @remocn/paper-tear` · https://skills.varg.ai/component/remocn.paper-tear/

Sources: [@gl-transitions/remotion (README)](https://github.com/gl-transitions/gl-transitions/tree/master/packages/remotion) · [CapCut Help: transitions](https://www.capcut.com/help/transitions-in-capcut) · [CapCut: transition categories](https://capcut.com/resource/add-video-transition-online) · [CapCut transition names + default durations (VectCut metadata)](https://github.com/sun-guannan/VectCutAPI/blob/main/pyJianYingDraft/metadata/capcut_transition_meta.py) · [CapCut transition names incl. Pro (pyCapCut metadata)](https://github.com/GuanYixuan/pyCapCut/blob/main/pycapcut/metadata/transition_meta.py)

## Circle Crop Through Black

<a id="xfade-circle-crop"></a>A closes to a circle on black, then B opens from it — the cartoon “that’s all folks” beat.

Built on [Iris Wipe](https://remocn.dev/r/iris-wipe.json) by Kapish Dima (remocn), MIT. The write-up and recipes are varg's.

The frame shrinks to a circle, the screen goes black, and a circle grows into the next shot.

- **When:** A playful end of scene, comedic beats, retro edits.
- **Watch out:** Using it in a serious piece; it always reads as a gag.
- **Timing:** 0.8–1.2 s.
- **Also called:** Iris out / iris in, Circle close
- **Card:** https://skills.varg.ai/skills/xfade-circle-crop/

### FFmpeg

```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
 "[0:v]fps=30,scale=1920:1080,setsar=1,settb=AVTB,format=yuv420p[a];[1:v]fps=30,scale=1920:1080,setsar=1,settb=AVTB,format=yuv420p[b];\
  [a][b]xfade=transition=circlecrop:duration=0.5:offset=4.5[v];[0:a][1:a]acrossfade=d=0.5[a]" \
 -map "[v]" -map "[a]" out.mp4
```

### HyperFrames

Two clip-path tweens: `circle(75% at 50% 50%)` → `circle(0%)` on A, then the reverse on B.

### CapCut

Transitions → Mask → **Circle** twice, through a black frame.

### Components

- Iris Wipe (remocn): `npx shadcn@latest add @remocn/iris-wipe` · https://skills.varg.ai/component/remocn.iris-wipe/

Sources: [FFmpeg filters: xfade](https://ffmpeg.org/ffmpeg-filters.html#xfade) · [FFmpeg xfade gallery (trac wiki)](https://trac.ffmpeg.org/wiki/Xfade)

## Box Crop Through Black

<a id="xfade-rect-crop"></a>A shrinks into a rectangle on black, B grows out of one. A boxy cousin of the iris.

The frame closes as a rectangle to black, then opens as a rectangle on the next shot.

- **When:** Tech or UI-flavoured edits, framing a screen inside a screen.
- **Watch out:** Leaving the black too long between the boxes.
- **Timing:** 0.6–1 s.
- **Also called:** Box in / box out, Rectangle mask
- **Card:** https://skills.varg.ai/skills/xfade-rect-crop/

### FFmpeg

```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
 "[0:v]fps=30,scale=1920:1080,setsar=1,settb=AVTB,format=yuv420p[a];[1:v]fps=30,scale=1920:1080,setsar=1,settb=AVTB,format=yuv420p[b];\
  [a][b]xfade=transition=rectcrop:duration=0.5:offset=4.5[v];[0:a][1:a]acrossfade=d=0.5[a]" \
 -map "[v]" -map "[a]" out.mp4
```

### HyperFrames

Tween `clipPath: inset(50% 50% 50% 50%)` to `inset(0)` on B after the same move closes A.

### CapCut

Transitions → Mask → **Rectangle**.

Sources: [FFmpeg filters: xfade](https://ffmpeg.org/ffmpeg-filters.html#xfade) · [FFmpeg xfade gallery (trac wiki)](https://trac.ffmpeg.org/wiki/Xfade)
