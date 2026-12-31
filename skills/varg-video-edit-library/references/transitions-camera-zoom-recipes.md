# Transitions — camera zooms: full recipes

Full recipes, component credits and sources for Pull In (Zoom In), Pull Out (Zoom Out), Zoom Blur and Zoom Into Next, summarised in transitions.md.

Shared mechanics (CapCut apply steps, HyperFrames `.scene` background, Remotion overlap and shader flags, xfade normalisation and offset) are stated once in transitions.md.

## Pull In (Zoom In)

<a id="pull-in-zoom"></a>The camera rushes into shot A and lands, still moving forward, in shot B. The signature short-form transition.

Built on [Zoom Through Transition](https://github.com/heygen-com/hyperframes/tree/main/registry/components/zoom-through-transition) by HeyGen (HyperFrames), Apache-2.0. The write-up and recipes are varg's.

A scales up fast with motion blur; B starts enlarged and settles to 100%, so the zoom feels continuous.

- **When:** Hooks, travel and fashion reels, going "into" a detail, on a beat.
- **Watch out:** On slow, emotional pieces; and stacking it on every cut.
- **Timing:** 0.3–0.5 s (CapCut Pull in 0.47 s), ease-in into the cut, ease-out after
- **Also called:** Pull in, Zoom in transition, zoom transition, punch zoom, Snap Zoom, Zoom to Change
- **Card:** https://skills.varg.ai/skills/pull-in-zoom/

### FFmpeg

Real two-sided zoom: last 0.3 s of A scales 1→1.5 with blur, first 0.3 s of B scales 1.5→1 (720p example):
```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
"[0:v]trim=0:5,setpts=PTS-STARTPTS,scale=w='trunc(1280*(1+if(gte(t,4.7),(t-4.7)/0.3*0.5,0))/2)*2':h=-2:eval=frame,\
crop=1280:720,gblur=sigma=12:enable='gte(t,4.8)'[a];\
 [1:v]trim=0:4,setpts=PTS-STARTPTS,scale=w='trunc(1280*(1+if(lt(t,0.3),(0.3-t)/0.3*0.5,0))/2)*2':h=-2:eval=frame,\
crop=1280:720,gblur=sigma=12:enable='lt(t,0.2)'[b];\
 [a][b]concat=n=2:v=1:a=0[v]" -map "[v]" out.mp4
```
Quick version: `xfade=transition=zoomin:duration=0.4:offset=<A-0.4>` (zooms into A while fading to B).

### HyperFrames

CSS zoom-through on the two scene wrappers:
```js
tl.to("#s1", { scale: 2.5, opacity: 0, filter: "blur(8px)", duration: 0.4, ease: "power3.in" }, T);
tl.fromTo("#s2", { scale: 0.5, opacity: 0, filter: "blur(8px)" }, { scale: 1, opacity: 1, filter: "blur(0px)", duration: 0.4, ease: "power3.out" }, T);
```
Or `npx hyperframes add zoom-through-transition`; shader: `cinematic-zoom`.

### Remotion

```tsx
import {TransitionSeries, linearTiming, springTiming} from '@remotion/transitions';
import {zoomInOut} from '@remotion/transitions/zoom-in-out';

<TransitionSeries>
  <TransitionSeries.Sequence durationInFrames={90}><ShotA /></TransitionSeries.Sequence>
  <TransitionSeries.Transition presentation={zoomInOut({})} timing={linearTiming({durationInFrames: 12})} />
  <TransitionSeries.Sequence durationInFrames={90}><ShotB /></TransitionSeries.Sequence>
</TransitionSeries>
```
remocn `lensZoom()` (28 frames) adds barrel distortion, zoom blur and shake around the splice.

### CapCut

Transitions tab → Camera → Pull in, Snap Zoom, Zoom Transition, Zoom to Change, Twinkle Zoom. Hand-made version: keyframe Scale 100→150% on A's last frames and 150→100% on B's first frames.

### Components

- Zoom Through Transition (hyperframes): `npx hyperframes add zoom-through-transition` · https://skills.varg.ai/component/hf.zoom-through-transition/
- Cinematic Zoom (hyperframes): `npx hyperframes add cinematic-zoom` · https://skills.varg.ai/component/hf.cinematic-zoom/
- Scale Transitions (hyperframes): `npx hyperframes add transitions-scale` · https://skills.varg.ai/component/hf.transitions-scale/
- Zoom Blur (remocn): `npx shadcn@latest add @remocn/zoom-blur` · https://skills.varg.ai/component/remocn.zoom-blur/
- Lens Zoom (remocn): `npx shadcn@latest add @remocn/lens-zoom` · https://skills.varg.ai/component/remocn.lens-zoom/
- Push Through (remocn): `npx shadcn@latest add @remocn/push-through` · https://skills.varg.ai/component/remocn.push-through/
- CrossZoom (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.cross-zoom/

Sources: [FFmpeg filters: xfade](https://ffmpeg.org/ffmpeg-filters.html#xfade) · [FFmpeg filters: zoompan](https://ffmpeg.org/ffmpeg-filters.html#zoompan) · [Remotion: presentations](https://www.remotion.dev/docs/transitions/presentations) · [remocn: Lens Zoom](https://remocn.dev/docs/transitions/lens-zoom) · [CapCut Help: transitions](https://www.capcut.com/help/transitions-in-capcut) · [CapCut: transition categories](https://capcut.com/resource/add-video-transition-online) · [CapCut transition names + default durations (VectCut metadata)](https://github.com/sun-guannan/VectCutAPI/blob/main/pyJianYingDraft/metadata/capcut_transition_meta.py) · [CapCut transition names incl. Pro (pyCapCut metadata)](https://github.com/GuanYixuan/pyCapCut/blob/main/pycapcut/metadata/transition_meta.py)

## Pull Out (Zoom Out)

<a id="pull-out-zoom"></a>The camera jerks backwards out of shot A and keeps pulling back as shot B settles in.

Built on [Parallax Unzoom](https://github.com/heygen-com/hyperframes/tree/main/registry/components/parallax-unzoom) by HeyGen (HyperFrames), Apache-2.0. The write-up and recipes are varg's.

A shrinks away (over a blurred copy or black), B starts slightly enlarged and eases out to full frame.

- **When:** Reveals, "zoom out to see the bigger picture", endings of a sequence.
- **Watch out:** Low-resolution sources: the enlarged start of B shows softness.
- **Timing:** 0.3–0.5 s (CapCut Pull Out 0.47 s), ease-in then ease-out
- **Also called:** Pull Out, zoom out transition, pull back, Shrink
- **Card:** https://skills.varg.ai/skills/pull-out-zoom/

### FFmpeg

A shrinks to 60% over a blurred copy of itself; B starts at 140% and settles:
```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
"[0:v]trim=0:5,setpts=PTS-STARTPTS,split[bg][fg];[bg]gblur=sigma=30[bgb];\
 [fg]scale=w='trunc(1280*(1-if(gte(t,4.7),(t-4.7)/0.3*0.4,0))/2)*2':h=-2:eval=frame[fgs];\
 [bgb][fgs]overlay=x=(W-w)/2:y=(H-h)/2:eval=frame[a];\
 [1:v]trim=0:4,setpts=PTS-STARTPTS,scale=w='trunc(1280*(1+if(lt(t,0.3),(0.3-t)/0.3*0.4,0))/2)*2':h=-2:eval=frame,crop=1280:720[b];\
 [a][b]concat=n=2:v=1:a=0[v]" -map "[v]" out.mp4
```

### HyperFrames

```js
tl.to("#s1", { scale: 0.6, opacity: 0, duration: 0.4, ease: "power3.in" }, T);
tl.fromTo("#s2", { scale: 1.4, opacity: 0 }, { scale: 1, opacity: 1, duration: 0.4, ease: "power3.out" }, T);
```
Blocks: `parallax-unzoom`, `pull-back-reveal`.

### Remotion

Custom presentation: exiting scene `scale = 1 - 0.4 * presentationProgress`, entering scene `scale = 1.4 - 0.4 * presentationProgress` (see the Remotion custom presentation card).

### CapCut

Transitions tab → Camera → Pull Out, Shrink.

### Components

- Parallax Unzoom (hyperframes): `npx hyperframes add parallax-unzoom` · https://skills.varg.ai/component/hf.parallax-unzoom/
- Pull Back Reveal (hyperframes): `npx hyperframes add pull-back-reveal` · https://skills.varg.ai/component/hf.pull-back-reveal/
- Scale Transitions (hyperframes): `npx hyperframes add transitions-scale` · https://skills.varg.ai/component/hf.transitions-scale/

Sources: [FFmpeg filters: overlay](https://ffmpeg.org/ffmpeg-filters.html#overlay) · [Remotion: custom presentations](https://www.remotion.dev/docs/transitions/presentations/custom) · [CapCut Help: transitions](https://www.capcut.com/help/transitions-in-capcut) · [CapCut: transition categories](https://capcut.com/resource/add-video-transition-online) · [CapCut transition names + default durations (VectCut metadata)](https://github.com/sun-guannan/VectCutAPI/blob/main/pyJianYingDraft/metadata/capcut_transition_meta.py) · [CapCut transition names incl. Pro (pyCapCut metadata)](https://github.com/GuanYixuan/pyCapCut/blob/main/pycapcut/metadata/transition_meta.py)

## Zoom Blur

<a id="zoom-blur"></a>Both shots smear into a radial zoom blur that bursts open on the next shot.

Built on [CrossZoom](https://github.com/gl-transitions/gl-transitions/blob/master/transitions/CrossZoom.glsl) by rectalogic (gl-transitions), MIT. The write-up and recipes are varg's.

Streaks radiate from the centre, peak at the cut, then resolve sharply on B.

- **When:** Energetic promos, gaming, sport, speed-themed edits.
- **Watch out:** Overuse; and on faces where the radial smear distorts features.
- **Timing:** 0.4–0.7 s, ease-in-out
- **Also called:** radial zoom blur, Radial Blur, Twinkle Zoom, cross zoom, warp zoom
- **Card:** https://skills.varg.ai/skills/zoom-blur/

### FFmpeg

xfade has no radial blur. Use a GL transition via editly (`CrossZoom`) or approximate with `zoomin` plus a strong blur at the peak:
```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
"[0:v]fps=30,settb=AVTB,format=yuv420p[a];[1:v]fps=30,settb=AVTB,format=yuv420p[b];\
 [a][b]xfade=transition=zoomin:duration=0.5:offset=4.5,gblur=sigma=18:enable='between(t,4.6,4.9)'[v]" -map "[v]" out.mp4
```

### HyperFrames

Shader `cinematic-zoom` from `@hyperframes/shader-transitions` placed at the cut (t = 4 s):
```html
<div id="s1" class="scene" style="background:#0a0a0a"><video src="a.mp4" muted playsinline></video></div>
<div id="s2" class="scene" style="background:#0a0a0a"><video src="b.mp4" muted playsinline></video></div>
<script src="https://cdn.jsdelivr.net/npm/@hyperframes/shader-transitions/dist/index.global.js"></script>
<script>
  const tl = HyperShader.init({ bgColor: "#0a0a0a", scenes: ["s1", "s2"],
    transitions: [{ time: 4, shader: "cinematic-zoom", duration: 0.6 }] });
  window.__timelines = window.__timelines || {}; window.__timelines["main"] = tl;
</script>
```
Or install the ready block: `npx hyperframes add cinematic-zoom`.

### Remotion

```tsx
import {TransitionSeries, linearTiming, springTiming} from '@remotion/transitions';
import {crossZoom} from '@remotion/transitions/cross-zoom';

<TransitionSeries>
  <TransitionSeries.Sequence durationInFrames={90}><ShotA /></TransitionSeries.Sequence>
  <TransitionSeries.Transition presentation={crossZoom({strength: 0.4})} timing={linearTiming({durationInFrames: 18})} />
  <TransitionSeries.Sequence durationInFrames={90}><ShotB /></TransitionSeries.Sequence>
</TransitionSeries>
```
Also `zoomBlur({})` from `@remotion/transitions/zoom-blur`.

### CapCut

Transitions tab → Blur / Camera → Radial Blur, Twinkle Zoom.

### Components

- CrossZoom (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.cross-zoom/
- DreamyZoom (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.dreamy-zoom/
- Cinematic Zoom (hyperframes): `npx hyperframes add cinematic-zoom` · https://skills.varg.ai/component/hf.cinematic-zoom/
- Zoom Blur (remocn): `npx shadcn@latest add @remocn/zoom-blur` · https://skills.varg.ai/component/remocn.zoom-blur/
- Lens Zoom (remocn): `npx shadcn@latest add @remocn/lens-zoom` · https://skills.varg.ai/component/remocn.lens-zoom/

Sources: [Remotion: crossZoom (HTML-in-canvas)](https://www.remotion.dev/docs/transitions/presentations/cross-zoom) · [HyperFrames: @hyperframes/shader-transitions](https://hyperframes.heygen.com/packages/shader-transitions) · [GL Transitions gallery](https://gl-transitions.com) · [CapCut Help: transitions](https://www.capcut.com/help/transitions-in-capcut) · [CapCut: transition categories](https://capcut.com/resource/add-video-transition-online) · [CapCut transition names + default durations (VectCut metadata)](https://github.com/sun-guannan/VectCutAPI/blob/main/pyJianYingDraft/metadata/capcut_transition_meta.py)

## Zoom Into Next

<a id="xfade-zoom-in"></a>A scales up toward the viewer and fades, revealing B — the simple FFmpeg version of a zoom transition.

Built on [Zoom Through Transition](https://github.com/heygen-com/hyperframes/tree/main/registry/components/zoom-through-transition) by HeyGen (HyperFrames), Apache-2.0. The write-up and recipes are varg's.

The first shot grows past the frame while the second shows through.

- **When:** A quick push forward between scenes when you can’t add motion blur.
- **Watch out:** Expecting the CapCut Zoom look: xfade’s zoomin has no blur. For the punchy version scale and blur both shots yourself (see Pull In).
- **Timing:** 0.3–0.5 s.
- **Also called:** Zoom (xfade)
- **Card:** https://skills.varg.ai/skills/xfade-zoom-in/

### FFmpeg

```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
 "[0:v]fps=30,scale=1920:1080,setsar=1,settb=AVTB,format=yuv420p[a];[1:v]fps=30,scale=1920:1080,setsar=1,settb=AVTB,format=yuv420p[b];\
  [a][b]xfade=transition=zoomin:duration=0.5:offset=4.5[v];[0:a][1:a]acrossfade=d=0.5[a]" \
 -map "[v]" -map "[a]" out.mp4
```

### HyperFrames

`npx hyperframes add zoom-through-transition` or `cinematic-zoom` for the blurred version.

### CapCut

Transitions → Camera → **Zoom in** (adds blur).

### Components

- Zoom Through Transition (hyperframes): `npx hyperframes add zoom-through-transition` · https://skills.varg.ai/component/hf.zoom-through-transition/
- Cinematic Zoom (hyperframes): `npx hyperframes add cinematic-zoom` · https://skills.varg.ai/component/hf.cinematic-zoom/

Sources: [FFmpeg filters: xfade](https://ffmpeg.org/ffmpeg-filters.html#xfade) · [FFmpeg xfade gallery (trac wiki)](https://trac.ffmpeg.org/wiki/Xfade)
