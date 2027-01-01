# Transitions — distortion: full recipes

Full recipes, component credits and sources for Swirl Vortex, Squeeze and Stretch, Ripple and Wave and Wind Wipe, summarised in transitions.md.

Shared mechanics (CapCut apply steps, HyperFrames `.scene` background, Remotion overlap and shader flags, xfade normalisation and offset) are stated once in transitions.md.

## Swirl Vortex

<a id="swirl-vortex"></a>A twists into a spiral at the centre and unwinds as B.

Built on [Swirl](https://github.com/gl-transitions/gl-transitions/blob/master/transitions/Swirl.glsl) by sergey-kosarevsky (gl-transitions), MIT. The write-up and recipes are varg's.

Pixels spin around the centre with increasing strength, then release onto the new shot.

- **When:** Dream sequences, flashbacks, magic, playful kids' content.
- **Watch out:** Faces at the centre of the swirl.
- **Timing:** 0.5–1.8 s (CapCut Whirlpool 0.47 s, Swirl 1.8 s)
- **Also called:** Whirlpool, Color Swirl, Swirl, Cartoon Swirl, Whirl, vortex
- **Card:** https://skills.varg.ai/skills/swirl-vortex/

### FFmpeg

No swirl in xfade; use editly + GL `Swirl` (same name in 1.x), or render the swirl in Remotion/HyperFrames.

### HyperFrames

Shader `swirl-vortex` from `@hyperframes/shader-transitions` placed at the cut (t = 4 s):
```html
<div id="s1" class="scene" style="background:#0a0a0a"><video src="a.mp4" muted playsinline></video></div>
<div id="s2" class="scene" style="background:#0a0a0a"><video src="b.mp4" muted playsinline></video></div>
<script src="https://cdn.jsdelivr.net/npm/@hyperframes/shader-transitions/dist/index.global.js"></script>
<script>
  const tl = HyperShader.init({ bgColor: "#0a0a0a", scenes: ["s1", "s2"],
    transitions: [{ time: 4, shader: "swirl-vortex", duration: 0.8 }] });
  window.__timelines = window.__timelines || {}; window.__timelines["main"] = tl;
</script>
```
Or install the ready block: `npx hyperframes add swirl-vortex`.

### Remotion

`glTransition({name: 'Swirl'})`, or remocn `swirl-dissolve` presentation.

### CapCut

Transitions tab → Distortion → Whirlpool, Color Swirl, Cartoon Swirl, Swirl, Whirl.

### Components

- Swirl (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.swirl/
- Swirl Vortex (hyperframes): `npx hyperframes add swirl-vortex` · https://skills.varg.ai/component/hf.swirl-vortex/
- Swirl Dissolve (remocn): `npx shadcn@latest add @remocn/swirl-dissolve` · https://skills.varg.ai/component/remocn.swirl-dissolve/
- Kaleidoscope (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.kaleidoscope/

Sources: [@gl-transitions/remotion (README)](https://github.com/gl-transitions/gl-transitions/tree/master/packages/remotion) · [HyperFrames: @hyperframes/shader-transitions](https://hyperframes.heygen.com/packages/shader-transitions) · [CapCut Help: transitions](https://www.capcut.com/help/transitions-in-capcut) · [CapCut: transition categories](https://capcut.com/resource/add-video-transition-online) · [CapCut transition names + default durations (VectCut metadata)](https://github.com/sun-guannan/VectCutAPI/blob/main/pyJianYingDraft/metadata/capcut_transition_meta.py) · [CapCut transition names incl. Pro (pyCapCut metadata)](https://github.com/GuanYixuan/pyCapCut/blob/main/pycapcut/metadata/transition_meta.py)

## Squeeze and Stretch

<a id="squeeze-stretch"></a>A is squashed or stretched toward an edge or the centre and B springs out the same way.

Built on [Rubber Band Bumper](https://github.com/heygen-com/hyperframes/tree/main/registry/components/rubber-band-bumper) by HeyGen (HyperFrames), Apache-2.0. The write-up and recipes are varg's.

Rubbery scaling along one axis, like the image being sucked in or pulled like elastic.

- **When:** Playful, cartoonish and meme edits; app UI demos.
- **Watch out:** Live-action people in serious contexts; the distortion is comic.
- **Timing:** 0.4–1.2 s (CapCut Squeeze 0.47 s, Stretch 1.2 s, Inhale 0.6 s)
- **Also called:** Squeeze, Stretch, Stretch Left, Stretch Right, Inhale, Shaky Inhale, elastic transition
- **Card:** https://skills.varg.ai/skills/squeeze-stretch/

### FFmpeg

```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
"[0:v]fps=30,settb=AVTB,format=yuv420p[a];[1:v]fps=30,settb=AVTB,format=yuv420p[b];\
[a][b]xfade=transition=squeezev:duration=0.5:offset=4.5[v];\
[0:a][1:a]acrossfade=d=0.5[au]" \
  -map "[v]" -map "[au]" -c:v libx264 -crf 18 -c:a aac out.mp4
```
`squeezeh` squeezes horizontally.

### HyperFrames

Squeeze from the push family: tween `#s1` `scaleX: 1→0` (transformOrigin left) and `#s2` `scaleX: 0→1` (transformOrigin right); elastic: `rubber-band-bumper`.

### Remotion

Custom presentation: exiting `transform: scaleX(${1 - p})` with `transformOrigin: 'left'`; entering `scaleX(${p})` from the right edge, eased with `Easing.bezier`.

### CapCut

Transitions tab → Distortion / Basic → Squeeze, Stretch, Stretch Left, Stretch Right, Inhale.

### Components

- Rubber Band Bumper (hyperframes): `npx hyperframes add rubber-band-bumper` · https://skills.varg.ai/component/hf.rubber-band-bumper/
- Push Transitions (hyperframes): `npx hyperframes add transitions-push` · https://skills.varg.ai/component/hf.transitions-push/

Sources: [FFmpeg filters: xfade](https://ffmpeg.org/ffmpeg-filters.html#xfade) · [Remotion: custom presentations](https://www.remotion.dev/docs/transitions/presentations/custom) · [CapCut Help: transitions](https://www.capcut.com/help/transitions-in-capcut) · [CapCut: transition categories](https://capcut.com/resource/add-video-transition-online) · [CapCut transition names + default durations (VectCut metadata)](https://github.com/sun-guannan/VectCutAPI/blob/main/pyJianYingDraft/metadata/capcut_transition_meta.py) · [CapCut transition names incl. Pro (pyCapCut metadata)](https://github.com/GuanYixuan/pyCapCut/blob/main/pycapcut/metadata/transition_meta.py)

## Ripple and Wave

<a id="ripple-wave"></a>Rings or waves distort the frame like water while the shots crossfade.

Built on [WaterDrop](https://github.com/gl-transitions/gl-transitions/blob/master/transitions/WaterDrop.glsl) by pawel-plociennik (gl-transitions), MIT. The write-up and recipes are varg's.

Concentric ripples or sideways waves bend the image; the swap happens inside the distortion.

- **When:** Dream and memory, water and summer themes, calm transitions with motion.
- **Watch out:** Text-heavy shots; strong ripples on faces.
- **Timing:** 0.5–2.0 s (CapCut Wave Right 0.47 s, Wide Ripple 2.0 s)
- **Also called:** Wave Right, Wave Left, Curling Wave, Wide Ripple, Big Wave, water ripple, water drop
- **Card:** https://skills.varg.ai/skills/ripple-wave/

### FFmpeg

No ripple in xfade; editly + GL `WaterDrop` / `ripple` (1.x names), or `xfade=transition=hlwind` for a wind-blown wave.

### HyperFrames

Shader `ripple-waves` from `@hyperframes/shader-transitions` placed at the cut (t = 4 s):
```html
<div id="s1" class="scene" style="background:#0a0a0a"><video src="a.mp4" muted playsinline></video></div>
<div id="s2" class="scene" style="background:#0a0a0a"><video src="b.mp4" muted playsinline></video></div>
<script src="https://cdn.jsdelivr.net/npm/@hyperframes/shader-transitions/dist/index.global.js"></script>
<script>
  const tl = HyperShader.init({ bgColor: "#0a0a0a", scenes: ["s1", "s2"],
    transitions: [{ time: 4, shader: "ripple-waves", duration: 0.8 }] });
  window.__timelines = window.__timelines || {}; window.__timelines["main"] = tl;
</script>
```
Or install the ready block: `npx hyperframes add ripple-waves`.

### Remotion

```tsx
import {TransitionSeries, linearTiming, springTiming} from '@remotion/transitions';
import {ripple} from '@remotion/transitions/ripple';

<TransitionSeries>
  <TransitionSeries.Sequence durationInFrames={90}><ShotA /></TransitionSeries.Sequence>
  <TransitionSeries.Transition presentation={ripple({amplitude: 100, speed: 50})} timing={linearTiming({durationInFrames: 24})} />
  <TransitionSeries.Sequence durationInFrames={90}><ShotB /></TransitionSeries.Sequence>
</TransitionSeries>
```
amplitude 100 and speed 50 are the defaults.

### CapCut

Transitions tab → Distortion → Wave Right, Wave Left, Curling Wave, Wide Ripple, Big Wave.

### Components

- WaterDrop (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.water-drop/
- Dreamy (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.dreamy/
- Ripple Waves (hyperframes): `npx hyperframes add ripple-waves` · https://skills.varg.ai/component/hf.ripple-waves/
- Ripple Zoom (remocn): `npx shadcn@latest add @remocn/ripple-zoom` · https://skills.varg.ai/component/remocn.ripple-zoom/
- ButterflyWaveScrawler (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.butterfly-wave-scrawler/

Sources: [Remotion: presentations](https://www.remotion.dev/docs/transitions/presentations) · [HyperFrames: @hyperframes/shader-transitions](https://hyperframes.heygen.com/packages/shader-transitions) · [GL Transitions gallery](https://gl-transitions.com) · [CapCut Help: transitions](https://www.capcut.com/help/transitions-in-capcut) · [CapCut: transition categories](https://capcut.com/resource/add-video-transition-online) · [CapCut transition names + default durations (VectCut metadata)](https://github.com/sun-guannan/VectCutAPI/blob/main/pyJianYingDraft/metadata/capcut_transition_meta.py) · [CapCut transition names incl. Pro (pyCapCut metadata)](https://github.com/GuanYixuan/pyCapCut/blob/main/pycapcut/metadata/transition_meta.py)

## Wind Wipe

<a id="xfade-wind"></a>A ragged, streaky wipe that blows A off the screen. Variants: hlwind, hrwind, vuwind, vdwind.

Built on [Wind](https://github.com/gl-transitions/gl-transitions/blob/master/transitions/Wind.glsl) by gre (gl-transitions), MIT. The write-up and recipes are varg's.

The edge of the wipe is torn into horizontal streaks as if the wind took the frame.

- **When:** Travel, outdoor and action edits; a softer alternative to a whip pan.
- **Watch out:** Using it on text-heavy frames where the streaks tear the letters.
- **Timing:** 0.5–0.8 s.
- **Also called:** Streak wipe
- **Card:** https://skills.varg.ai/skills/xfade-wind/

### FFmpeg

```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
 "[0:v]fps=30,scale=1920:1080,setsar=1,settb=AVTB,format=yuv420p[a];[1:v]fps=30,scale=1920:1080,setsar=1,settb=AVTB,format=yuv420p[b];\
  [a][b]xfade=transition=hlwind:duration=0.5:offset=4.5[v];[0:a][1:a]acrossfade=d=0.5[a]" \
 -map "[v]" -map "[a]" out.mp4
```

### HyperFrames

GLSL route: `glt.wind` in a WebGL harness, or HyperFrames `transitions-distortion`.

### Components

- Wind (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.wind/
- Distortion Transitions (hyperframes): `npx hyperframes add transitions-distortion` · https://skills.varg.ai/component/hf.transitions-distortion/

Sources: [FFmpeg filters: xfade](https://ffmpeg.org/ffmpeg-filters.html#xfade) · [FFmpeg xfade gallery (trac wiki)](https://trac.ffmpeg.org/wiki/Xfade)
