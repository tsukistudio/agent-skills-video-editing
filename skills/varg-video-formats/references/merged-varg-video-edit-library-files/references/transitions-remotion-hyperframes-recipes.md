# Transitions — Remotion and HyperFrames implementation: full recipes

Full recipes, component credits and sources for Remotion TransitionSeries, Remotion Custom Presentation, GL Transitions in Remotion, HyperFrames Shader Transition, HyperFrames Scene Transition (CSS) and HyperFrames Whip with Motion Blur, summarised in transitions.md.

Shared mechanics (CapCut apply steps, HyperFrames `.scene` background, Remotion overlap and shader flags, xfade normalisation and offset) are stated once in transitions.md.

## Remotion TransitionSeries

<a id="remotion-transitionseries"></a>Sequence scenes with <TransitionSeries>; each transition overlaps its neighbours, so the video gets shorter.

Any built-in or custom presentation between React scenes.

- **When:** Remotion projects; data-driven videos where scenes are components.
- **Watch out:** Forgetting that 40 + 60 frames with a 30-frame transition is 70 frames, not 100; and placing two transitions next to each other.
- **Timing:** linearTiming({durationInFrames}) or springTiming({config:{damping:200}}) (~23 frames at 30 fps)
- **Also called:** @remotion/transitions, TransitionSeries, linearTiming, springTiming, presentations
- **Card:** https://skills.varg.ai/skills/remotion-transitionseries/

### Remotion

```tsx
import {TransitionSeries, linearTiming, springTiming} from '@remotion/transitions';
import {fade} from '@remotion/transitions/fade';
import {slide} from '@remotion/transitions/slide';

export const Edit = () => (
  <TransitionSeries>
    <TransitionSeries.Sequence durationInFrames={40}><A /></TransitionSeries.Sequence>
    <TransitionSeries.Transition presentation={fade()} timing={linearTiming({durationInFrames: 30})} />
    <TransitionSeries.Sequence durationInFrames={60}><B /></TransitionSeries.Sequence>
    <TransitionSeries.Transition presentation={slide({direction: 'from-right'})} timing={springTiming({config: {damping: 200}})} />
    <TransitionSeries.Sequence durationInFrames={90}><C /></TransitionSeries.Sequence>
  </TransitionSeries>
);
// total = 40 + 60 + 90 - 30 - 23 = 137 frames; compute with timing.getDurationInFrames({fps})
```
Rules: a transition may not be longer than either neighbour; no two transitions (or overlays) adjacent; a transition can be first/last to animate an entrance/exit; default presentation is `slide()`.

Built-ins in @remotion/transitions 4.0.539: CSS (work everywhere) `fade`, `slide`, `wipe`, `flip`, `clockWipe`, `iris`, `none`, `pushCut`; shader/HTML-in-canvas `blurSlide`, `bookFlip`, `crossZoom`, `crosswarp`, `dissolve`, `dreamyZoom`, `filmBurn`, `linearBlur`, `ripple`, `swap`, `zoomBlur`, `zoomInOut`. Each imports from `@remotion/transitions/<kebab-name>`. Shader presentations are built on Remotion's HTML-in-canvas: renders work out of the box (`--gl=angle`, or `--gl=swangle` without a GPU); the Studio preview needs Chrome with `chrome://flags/#canvas-draw-element` enabled.
There is no `cube` presentation; use `@gl-transitions/remotion`.

