# Transitions — fades: full recipes

Full recipes, component credits and sources for Mix (Cross Dissolve), Dip to Black, White Flash, Blur Through, Fade Through Gray and Fast and Slow Fades, summarised in transitions.md.

Shared mechanics (CapCut apply steps, HyperFrames `.scene` background, Remotion overlap and shader flags, xfade normalisation and offset) are stated once in transitions.md.

## Mix (Cross Dissolve)

<a id="mix-dissolve"></a>The two shots blend through each other. The quietest transition: "time passes" or "this continues".

Built on [Fade Through](https://github.com/heygen-com/hyperframes/tree/main/registry/components/fade-through) by HeyGen (HyperFrames), Apache-2.0. The write-up and recipes are varg's.

A fades out while B fades in over the same frames; halfway both are at 50%.

- **When:** Time passing, calm brand and wellness pieces, slideshow photos, soft scene changes.
- **Watch out:** Mixing between two busy shots makes mud; never use it to hide a weak cut in fast edits.
- **Timing:** 0.4–1.0 s (CapCut Mix default 1.0 s, a short Mix 0.47 s), linear or ease-in-out
- **Also called:** Mix, Dissolve, crossfade, cross dissolve, fade
- **Card:** https://skills.varg.ai/skills/mix-dissolve/

### FFmpeg

```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
"[0:v]fps=30,settb=AVTB,format=yuv420p[a];[1:v]fps=30,settb=AVTB,format=yuv420p[b];\
[a][b]xfade=transition=fade:duration=0.5:offset=4.5[v];\
[0:a][1:a]acrossfade=d=0.5[au]" \
  -map "[v]" -map "[au]" -c:v libx264 -crf 18 -c:a aac out.mp4
```
`dissolve` is a different, dithered (noisy) dissolve; `fadefast`/`fadeslow` change the curve.

### HyperFrames

Shader `cross-warp-morph` from `@hyperframes/shader-transitions` placed at the cut (t = 4 s):
```html
<div id="s1" class="scene" style="background:#0a0a0a"><video src="a.mp4" muted playsinline></video></div>
<div id="s2" class="scene" style="background:#0a0a0a"><video src="b.mp4" muted playsinline></video></div>
<script src="https://cdn.jsdelivr.net/npm/@hyperframes/shader-transitions/dist/index.global.js"></script>
<script>
  const tl = HyperShader.init({ bgColor: "#0a0a0a", scenes: ["s1", "s2"],
    transitions: [{ time: 4, shader: "cross-warp-morph", duration: 0.8 }] });
  window.__timelines = window.__timelines || {}; window.__timelines["main"] = tl;
</script>
```
Plain CSS crossfade: omit `shader` in that transition entry, or overlap two clips by 0.5 s and tween opacity (see the HyperFrames scene transition card).

### Remotion

```tsx
import {TransitionSeries, linearTiming, springTiming} from '@remotion/transitions';
import {fade} from '@remotion/transitions/fade';

<TransitionSeries>
  <TransitionSeries.Sequence durationInFrames={90}><ShotA /></TransitionSeries.Sequence>
  <TransitionSeries.Transition presentation={fade()} timing={linearTiming({durationInFrames: 15})} />
  <TransitionSeries.Sequence durationInFrames={90}><ShotB /></TransitionSeries.Sequence>
</TransitionSeries>
```

### CapCut

Transitions tab → Basic / Overlay → Mix, Dissolve, Dissolve II/III.

### Components

- Fade Through (hyperframes): `npx hyperframes add fade-through` · https://skills.varg.ai/component/hf.fade-through/
- Dissolve Transitions (hyperframes): `npx hyperframes add transitions-dissolve` · https://skills.varg.ai/component/hf.transitions-dissolve/
- Cross Warp Morph (hyperframes): `npx hyperframes add cross-warp-morph` · https://skills.varg.ai/component/hf.cross-warp-morph/
- Dreamy (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.dreamy/

Sources: [FFmpeg filters: xfade](https://ffmpeg.org/ffmpeg-filters.html#xfade) · [Remotion: presentations](https://www.remotion.dev/docs/transitions/presentations) · [HyperFrames: @hyperframes/shader-transitions](https://hyperframes.heygen.com/packages/shader-transitions) · [CapCut Help: transitions](https://www.capcut.com/help/transitions-in-capcut) · [CapCut: transition categories](https://capcut.com/resource/add-video-transition-online) · [CapCut transition names + default durations (VectCut metadata)](https://github.com/sun-guannan/VectCutAPI/blob/main/pyJianYingDraft/metadata/capcut_transition_meta.py)

## Dip to Black

<a id="black-fade"></a>A fades to black, then B fades up. Marks the end of a section or a bigger jump in time.

Built on [Fade Through](https://github.com/heygen-com/hyperframes/tree/main/registry/components/fade-through) by HeyGen (HyperFrames), Apache-2.0. The write-up and recipes are varg's.

Picture darkens fully for a few frames, then the next shot rises out of black.

- **When:** Chapter breaks, endings, before a title card, emotional pauses.
- **Watch out:** Using it between every shot makes the piece feel like it keeps ending.
- **Timing:** 0.5–1.2 s total, hold black 2–6 frames; CapCut default 0.47 s
- **Also called:** Black Fade, fade through black, fade to black, dip to black
- **Card:** https://skills.varg.ai/skills/black-fade/

### FFmpeg

```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
"[0:v]fps=30,settb=AVTB,format=yuv420p[a];[1:v]fps=30,settb=AVTB,format=yuv420p[b];\
[a][b]xfade=transition=fadeblack:duration=0.8:offset=4.2[v];\
[0:a][1:a]acrossfade=d=0.8[au]" \
  -map "[v]" -map "[au]" -c:v libx264 -crf 18 -c:a aac out.mp4
```

### HyperFrames

CSS colour dip: tween `#s1` opacity 1→0 (power1.in, 0.4 s) and `#s2` 0→1 (power1.out, 0.4 s) starting 0.4 s later, over a black root. Block: `npx hyperframes add fade-through`.

### Remotion

```tsx
import {TransitionSeries, linearTiming, springTiming} from '@remotion/transitions';
import {fade} from '@remotion/transitions/fade';

<TransitionSeries>
  <TransitionSeries.Sequence durationInFrames={90}><ShotA /></TransitionSeries.Sequence>
  <TransitionSeries.Transition presentation={fade({shouldFadeOutExitingScene: true})} timing={linearTiming({durationInFrames: 24})} />
  <TransitionSeries.Sequence durationInFrames={90}><ShotB /></TransitionSeries.Sequence>
</TransitionSeries>
```
Put a black `<AbsoluteFill>` behind the series so the dip goes through black, not the background.

### CapCut

Transitions tab → Basic / Overlay → Black Fade.

### Components

- Fade Through (hyperframes): `npx hyperframes add fade-through` · https://skills.varg.ai/component/hf.fade-through/
- Dissolve Transitions (hyperframes): `npx hyperframes add transitions-dissolve` · https://skills.varg.ai/component/hf.transitions-dissolve/

Sources: [FFmpeg filters: xfade](https://ffmpeg.org/ffmpeg-filters.html#xfade) · [Remotion: presentations](https://www.remotion.dev/docs/transitions/presentations) · [CapCut Help: transitions](https://www.capcut.com/help/transitions-in-capcut) · [CapCut: transition categories](https://capcut.com/resource/add-video-transition-online) · [CapCut transition names + default durations (VectCut metadata)](https://github.com/sun-guannan/VectCutAPI/blob/main/pyJianYingDraft/metadata/capcut_transition_meta.py)

## White Flash

<a id="white-flash"></a>The frame blows out to white for a moment and opens on the next shot. Energy, memory or a camera snap.

Built on [Flash Through White](https://github.com/heygen-com/hyperframes/tree/main/registry/blocks/flash-through-white) by HeyGen (HyperFrames), Apache-2.0. The write-up and recipes are varg's.

Overexposed white flash peaking on the cut, then B fades back from white.

- **When:** Beat drops, memories, photo-shoot vibes, hype reels, transitions into a freeze frame.
- **Watch out:** Long white holds are tiring and an accessibility risk; keep it short and avoid repeated strobing.
- **Timing:** 0.2–0.4 s (CapCut White Flash 0.40–0.47 s); peak on the beat
- **Also called:** White Flash, Flash, Blanch, flash transition, fade through white, camera flash
- **Card:** https://skills.varg.ai/skills/white-flash/

### FFmpeg

```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
"[0:v]fps=30,settb=AVTB,format=yuv420p[a];[1:v]fps=30,settb=AVTB,format=yuv420p[b];\
[a][b]xfade=transition=fadewhite:duration=0.3:offset=4.7[v];\
[0:a][1:a]acrossfade=d=0.3[au]" \
  -map "[v]" -map "[au]" -c:v libx264 -crf 18 -c:a aac out.mp4
```
Flash on a hard cut instead: `eq=brightness=0.6:enable='between(t,4.0,4.066)'` (eq supports timeline `enable`).

### HyperFrames

Shader `flash-through-white` from `@hyperframes/shader-transitions` placed at the cut (t = 4 s):
```html
<div id="s1" class="scene" style="background:#0a0a0a"><video src="a.mp4" muted playsinline></video></div>
<div id="s2" class="scene" style="background:#0a0a0a"><video src="b.mp4" muted playsinline></video></div>
<script src="https://cdn.jsdelivr.net/npm/@hyperframes/shader-transitions/dist/index.global.js"></script>
<script>
  const tl = HyperShader.init({ bgColor: "#0a0a0a", scenes: ["s1", "s2"],
    transitions: [{ time: 4, shader: "flash-through-white", duration: 0.4 }] });
  window.__timelines = window.__timelines || {}; window.__timelines["main"] = tl;
</script>
```
Or install the ready block: `npx hyperframes add flash-through-white`.

### Remotion

```tsx
import {TransitionSeries, linearTiming, springTiming} from '@remotion/transitions';
import {pushCut} from '@remotion/transitions/push-cut';

<TransitionSeries>
  <TransitionSeries.Sequence durationInFrames={90}><ShotA /></TransitionSeries.Sequence>
  <TransitionSeries.Transition presentation={pushCut({flashColor: '#ffffff', flashFrames: 3})} timing={linearTiming({durationInFrames: 11})} />
  <TransitionSeries.Sequence durationInFrames={90}><ShotB /></TransitionSeries.Sequence>
</TransitionSeries>
```
`pushCut` (v4.0.500+) is a hard cut with a short punch-in and a flash; for a pure flash place a white `<AbsoluteFill>` in `<TransitionSeries.Overlay durationInFrames={8}>`.

### CapCut

Transitions tab → Light Effect / Basic → White Flash, Flash, Blanch, B&W Flash, Strobe.

### Components

- Flash Through White (hyperframes): `npx hyperframes add flash-through-white` · https://skills.varg.ai/component/hf.flash-through-white/
- Editorial Flash Overlay (hyperframes): `npx hyperframes add editorial-flash-overlay` · https://skills.varg.ai/component/hf.editorial-flash-overlay/
- Light Transitions (hyperframes): `npx hyperframes add transitions-light` · https://skills.varg.ai/component/hf.transitions-light/

Sources: [FFmpeg filters: xfade](https://ffmpeg.org/ffmpeg-filters.html#xfade) · [Remotion: pushCut](https://www.remotion.dev/docs/transitions/presentations/push-cut) · [HyperFrames: @hyperframes/shader-transitions](https://hyperframes.heygen.com/packages/shader-transitions) · [CapCut Help: transitions](https://www.capcut.com/help/transitions-in-capcut) · [CapCut: transition categories](https://capcut.com/resource/add-video-transition-online) · [CapCut transition names + default durations (VectCut metadata)](https://github.com/sun-guannan/VectCutAPI/blob/main/pyJianYingDraft/metadata/capcut_transition_meta.py)

## Blur Through

<a id="blur-transition"></a>A blurs out of focus, the shots swap at peak blur, and B pulls back into focus.

Built on [Blur Transitions](https://github.com/heygen-com/hyperframes/tree/main/registry/blocks/transitions-blur) by HeyGen (HyperFrames), Apache-2.0. The write-up and recipes are varg's.

Soft defocus (or a directional smear) hides the swap; like a lens racking between two scenes.

- **When:** Calm, premium and lifestyle pieces; when two shots have very different colours.
- **Watch out:** Very short blurs read as a focus mistake; give the peak a few frames.
- **Timing:** 0.5–1.0 s (CapCut Blur 0.47 s); calm 20–30 px blur, high energy 3–6 px
- **Also called:** Blur, Horizontal Blur, Vertical Blur, Blurred Highlight, focus pull, defocus transition
- **Card:** https://skills.varg.ai/skills/blur-transition/

### FFmpeg

Crossfade with a symmetrical Gaussian blur peak (A 5 s, T 0.6 s):
```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
"[0:v]fps=30,settb=AVTB,format=yuv420p[a];[1:v]fps=30,settb=AVTB,format=yuv420p[b];\
 [a][b]xfade=transition=fade:duration=0.6:offset=4.4,gblur=sigma=20:enable='between(t,4.5,4.9)'[v]" -map "[v]" out.mp4
```
`xfade=transition=hblur` is a built-in horizontal-blur crossfade.

### HyperFrames

CSS blur crossfade:
```js
tl.to("#s1", { filter: "blur(10px)", scale: 1.03, opacity: 0, duration: 0.6, ease: "power2.inOut" }, T);
tl.fromTo("#s2", { filter: "blur(10px)", scale: 0.97, opacity: 0 }, { filter: "blur(0px)", scale: 1, opacity: 1, duration: 0.6, ease: "power2.inOut" }, T);
```
Block: `transitions-blur`; rack focus: `rack-focus`.

### Remotion

```tsx
import {TransitionSeries, linearTiming, springTiming} from '@remotion/transitions';
import {linearBlur} from '@remotion/transitions/linear-blur';

<TransitionSeries>
  <TransitionSeries.Sequence durationInFrames={90}><ShotA /></TransitionSeries.Sequence>
  <TransitionSeries.Transition presentation={linearBlur({intensity: 0.1})} timing={linearTiming({durationInFrames: 20})} />
  <TransitionSeries.Sequence durationInFrames={90}><ShotB /></TransitionSeries.Sequence>
</TransitionSeries>
```
CSS-only alternative: custom presentation with `filter: blur(${p*20}px)`; `blurSlide({})` adds motion.

### CapCut

Transitions tab → Blur → Blur, Horizontal Blur, Vertical Blur, Vertical Blur II, Blurred Highlight.

### Components

- Blur Transitions (hyperframes): `npx hyperframes add transitions-blur` · https://skills.varg.ai/component/hf.transitions-blur/
- LinearBlur (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.linear-blur/
- Focus Pull (remocn): `npx shadcn@latest add @remocn/focus-pull` · https://skills.varg.ai/component/remocn.focus-pull/
- Rack Focus (hyperframes): `npx hyperframes add rack-focus` · https://skills.varg.ai/component/hf.rack-focus/

Sources: [FFmpeg filters: xfade](https://ffmpeg.org/ffmpeg-filters.html#xfade) · [FFmpeg filters: gblur](https://ffmpeg.org/ffmpeg-filters.html#gblur) · [Remotion: presentations](https://www.remotion.dev/docs/transitions/presentations) · [CapCut Help: transitions](https://www.capcut.com/help/transitions-in-capcut) · [CapCut: transition categories](https://capcut.com/resource/add-video-transition-online) · [CapCut transition names + default durations (VectCut metadata)](https://github.com/sun-guannan/VectCutAPI/blob/main/pyJianYingDraft/metadata/capcut_transition_meta.py)

## Fade Through Gray

<a id="xfade-fade-grays"></a>A drains to black-and-white, crossfades to B in gray, and B regains its colour.

Colour leaves the frame, the two shots blend in monochrome, colour comes back on the new one.

- **When:** Flashbacks, memories, moving from past to present.
- **Watch out:** Using it between two shots that are already low-saturation; nobody sees it.
- **Timing:** 0.8–1.2 s.
- **Also called:** Desaturate fade, Memory fade
- **Card:** https://skills.varg.ai/skills/xfade-fade-grays/

### FFmpeg

```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
 "[0:v]fps=30,scale=1920:1080,setsar=1,settb=AVTB,format=yuv420p[a];[1:v]fps=30,scale=1920:1080,setsar=1,settb=AVTB,format=yuv420p[b];\
  [a][b]xfade=transition=fadegrays:duration=0.5:offset=4.5[v];[0:a][1:a]acrossfade=d=0.5[a]" \
 -map "[v]" -map "[a]" out.mp4
```

### HyperFrames

Tween `filter: saturate(1→0)` on A and `saturate(0→1)` on B across a short opacity overlap.

Sources: [FFmpeg filters: xfade](https://ffmpeg.org/ffmpeg-filters.html#xfade) · [FFmpeg xfade gallery (trac wiki)](https://trac.ffmpeg.org/wiki/Xfade)

## Fast and Slow Fades

<a id="xfade-fade-fast-slow"></a>Dissolves with a curve: fadefast commits to B early, fadeslow lingers on A. Exist in FFmpeg 7+.

Like a cross dissolve, but the mix is not linear — the new shot takes over sooner (fast) or later (slow).

- **When:** When a linear dissolve feels mushy in the middle: fadefast keeps the pace up, fadeslow holds an emotional beat.
- **Watch out:** Older FFmpeg builds (6.x and earlier) do not have these names; check `ffmpeg -h filter=xfade`.
- **Timing:** 0.5–1 s.
- **Also called:** Eased dissolve
- **Card:** https://skills.varg.ai/skills/xfade-fade-fast-slow/

### FFmpeg

```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
 "[0:v]fps=30,scale=1920:1080,setsar=1,settb=AVTB,format=yuv420p[a];[1:v]fps=30,scale=1920:1080,setsar=1,settb=AVTB,format=yuv420p[b];\
  [a][b]xfade=transition=fadefast:duration=0.5:offset=4.5[v];[0:a][1:a]acrossfade=d=0.5[a]" \
 -map "[v]" -map "[a]" out.mp4
```

### Remotion

Pass an eased timing to `fade()`: `linearTiming({ durationInFrames: 20, easing: Easing.out(Easing.cubic) })`.

Sources: [FFmpeg filters: xfade](https://ffmpeg.org/ffmpeg-filters.html#xfade) · [FFmpeg xfade gallery (trac wiki)](https://trac.ffmpeg.org/wiki/Xfade) · [Remotion transition presentations](https://www.remotion.dev/docs/transitions/presentations)
