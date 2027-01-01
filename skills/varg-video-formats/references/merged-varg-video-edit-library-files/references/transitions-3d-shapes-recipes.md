# Transitions — 3D and geometric: full recipes

Full recipes, component credits and sources for 3D Cube, 3D Flip, Page Turn, Split and Slices, Shutter and Blinds and Clock Wipe, summarised in transitions.md.

Shared mechanics (CapCut apply steps, HyperFrames `.scene` background, Remotion overlap and shader flags, xfade normalisation and offset) are stated once in transitions.md.

## 3D Cube

<a id="cube-3d"></a>Both shots sit on faces of a cube that turns, carrying A away and B into view.

Built on [Cube](https://github.com/gl-transitions/gl-transitions/blob/master/transitions/Cube.glsl) by gre (gl-transitions), MIT. The write-up and recipes are varg's.

Perspective rotation around a vertical (or horizontal) edge with the two shots as adjacent faces.

- **When:** Slideshows, social carousels, playful product feature runs.
- **Watch out:** Cinematic or emotional content; it reads as a template effect.
- **Timing:** 0.5–1.0 s (CapCut Cube 0.47 s, Cube Rotate 1.0 s), ease-in-out
- **Also called:** Cube, Cube Rotate, Cubic Flip, cube spin, box rotate
- **Card:** https://skills.varg.ai/skills/cube-3d/

### FFmpeg

No cube in xfade. Use editly with gl-transitions (1.x name `cube`):
```js
import editly from 'editly';
await editly({ outPath: 'out.mp4', clips: [
  { layers: [{ type: 'video', path: 'a.mp4' }], transition: { name: 'cube', duration: 0.8 } },
  { layers: [{ type: 'video', path: 'b.mp4' }] },
]});
```

### HyperFrames

Block `transitions-3d` (perspective flip/rotate); or a parent with `perspective: 1200px` and tween `rotationY` -90 → 0 on B while A goes 0 → 90 around a shared edge (`transformOrigin`).

### Remotion

```tsx
import {glTransition} from '@gl-transitions/remotion';
<TransitionSeries.Transition presentation={glTransition({name: 'cube', params: {persp: 0.7, unzoom: 0.3}})} timing={linearTiming({durationInFrames: 24})} />
```
@remotion/transitions has no cube presentation; `swap({})` is a related 3D swap (HTML-in-canvas).

### CapCut

Transitions tab → 3D → Cube, Cube Rotate, Cubic Flip.

### Components

- Cube (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.cube/
- 3D Transitions (hyperframes): `npx hyperframes add transitions-3d` · https://skills.varg.ai/component/hf.transitions-3d/
- Swap (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.swap/

Sources: [@gl-transitions/remotion (README)](https://github.com/gl-transitions/gl-transitions/tree/master/packages/remotion) · [editly](https://github.com/mifi/editly) · [GL Transitions gallery](https://gl-transitions.com) · [CapCut Help: transitions](https://www.capcut.com/help/transitions-in-capcut) · [CapCut: transition categories](https://capcut.com/resource/add-video-transition-online) · [CapCut transition names + default durations (VectCut metadata)](https://github.com/sun-guannan/VectCutAPI/blob/main/pyJianYingDraft/metadata/capcut_transition_meta.py) · [CapCut transition names incl. Pro (pyCapCut metadata)](https://github.com/GuanYixuan/pyCapCut/blob/main/pycapcut/metadata/transition_meta.py)

## 3D Flip

<a id="flip-3d"></a>The frame flips over like a card; its back side is the next shot.

Built on [3D Transitions](https://github.com/heygen-com/hyperframes/tree/main/registry/blocks/transitions-3d) by HeyGen (HyperFrames), Apache-2.0. The write-up and recipes are varg's.

A rotates 180° in perspective around the centre axis and B is revealed on the reverse.

- **When:** Before/after, two sides of a story, playful reveals.
- **Watch out:** Long flips; and flipping footage that contains text (it mirrors mid-way).
- **Timing:** 0.4–1.0 s (CapCut Flip 1.0 s, Flip II 0.47 s), ease-in-out
- **Also called:** Flip, Flip II, Cutout Flip, Paper Flip, card flip, Flip & Zoom
- **Card:** https://skills.varg.ai/skills/flip-3d/

### FFmpeg

Approximate with a horizontal squeeze (A narrows to a line, B opens from it):
```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
"[0:v]fps=30,settb=AVTB,format=yuv420p[a];[1:v]fps=30,settb=AVTB,format=yuv420p[b];\
[a][b]xfade=transition=squeezeh:duration=0.5:offset=4.5[v];\
[0:a][1:a]acrossfade=d=0.5[au]" \
  -map "[v]" -map "[au]" -c:v libx264 -crf 18 -c:a aac out.mp4
```

### HyperFrames

Block `transitions-3d`; manual: `perspective` on the root, tween `#s1` `rotationY: 0→90` (power2.in, 0.3 s), then `#s2` `rotationY: -90→0` (power2.out, 0.3 s).

### Remotion

```tsx
import {TransitionSeries, linearTiming, springTiming} from '@remotion/transitions';
import {flip} from '@remotion/transitions/flip';

<TransitionSeries>
  <TransitionSeries.Sequence durationInFrames={90}><ShotA /></TransitionSeries.Sequence>
  <TransitionSeries.Transition presentation={flip({direction: 'from-left', perspective: 1000})} timing={linearTiming({durationInFrames: 20})} />
  <TransitionSeries.Sequence durationInFrames={90}><ShotB /></TransitionSeries.Sequence>
</TransitionSeries>
```

### CapCut

Transitions tab → 3D → Flip, Flip II, Cutout Flip, Paper Flip, Flip & Zoom.

### Components

- 3D Transitions (hyperframes): `npx hyperframes add transitions-3d` · https://skills.varg.ai/component/hf.transitions-3d/
- GridFlip (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.grid-flip/

Sources: [Remotion: presentations](https://www.remotion.dev/docs/transitions/presentations) · [FFmpeg filters: xfade](https://ffmpeg.org/ffmpeg-filters.html#xfade) · [CapCut Help: transitions](https://www.capcut.com/help/transitions-in-capcut) · [CapCut: transition categories](https://capcut.com/resource/add-video-transition-online) · [CapCut transition names + default durations (VectCut metadata)](https://github.com/sun-guannan/VectCutAPI/blob/main/pyJianYingDraft/metadata/capcut_transition_meta.py) · [CapCut transition names incl. Pro (pyCapCut metadata)](https://github.com/GuanYixuan/pyCapCut/blob/main/pycapcut/metadata/transition_meta.py)

## Page Turn

<a id="page-turn"></a>Shot A peels or turns like a page and the next shot lies underneath.

Built on [InvertedPageCurl](https://github.com/gl-transitions/gl-transitions/blob/master/transitions/InvertedPageCurl.glsl) by hewlett-packard (gl-transitions), MIT. The write-up and recipes are varg's.

A corner curls up (or the page swings around its spine), casting a light shadow on B.

- **When:** Storytelling, scrapbooks, recipes, children's content, magazine looks.
- **Watch out:** Fast-paced action edits; the metaphor slows things down.
- **Timing:** 0.5–1.0 s (CapCut Page Turning 0.47 s, Fold Over 1.0 s)
- **Also called:** Page Turning, Flip Page, Fold Over, page curl, book flip
- **Card:** https://skills.varg.ai/skills/page-turn/

### FFmpeg

No page curl in xfade; use editly + GL `InvertedPageCurl` or `BookFlip` (names identical in 1.x).

### HyperFrames

`transitions-3d` block, or `rotationY` around `transformOrigin: "left center"` on `#s1` (0 → -180) with `backface-visibility: hidden`.

### Remotion

```tsx
import {TransitionSeries, linearTiming, springTiming} from '@remotion/transitions';
import {bookFlip} from '@remotion/transitions/book-flip';

<TransitionSeries>
  <TransitionSeries.Sequence durationInFrames={90}><ShotA /></TransitionSeries.Sequence>
  <TransitionSeries.Transition presentation={bookFlip({direction: 'from-right'})} timing={linearTiming({durationInFrames: 24})} />
  <TransitionSeries.Sequence durationInFrames={90}><ShotB /></TransitionSeries.Sequence>
</TransitionSeries>
```
Curl: `glTransition({name: 'InvertedPageCurl'})`.

### CapCut

Transitions tab → 3D / Slide → Page Turning, Flip Page, Fold Over.

### Components

- InvertedPageCurl (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.inverted-page-curl/
- BookFlip (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.book-flip/
- Page Turn (remocn): `npx shadcn@latest add @remocn/page-turn` · https://skills.varg.ai/component/remocn.page-turn/
- Paper Tear (remocn): `npx shadcn@latest add @remocn/paper-tear` · https://skills.varg.ai/component/remocn.paper-tear/
- Torn Paper Rip (hyperframes): `npx hyperframes add torn-paper-rip` · https://skills.varg.ai/component/hf.torn-paper-rip/

Sources: [Remotion: presentations](https://www.remotion.dev/docs/transitions/presentations) · [@gl-transitions/remotion (README)](https://github.com/gl-transitions/gl-transitions/tree/master/packages/remotion) · [GL Transitions gallery](https://gl-transitions.com) · [CapCut Help: transitions](https://www.capcut.com/help/transitions-in-capcut) · [CapCut: transition categories](https://capcut.com/resource/add-video-transition-online) · [CapCut transition names + default durations (VectCut metadata)](https://github.com/sun-guannan/VectCutAPI/blob/main/pyJianYingDraft/metadata/capcut_transition_meta.py) · [CapCut transition names incl. Pro (pyCapCut metadata)](https://github.com/GuanYixuan/pyCapCut/blob/main/pycapcut/metadata/transition_meta.py)

## Split and Slices

<a id="split-slices"></a>The frame breaks into bars that slide apart or open like doors, revealing the next shot.

Built on [Doorway](https://github.com/gl-transitions/gl-transitions/blob/master/transitions/Doorway.glsl) by gre (gl-transitions), MIT. The write-up and recipes are varg's.

Two or more panels (horizontal, vertical or diagonal) move away from each other with B behind.

- **When:** Tech, sport and editorial pieces; section openers.
- **Watch out:** Many thin slices on detailed footage turn into visual noise.
- **Timing:** 0.4–0.6 s (CapCut Split/Slices 0.47 s), power3.inOut
- **Also called:** Split, Split III, Split IV, Horizontal Slice, Vertical Slices, Diagonal Slices, Open Horizontally, Open Vertically
- **Card:** https://skills.varg.ai/skills/split-slices/

### FFmpeg

```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
"[0:v]fps=30,settb=AVTB,format=yuv420p[a];[1:v]fps=30,settb=AVTB,format=yuv420p[b];\
[a][b]xfade=transition=vertopen:duration=0.5:offset=4.5[v];\
[0:a][1:a]acrossfade=d=0.5[au]" \
  -map "[v]" -map "[au]" -c:v libx264 -crf 18 -c:a aac out.mp4
```
Doors: vertopen/vertclose/horzopen/horzclose. Staggered slices: hlslice, hrslice, vuslice, vdslice.

### HyperFrames

Block `transitions-mechanical` / `transitions-grid`; GL: `Doorway` (splits and swings open).

### Remotion

Custom presentation: render `children` twice, each clipped to half (`clipPath: inset(0 50% 0 0)` / `inset(0 0 0 50%)`), translating ±50% by `presentationProgress` on the exiting side.

### CapCut

Transitions tab → Split → Split, Split III, Split IV, Horizontal Slice, Vertical Slices, Diagonal Slices, Open Horizontally, Open Vertically.

### Components

- Doorway (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.doorway/
- Mechanical Transitions (hyperframes): `npx hyperframes add transitions-mechanical` · https://skills.varg.ai/component/hf.transitions-mechanical/
- Grid Transitions (hyperframes): `npx hyperframes add transitions-grid` · https://skills.varg.ai/component/hf.transitions-grid/
- Mondrian Split (remocn): `npx shadcn@latest add @remocn/mondrian-split` · https://skills.varg.ai/component/remocn.mondrian-split/

Sources: [FFmpeg filters: xfade](https://ffmpeg.org/ffmpeg-filters.html#xfade) · [Remotion: custom presentations](https://www.remotion.dev/docs/transitions/presentations/custom) · [CapCut Help: transitions](https://www.capcut.com/help/transitions-in-capcut) · [CapCut: transition categories](https://capcut.com/resource/add-video-transition-online) · [CapCut transition names + default durations (VectCut metadata)](https://github.com/sun-guannan/VectCutAPI/blob/main/pyJianYingDraft/metadata/capcut_transition_meta.py)

## Shutter and Blinds

<a id="shutter-blinds"></a>Stripes close over A like blinds or a shutter, then open on B.

Built on [Venetian Blinds](https://remocn.dev/r/venetian-blinds.json) by Kapish Dima (remocn), MIT. The write-up and recipes are varg's.

Repeated horizontal or vertical bars rotate or slide closed, then reopen on the new image.

- **When:** Mechanical, clinical or retro tech looks; photo slideshows.
- **Watch out:** Too few slats looks crude, too many shimmers; 6–16 bars depending on energy.
- **Timing:** 0.5–0.6 s (CapCut Shutter 0.47 s, Shutter II 0.6 s)
- **Also called:** Shutter, Shutter II, venetian blinds, window blinds, Blinds
- **Card:** https://skills.varg.ai/skills/shutter-blinds/

### FFmpeg

10 horizontal blinds via a custom xfade expression (tested; P runs 1→0):
```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
"[0:v]fps=30,settb=AVTB,format=yuv420p[a];[1:v]fps=30,settb=AVTB,format=yuv420p[b];\
 [a][b]xfade=transition=custom:duration=0.6:offset=4.4:expr='if(gt(mod(Y*10/H,1),P),B,A)'[v]" -map "[v]" out.mp4
```

### HyperFrames

Block `transitions-cover` (horizontal and vertical blinds), `transitions-mechanical` (shutter).

### Remotion

`glTransition({name: 'windowblinds'})` (1.x name; `WindowBlinds` in 2.0).

### CapCut

Transitions tab → Basic / Split → Shutter, Shutter II.

### Components

- Venetian Blinds (remocn): `npx shadcn@latest add @remocn/venetian-blinds` · https://skills.varg.ai/component/remocn.venetian-blinds/
- Cover Transitions (hyperframes): `npx hyperframes add transitions-cover` · https://skills.varg.ai/component/hf.transitions-cover/
- Mechanical Transitions (hyperframes): `npx hyperframes add transitions-mechanical` · https://skills.varg.ai/component/hf.transitions-mechanical/

Sources: [FFmpeg filters: xfade](https://ffmpeg.org/ffmpeg-filters.html#xfade) · [@gl-transitions/remotion (README)](https://github.com/gl-transitions/gl-transitions/tree/master/packages/remotion) · [CapCut Help: transitions](https://www.capcut.com/help/transitions-in-capcut) · [CapCut: transition categories](https://capcut.com/resource/add-video-transition-online) · [CapCut transition names + default durations (VectCut metadata)](https://github.com/sun-guannan/VectCutAPI/blob/main/pyJianYingDraft/metadata/capcut_transition_meta.py)

## Clock Wipe

<a id="clock-wipe"></a>A hand sweeps around the centre like a clock, replacing A with B.

Built on [Radial Transitions](https://github.com/heygen-com/hyperframes/tree/main/registry/blocks/transitions-radial) by HeyGen (HyperFrames), Apache-2.0. The write-up and recipes are varg's.

A radial edge rotates 360° from 12 o'clock; Windmill uses several blades.

- **When:** Countdowns, time-based stories, playful retro edits.
- **Watch out:** Modern minimalist brands; it is a strongly retro look.
- **Timing:** 0.5–1.0 s (CapCut Clock wipe 0.47 s)
- **Also called:** Clock wipe, radial wipe, Windmill, angular wipe
- **Card:** https://skills.varg.ai/skills/clock-wipe/

### FFmpeg

```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
"[0:v]fps=30,settb=AVTB,format=yuv420p[a];[1:v]fps=30,settb=AVTB,format=yuv420p[b];\
[a][b]xfade=transition=radial:duration=0.8:offset=4.2[v];\
[0:a][1:a]acrossfade=d=0.8[au]" \
  -map "[v]" -map "[au]" -c:v libx264 -crf 18 -c:a aac out.mp4
```

### HyperFrames

Block `transitions-radial`; CSS clock wipe: a 9-point polygon stepped through 4 quadrants.

### Remotion

```tsx
import {TransitionSeries, linearTiming, springTiming} from '@remotion/transitions';
import {clockWipe} from '@remotion/transitions/clock-wipe';

<TransitionSeries>
  <TransitionSeries.Sequence durationInFrames={90}><ShotA /></TransitionSeries.Sequence>
  <TransitionSeries.Transition presentation={clockWipe({width: 1920, height: 1080})} timing={linearTiming({durationInFrames: 24})} />
  <TransitionSeries.Sequence durationInFrames={90}><ShotB /></TransitionSeries.Sequence>
</TransitionSeries>
```
`clockWipe()` requires `width` and `height`.

### CapCut

Transitions tab → Basic / Wipe → Clock wipe, Windmill.

### Components

- Radial Transitions (hyperframes): `npx hyperframes add transitions-radial` · https://skills.varg.ai/component/hf.transitions-radial/

Sources: [FFmpeg filters: xfade](https://ffmpeg.org/ffmpeg-filters.html#xfade) · [Remotion: presentations](https://www.remotion.dev/docs/transitions/presentations) · [CapCut Help: transitions](https://www.capcut.com/help/transitions-in-capcut) · [CapCut: transition categories](https://capcut.com/resource/add-video-transition-online) · [CapCut transition names + default durations (VectCut metadata)](https://github.com/sun-guannan/VectCutAPI/blob/main/pyJianYingDraft/metadata/capcut_transition_meta.py)