Sources: [Remotion: <TransitionSeries>](https://www.remotion.dev/docs/transitions/transitionseries) · [Remotion: presentations](https://www.remotion.dev/docs/transitions/presentations) · [Remotion: timings](https://www.remotion.dev/docs/transitions/timings) · [Remotion: crossZoom (HTML-in-canvas)](https://www.remotion.dev/docs/transitions/presentations/cross-zoom)

## Remotion Custom Presentation

<a id="remotion-custom-presentation"></a>Write your own transition as a component that receives progress (0→1) and whether it is entering or exiting.

Anything CSS can do (scale, rotate, clip-path, blur), or a WebGL shader via HTML-in-canvas.

- **When:** Pull-out zooms, spins, splits, brand-specific moves missing from the built-ins.
- **Watch out:** Non-absolute layouts inside scenes; both scenes are stacked during the overlap and must stay absolutely positioned.
- **Timing:** Whatever timing you pass to the Transition
- **Also called:** TransitionPresentation, presentationProgress, makeHtmlInCanvasPresentation, custom transition
- **Card:** https://skills.varg.ai/skills/remotion-custom-presentation/

### Remotion

```tsx
import type {TransitionPresentation, TransitionPresentationComponentProps} from '@remotion/transitions';
import {AbsoluteFill} from 'remotion';

type P = {maxScale: number};
const PullOut: React.FC<TransitionPresentationComponentProps<P>> = ({children, presentationDirection, presentationProgress: p, passedProps}) => {
  const s = presentationDirection === 'exiting'
    ? 1 - (1 - 1 / passedProps.maxScale) * p          // A shrinks
    : passedProps.maxScale - (passedProps.maxScale - 1) * p; // B settles from big
  return <AbsoluteFill style={{transform: `scale(${s})`, opacity: presentationDirection === 'entering' ? p : 1}}>{children}</AbsoluteFill>;
};
export const pullOut = (props: P): TransitionPresentation<P> => ({component: PullOut, props});
// <TransitionSeries.Transition presentation={pullOut({maxScale: 1.4})} timing={linearTiming({durationInFrames: 12})} />
```
For a GPU shader, `makeHtmlInCanvasPresentation(shader)` (exported from @remotion/transitions) wraps a function that receives `prevImage`, `nextImage`, `width`, `height`, `time` and `passedProps` on an OffscreenCanvas.

Sources: [Remotion: custom presentations](https://www.remotion.dev/docs/transitions/presentations/custom) · [Remotion: presentations](https://www.remotion.dev/docs/transitions/presentations)

## GL Transitions in Remotion

<a id="remotion-gl-transitions"></a>glTransition({name}) turns any gl-transitions shader into a TransitionSeries presentation.

Built on [Cube](https://github.com/gl-transitions/gl-transitions/blob/master/transitions/Cube.glsl) by gre (gl-transitions), MIT. The write-up and recipes are varg's.

Cube, page curl, doorway, morph, burn, kaleidoscope… between any React scenes.

- **When:** Remotion projects needing transitions beyond @remotion/transitions.
- **Watch out:** Mixing name sets: npm 0.1.0 peer-depends on gl-transitions ^1.76.1 (1.x names: `cube`, `crosswarp`, `burn0`); adapter 1.0.0 moves to 2.0 names (`Cube`, `CrossWarp`, `BurnThrough`).
- **Timing:** linearTiming({durationInFrames: 24–30})
- **Also called:** @gl-transitions/remotion, glTransition(), gl-transitions presentation
- **Card:** https://skills.varg.ai/skills/remotion-gl-transitions/

### Remotion

Remotion ≥ 4.0.500:
```bash
npm install gl-transitions @gl-transitions/remotion @remotion/transitions
```
```tsx
import {linearTiming, TransitionSeries} from '@remotion/transitions';
import {glTransition} from '@gl-transitions/remotion';

<TransitionSeries.Transition
  presentation={glTransition({name: 'cube', params: {persp: 0.7, unzoom: 0.3}})}
  timing={linearTiming({durationInFrames: 30})} />
// textures: glTransition({name: 'luma', textures: {luma: staticFile('spiral.png')}})
```
Renders work out of the box (`--gl=angle`, or `--gl=swangle` without a GPU); the Studio needs Chrome 149+ with `chrome://flags/#canvas-draw-element`. Transparent pixels show a captured scene or black, not layers under the series.

### Components

- Cube (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.cube/
- CrossZoom (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.cross-zoom/
- DreamyZoom (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.dreamy-zoom/
- DirectionalWarp (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.directional-warp/
- Doorway (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.doorway/
- InvertedPageCurl (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.inverted-page-curl/
- BookFlip (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.book-flip/
- Swirl (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.swirl/
- Morph (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.morph/
- FilmBurn (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.film-burn/
- Kaleidoscope (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.kaleidoscope/
- WaterDrop (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.water-drop/

Sources: [@gl-transitions/remotion (README)](https://github.com/gl-transitions/gl-transitions/tree/master/packages/remotion) · [gl-transitions 2.0 changelog (renames)](https://github.com/gl-transitions/gl-transitions/blob/master/packages/gl-transitions/CHANGELOG.md) · [GL Transitions gallery](https://gl-transitions.com)

## HyperFrames Shader Transition

<a id="hyperframes-shader-transition"></a>Place a WebGL shader between two HyperFrames scenes with HyperShader.init({scenes, transitions}).

Built on [Domain Warp Dissolve](https://github.com/heygen-com/hyperframes/tree/main/registry/blocks/domain-warp-dissolve) by HeyGen (HyperFrames), Apache-2.0. The write-up and recipes are varg's.

14 shaders: domain-warp, ridged-burn, whip-pan, sdf-iris, ripple-waves, gravitational-lens, cinematic-zoom, chromatic-split, glitch, swirl-vortex, thermal-distortion, flash-through-white, cross-warp-morph, light-leak.

- **When:** HyperFrames compositions that need per-pixel transitions; mix freely with CSS transitions.
- **Watch out:** CSS that html2canvas cannot capture: `transparent` in gradients, `var()` on captured elements, missing scene background-color.
- **Timing:** Calm 0.5–0.8 s, medium 0.3–0.5 s, high energy 0.15–0.3 s
- **Also called:** @hyperframes/shader-transitions, HyperShader.init, WebGL scene transition
- **Card:** https://skills.varg.ai/skills/hyperframes-shader-transition/

### HyperFrames

```html
<div id="root" data-composition-id="main" data-start="0" data-duration="12" data-width="1920" data-height="1080">
  <div id="s1" class="scene" style="background:#0a0a0a">…</div>
  <div id="s2" class="scene" style="background:#0a0a0a">…</div>
  <div id="s3" class="scene" style="background:#0a0a0a">…</div>
</div>
<script src="https://cdn.jsdelivr.net/npm/@hyperframes/shader-transitions/dist/index.global.js"></script>
<script>
  const tl = HyperShader.init({
    bgColor: "#0a0a0a", accentColor: "#ff6b2b",
    scenes: ["s1", "s2", "s3"],
    transitions: [
      { time: 4, shader: "whip-pan", duration: 0.4 },
      { time: 8, duration: 0.6 }          // no shader -> CSS crossfade
    ],
  });
  window.__timelines = window.__timelines || {}; window.__timelines["main"] = tl;
</script>
```
Let `init()` create the timeline and add your beat tweens to the returned `tl`. Without WebGL it falls back to normal playback. Ready blocks: `npx hyperframes add <slug>` (e.g. whip-pan, sdf-iris, domain-warp-dissolve).

### Components

- Domain Warp Dissolve (hyperframes): `npx hyperframes add domain-warp-dissolve` · https://skills.varg.ai/component/hf.domain-warp-dissolve/
- Ridged Burn (hyperframes): `npx hyperframes add ridged-burn` · https://skills.varg.ai/component/hf.ridged-burn/
- Whip Pan (hyperframes): `npx hyperframes add whip-pan` · https://skills.varg.ai/component/hf.whip-pan/
- SDF Iris (hyperframes): `npx hyperframes add sdf-iris` · https://skills.varg.ai/component/hf.sdf-iris/
- Ripple Waves (hyperframes): `npx hyperframes add ripple-waves` · https://skills.varg.ai/component/hf.ripple-waves/
- Gravitational Lens (hyperframes): `npx hyperframes add gravitational-lens` · https://skills.varg.ai/component/hf.gravitational-lens/
- Cinematic Zoom (hyperframes): `npx hyperframes add cinematic-zoom` · https://skills.varg.ai/component/hf.cinematic-zoom/
- Chromatic Radial Split (hyperframes): `npx hyperframes add chromatic-radial-split` · https://skills.varg.ai/component/hf.chromatic-radial-split/
- Glitch (hyperframes): `npx hyperframes add glitch` · https://skills.varg.ai/component/hf.glitch/
- Swirl Vortex (hyperframes): `npx hyperframes add swirl-vortex` · https://skills.varg.ai/component/hf.swirl-vortex/
- Thermal Distortion (hyperframes): `npx hyperframes add thermal-distortion` · https://skills.varg.ai/component/hf.thermal-distortion/
- Flash Through White (hyperframes): `npx hyperframes add flash-through-white` · https://skills.varg.ai/component/hf.flash-through-white/
- Cross Warp Morph (hyperframes): `npx hyperframes add cross-warp-morph` · https://skills.varg.ai/component/hf.cross-warp-morph/
- Light Leak (hyperframes): `npx hyperframes add light-leak` · https://skills.varg.ai/component/hf.light-leak/

Sources: [HyperFrames: @hyperframes/shader-transitions](https://hyperframes.heygen.com/packages/shader-transitions) · [HyperFrames: compositions](https://hyperframes.heygen.com/concepts/compositions)

## HyperFrames Scene Transition (CSS)

<a id="hyperframes-scene-transition"></a>Overlap two clips or sub-compositions on separate tracks and tween both wrappers at the same time T.

Built on [Fade Through](https://github.com/heygen-com/hyperframes/tree/main/registry/components/fade-through) by HeyGen (HyperFrames), Apache-2.0. The write-up and recipes are varg's.

Crossfade, push, zoom-through, blur, iris or any CSS move between scenes or videos.

- **When:** Every multi-scene HyperFrames video; video clips need opacity plus matching volume envelopes.
- **Watch out:** Fading the outgoing scene out first and then animating the next one in: that is a dip, not a transition. Also don't animate the timed clip element itself.
- **Timing:** Presets: snappy 0.2 s power4.inOut, smooth 0.4 s power2.inOut, gentle 0.6 s sine.inOut
- **Also called:** clip overlap, sub-composition transition, GSAP transition, crossfade clips
- **Card:** https://skills.varg.ai/skills/hyperframes-scene-transition/

### HyperFrames

Video crossfade (0.5 s overlap, sound follows each clip):
```html
<div id="a-visual" class="inner"><video id="a" src="a.mp4" data-start="0" data-duration="3" data-track-index="0" data-has-audio="true"
  data-automation='{"version":1,"lanes":[{"target":"volume","points":[{"t":0,"v":1},{"t":2.5,"v":1},{"t":3,"v":0}]}]}'></video></div>
<div id="b-visual" class="inner"><video id="b" src="b.mp4" data-start="a - 0.5" data-duration="3" data-track-index="1" data-has-audio="true"
  data-automation='{"version":1,"lanes":[{"target":"volume","points":[{"t":0,"v":0},{"t":0.5,"v":1},{"t":3,"v":1}]}]}'></video></div>
<script>
  const tl = gsap.timeline({ paused: true });
  tl.set("#b-visual", { opacity: 0 }, 0)
    .to("#a-visual", { opacity: 0, duration: 0.5 }, 2.5)
    .to("#b-visual", { opacity: 1, duration: 0.5 }, 2.5);
  window.__timelines["main"] = tl;
</script>
```
For sub-compositions (`data-composition-src`), extend the outgoing host's `data-duration` by the overlap, pull the incoming host's `data-start` earlier by the same amount, put them on alternating tracks, and tween the host wrappers at T (e.g. push: `x: -1920` / `x: 1920 → 0`, power3.inOut). Tracks are editor rows; paint order is CSS z-index.

### Components

- Fade Through (hyperframes): `npx hyperframes add fade-through` · https://skills.varg.ai/component/hf.fade-through/
- Directional Wipe (hyperframes): `npx hyperframes add directional-wipe` · https://skills.varg.ai/component/hf.directional-wipe/
- Zoom Through Transition (hyperframes): `npx hyperframes add zoom-through-transition` · https://skills.varg.ai/component/hf.zoom-through-transition/
- Push Transitions (hyperframes): `npx hyperframes add transitions-push` · https://skills.varg.ai/component/hf.transitions-push/
- Blur Transitions (hyperframes): `npx hyperframes add transitions-blur` · https://skills.varg.ai/component/hf.transitions-blur/
- Dissolve Transitions (hyperframes): `npx hyperframes add transitions-dissolve` · https://skills.varg.ai/component/hf.transitions-dissolve/

Sources: [HyperFrames: data attributes](https://hyperframes.heygen.com/concepts/data-attributes) · [HyperFrames: compositions](https://hyperframes.heygen.com/concepts/compositions) · [HyperFrames: HTML schema](https://hyperframes.heygen.com/reference/html-schema)

## HyperFrames Whip with Motion Blur

<a id="hyperframes-whip-motion-blur"></a>Fly scene A out and scene B in at matched velocity with directional blur peaking at the swap.

Built on [Whip Pan Cut](https://github.com/heygen-com/hyperframes/tree/main/registry/components/whip-pan-cut) by HeyGen (HyperFrames), Apache-2.0. The write-up and recipes are varg's.

A camera-like whip: both scenes travel the same way, blur peaks mid-move, B lands sharp.

- **When:** Energetic HyperFrames edits; DOM content (UI, type, product shots) where a shader capture is unnecessary.
- **Watch out:** Different directions or eases for the two halves; blur that lingers after B lands.
- **Timing:** 0.3–0.45 s total; power4.in out of A, power4.out into B
- **Also called:** whip-pan-cut, GSAP whip, motion blur whip, velocity-matched whip
- **Card:** https://skills.varg.ai/skills/hyperframes-whip-motion-blur/

### HyperFrames

Ready primitive: `npx hyperframes add whip-pan-cut` (capped directional motion blur, same-direction entry at matched velocity, speed-ramped). Hand-written:
```js
const T = 4, D = 0.18;
tl.to("#s1", { x: -1920, filter: "blur(24px)", duration: D, ease: "power4.in" }, T);
tl.fromTo("#s2", { x: 1920, filter: "blur(24px)" }, { x: 0, filter: "blur(0px)", duration: D * 1.4, ease: "power4.out" }, T + D);
```
CSS `blur()` is isotropic; for true directional blur use the `motion-blur` filter component (shutter-angle integration) or the `whip-pan` shader.

### Components

- Whip Pan Cut (hyperframes): `npx hyperframes add whip-pan-cut` · https://skills.varg.ai/component/hf.whip-pan-cut/
- Motion Blur (hyperframes): `npx hyperframes add motion-blur` · https://skills.varg.ai/component/hf.motion-blur/
- Whip Pan (hyperframes): `npx hyperframes add whip-pan` · https://skills.varg.ai/component/hf.whip-pan/
- Cut the Curve (hyperframes): `npx hyperframes add cut-the-curve` · https://skills.varg.ai/component/hf.cut-the-curve/

Sources: [HyperFrames: @hyperframes/shader-transitions](https://hyperframes.heygen.com/packages/shader-transitions) · [HyperFrames: motion prompting (transitions)](https://hyperframes.heygen.com/prompting/motion)
