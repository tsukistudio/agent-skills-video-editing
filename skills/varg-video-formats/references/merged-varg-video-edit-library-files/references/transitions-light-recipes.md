# Transitions — light effects: full recipes

Full recipes, component credits and sources for Light Leak, Film Burn and Light Sweep, summarised in transitions.md.

Shared mechanics (CapCut apply steps, HyperFrames `.scene` background, Remotion overlap and shader flags, xfade normalisation and offset) are stated once in transitions.md.

## Light Leak

<a id="light-leak"></a>A warm wash of orange/red light drifts across and blows out the frame at the cut, then fades on B.

Built on [Light Leak](https://github.com/heygen-com/hyperframes/tree/main/registry/blocks/light-leak) by HeyGen (HyperFrames), Apache-2.0. The write-up and recipes are varg's.

Soft, organic colour flares (like film exposed to light) cover the cut and recede.

- **When:** Memories, travel, weddings, retro or film-look edits, warm brand stories.
- **Watch out:** Cold, clinical or tech content; leaks that are visibly shaped blobs.
- **Timing:** 0.7–1.2 s (CapCut Light Leaks 1.0 s)
- **Also called:** Light Leaks, Camera Glow, Light Beam, light leak transition, analog leak
- **Card:** https://skills.varg.ai/skills/light-leak/

### FFmpeg

Overlay a light-leak clip (stock or generated) in screen mode over a short crossfade:
```bash
ffmpeg -i a.mp4 -i b.mp4 -i leak.mp4 -filter_complex \
"[0:v]fps=30,settb=AVTB,format=yuv420p[a];[1:v]fps=30,settb=AVTB,format=yuv420p[b];\
 [a][b]xfade=transition=fade:duration=0.4:offset=4.6[x];\
 [2:v]fps=30,settb=AVTB,format=yuv420p,scale=1280:720,setpts=PTS-STARTPTS+4.2/TB[l];\
 [x][l]blend=all_mode=screen:shortest=0:eof_action=pass[v]" -map "[v]" out.mp4
```
(`blend` needs equal sizes and formats; a 1 s leak clip on black starts at 4.2 s.)

### HyperFrames

Shader `light-leak` from `@hyperframes/shader-transitions` placed at the cut (t = 4 s):
```html
<div id="s1" class="scene" style="background:#0a0a0a"><video src="a.mp4" muted playsinline></video></div>
<div id="s2" class="scene" style="background:#0a0a0a"><video src="b.mp4" muted playsinline></video></div>
<script src="https://cdn.jsdelivr.net/npm/@hyperframes/shader-transitions/dist/index.global.js"></script>
<script>
  const tl = HyperShader.init({ bgColor: "#0a0a0a", scenes: ["s1", "s2"],
    transitions: [{ time: 4, shader: "light-leak", duration: 0.7 }] });
  window.__timelines = window.__timelines || {}; window.__timelines["main"] = tl;
</script>
```
Or install the ready block: `npx hyperframes add light-leak`. CSS overlay: `organic-light-leak-overlay`.

### Remotion

Light leak on the cut without shortening the timeline:
```tsx
import {lightLeak} from '@remotion/effects/light-leak';
<TransitionSeries.Overlay durationInFrames={30}>
  <Solid width={1920} height={1080} effects={[lightLeak({seed: 3, hueShift: 0, progress: interpolate(useCurrentFrame(), [0, 30], [0, 1])})]} />
</TransitionSeries.Overlay>
```
(`<LightLeak>` from `@remotion/light-leaks` is deprecated in favour of this effect; it reveals in the first half of progress and retracts in the second.)

### CapCut

Transitions tab → Light Effect → Light Leaks, Camera Glow, Light Beam.

### Components

- Light Leak (hyperframes): `npx hyperframes add light-leak` · https://skills.varg.ai/component/hf.light-leak/
- Organic Light Leak Overlay (hyperframes): `npx hyperframes add organic-light-leak-overlay` · https://skills.varg.ai/component/hf.organic-light-leak-overlay/
- Light Leak (remocn): `npx shadcn@latest add @remocn/light-leak` · https://skills.varg.ai/component/remocn.light-leak/
- Light Transitions (hyperframes): `npx hyperframes add transitions-light` · https://skills.varg.ai/component/hf.transitions-light/

Sources: [Remotion: lightLeak() effect](https://www.remotion.dev/docs/effects/light-leak) · [Remotion: <TransitionSeries>](https://www.remotion.dev/docs/transitions/transitionseries) · [HyperFrames: @hyperframes/shader-transitions](https://hyperframes.heygen.com/packages/shader-transitions) · [CapCut Help: transitions](https://www.capcut.com/help/transitions-in-capcut) · [CapCut: transition categories](https://capcut.com/resource/add-video-transition-online) · [CapCut transition names + default durations (VectCut metadata)](https://github.com/sun-guannan/VectCutAPI/blob/main/pyJianYingDraft/metadata/capcut_transition_meta.py) · [CapCut transition names incl. Pro (pyCapCut metadata)](https://github.com/GuanYixuan/pyCapCut/blob/main/pycapcut/metadata/transition_meta.py)

## Film Burn

<a id="film-burn"></a>Hot glowing holes or a flare burn across A like overheated film and reveal B.

Built on [FilmBurn](https://github.com/gl-transitions/gl-transitions/blob/master/transitions/FilmBurn.glsl) by anastasia-dunbar (gl-transitions), MIT. The write-up and recipes are varg's.

Bright orange-white burn edges eat the frame; the next shot shows through the burnt areas.

- **When:** Vintage, music video, documentary archive, dramatic chapter changes.
- **Watch out:** Mixing it with clean modern UI footage; it reads as a theme clash.
- **Timing:** 0.5–1.0 s (CapCut Film Burn 0.7 s, Burn 0.47 s)
- **Also called:** Film Burn, Burn, film burn transition, burn through, ember burn
- **Card:** https://skills.varg.ai/skills/film-burn/

### FFmpeg

No built-in burn. Screen-blend a film-burn overlay clip over a crossfade (same pattern as the Light Leak card), or run GL `FilmBurn`/`BurnThrough` via editly (1.x names `FilmBurn`, `burn0`).

### HyperFrames

Shader `ridged-burn` from `@hyperframes/shader-transitions` placed at the cut (t = 4 s):
```html
<div id="s1" class="scene" style="background:#0a0a0a"><video src="a.mp4" muted playsinline></video></div>
<div id="s2" class="scene" style="background:#0a0a0a"><video src="b.mp4" muted playsinline></video></div>
<script src="https://cdn.jsdelivr.net/npm/@hyperframes/shader-transitions/dist/index.global.js"></script>
<script>
  const tl = HyperShader.init({ bgColor: "#0a0a0a", scenes: ["s1", "s2"],
    transitions: [{ time: 4, shader: "ridged-burn", duration: 0.7 }] });
  window.__timelines = window.__timelines || {}; window.__timelines["main"] = tl;
</script>
```
Or install the ready block: `npx hyperframes add ridged-burn`.

### Remotion

```tsx
import {TransitionSeries, linearTiming, springTiming} from '@remotion/transitions';
import {filmBurn} from '@remotion/transitions/film-burn';

<TransitionSeries>
  <TransitionSeries.Sequence durationInFrames={90}><ShotA /></TransitionSeries.Sequence>
  <TransitionSeries.Transition presentation={filmBurn({seed: 1})} timing={linearTiming({durationInFrames: 24})} />
  <TransitionSeries.Sequence durationInFrames={90}><ShotB /></TransitionSeries.Sequence>
</TransitionSeries>
```

### CapCut

Transitions tab → Light Effect → Film Burn, Burn.

### Components

- FilmBurn (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.film-burn/
- BurnThrough (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.burn-through/
- Ridged Burn (hyperframes): `npx hyperframes add ridged-burn` · https://skills.varg.ai/component/hf.ridged-burn/
- Ember Burn (remocn): `npx shadcn@latest add @remocn/ember-burn` · https://skills.varg.ai/component/remocn.ember-burn/

Sources: [Remotion: presentations](https://www.remotion.dev/docs/transitions/presentations) · [HyperFrames: @hyperframes/shader-transitions](https://hyperframes.heygen.com/packages/shader-transitions) · [GL Transitions gallery](https://gl-transitions.com) · [CapCut Help: transitions](https://www.capcut.com/help/transitions-in-capcut) · [CapCut: transition categories](https://capcut.com/resource/add-video-transition-online) · [CapCut transition names + default durations (VectCut metadata)](https://github.com/sun-guannan/VectCutAPI/blob/main/pyJianYingDraft/metadata/capcut_transition_meta.py) · [CapCut transition names incl. Pro (pyCapCut metadata)](https://github.com/GuanYixuan/pyCapCut/blob/main/pycapcut/metadata/transition_meta.py)

## Light Sweep

<a id="light-sweep"></a>A bright band or lens flare sweeps across the frame and the shot changes behind it.

Built on [Light Transitions](https://github.com/heygen-com/hyperframes/tree/main/registry/blocks/transitions-light) by HeyGen (HyperFrames), Apache-2.0. The write-up and recipes are varg's.

A diagonal streak of light crosses the image; at its brightest point A becomes B.

- **When:** Product shots, luxury, beauty and logo reveals.
- **Watch out:** Fake-looking hard-edged flares; keep the band soft and the colour matched to the scene.
- **Timing:** 0.5–0.8 s (CapCut Light Sweep II 0.8 s, Lumin Flash 0.8 s)
- **Also called:** Light Sweep II, Lumin Flash, Lightflow Scan, lens flare transition, shine sweep
- **Card:** https://skills.varg.ai/skills/light-sweep/

### FFmpeg

Moving soft white band (generated with geq) screen-blended over a fade:
```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
"[0:v]fps=30,settb=AVTB,format=yuv420p[a];[1:v]fps=30,settb=AVTB,format=yuv420p[b];[a][b]xfade=transition=fade:duration=0.3:offset=4.7[x];\
 [x]geq=lum='min(255,lum(X,Y)+180*exp(-pow((X+Y*0.5-(T-4.5)*3000)/120,2)))':cb='cb(X,Y)':cr='cr(X,Y)'[v]" -map "[v]" out.mp4
```
(geq is slow; for long clips trim the window first.)

### HyperFrames

Light family blocks: `transitions-light`, overlay `editorial-flash-overlay`; or tween a wide (2400px+) soft gradient bar across with `mix-blend-mode: screen` while swapping scenes at its peak.

### Remotion

`<TransitionSeries.Overlay durationInFrames={20}>` containing a rotated white gradient `<div>` whose `translateX` is interpolated from -100% to 100%, with `mixBlendMode: 'screen'`.

### CapCut

Transitions tab → Light Effect → Light Sweep II, Lumin Flash, Lightflow Scan.

### Components

- Light Transitions (hyperframes): `npx hyperframes add transitions-light` · https://skills.varg.ai/component/hf.transitions-light/
- Editorial Flash Overlay (hyperframes): `npx hyperframes add editorial-flash-overlay` · https://skills.varg.ai/component/hf.editorial-flash-overlay/
- Light Leak (hyperframes): `npx hyperframes add light-leak` · https://skills.varg.ai/component/hf.light-leak/

Sources: [Remotion: <TransitionSeries>](https://www.remotion.dev/docs/transitions/transitionseries) · [CapCut Help: transitions](https://www.capcut.com/help/transitions-in-capcut) · [CapCut: transition categories](https://capcut.com/resource/add-video-transition-online) · [CapCut transition names + default durations (VectCut metadata)](https://github.com/sun-guannan/VectCutAPI/blob/main/pyJianYingDraft/metadata/capcut_transition_meta.py) · [CapCut transition names incl. Pro (pyCapCut metadata)](https://github.com/GuanYixuan/pyCapCut/blob/main/pycapcut/metadata/transition_meta.py)
