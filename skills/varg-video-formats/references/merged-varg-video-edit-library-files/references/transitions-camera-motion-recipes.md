# Transitions — camera motion, freeze and velocity: full recipes

Full recipes, component credits and sources for Whip Swipe, Spin, Camera Shake, Freeze Transition and Velocity Edit, summarised in transitions.md.

Shared mechanics (CapCut apply steps, HyperFrames `.scene` background, Remotion overlap and shader flags, xfade normalisation and offset) are stated once in transitions.md.

## Whip Swipe

<a id="whip-swipe"></a>A fast synthetic pan with heavy motion blur pushes A off and B in. Fakes a whip pan between any two shots.

Built on [Whip Pan](https://github.com/heygen-com/hyperframes/tree/main/registry/blocks/whip-pan) by HeyGen (HyperFrames), Apache-2.0. The write-up and recipes are varg's.

Both images streak sideways at high speed and the next shot snaps into place.

- **When:** Travel, lifestyle, energetic product edits, on a whoosh SFX; matches footage that already moves sideways.
- **Watch out:** Direction changes between consecutive whips, and whips longer than 0.4 s (they read as slides).
- **Timing:** 0.2–0.35 s (6–10 frames at 30 fps), ease-in-out with the blur peaking mid-way
- **Also called:** Swipe Left, Whip Tear, Woosh, whip pan transition, swish, swipe transition
- **Card:** https://skills.varg.ai/skills/whip-swipe/

### FFmpeg

Push with horizontal motion blur over the transition window (A is 5 s, T = 0.25 s):
```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
"[0:v]fps=30,settb=AVTB,format=yuv420p[a];[1:v]fps=30,settb=AVTB,format=yuv420p[b];\
 [a][b]xfade=transition=slideleft:duration=0.25:offset=4.75,\
gblur=sigma=40:sigmaV=0:steps=2:enable='between(t,4.75,5.0)'[v]" -map "[v]" out.mp4
```
Add a whoosh: `[2:a]adelay=4700:all=1` mixed in with amix.

### HyperFrames

Shader `whip-pan` from `@hyperframes/shader-transitions` placed at the cut (t = 4 s):
```html
<div id="s1" class="scene" style="background:#0a0a0a"><video src="a.mp4" muted playsinline></video></div>
<div id="s2" class="scene" style="background:#0a0a0a"><video src="b.mp4" muted playsinline></video></div>
<script src="https://cdn.jsdelivr.net/npm/@hyperframes/shader-transitions/dist/index.global.js"></script>
<script>
  const tl = HyperShader.init({ bgColor: "#0a0a0a", scenes: ["s1", "s2"],
    transitions: [{ time: 4, shader: "whip-pan", duration: 0.35 }] });
  window.__timelines = window.__timelines || {}; window.__timelines["main"] = tl;
</script>
```
Or install the ready block: `npx hyperframes add whip-pan`. DOM version with matched velocity and capped motion blur: `npx hyperframes add whip-pan-cut`.

### Remotion

remocn `whipPan()` presentation (direction left/right/up/down, blur 24 px, ~26 frames):
```tsx
import {whipPan} from '@/components/remocn/whip-pan';
<TransitionSeries.Transition timing={linearTiming({durationInFrames: 26})} presentation={whipPan()} />
```
Without it: `slide({direction: 'from-right'})` with `linearTiming({durationInFrames: 8})`.

### CapCut

Transitions tab → Camera / Slide → Swipe Left, Whip Tear, Woosh, 2-Screen Swipe.

### Components

- Whip Pan (hyperframes): `npx hyperframes add whip-pan` · https://skills.varg.ai/component/hf.whip-pan/
- Whip Pan Cut (hyperframes): `npx hyperframes add whip-pan-cut` · https://skills.varg.ai/component/hf.whip-pan-cut/
- Whip Pan (remocn): `npx shadcn@latest add @remocn/whip-pan` · https://skills.varg.ai/component/remocn.whip-pan/
- Motion Blur (hyperframes): `npx hyperframes add motion-blur` · https://skills.varg.ai/component/hf.motion-blur/

Sources: [FFmpeg filters: xfade](https://ffmpeg.org/ffmpeg-filters.html#xfade) · [FFmpeg filters: gblur](https://ffmpeg.org/ffmpeg-filters.html#gblur) · [remocn: Whip Pan](https://remocn.dev/docs/transitions/whip-pan) · [HyperFrames: @hyperframes/shader-transitions](https://hyperframes.heygen.com/packages/shader-transitions) · [CapCut Help: transitions](https://www.capcut.com/help/transitions-in-capcut) · [CapCut: transition categories](https://capcut.com/resource/add-video-transition-online) · [CapCut transition names + default durations (VectCut metadata)](https://github.com/sun-guannan/VectCutAPI/blob/main/pyJianYingDraft/metadata/capcut_transition_meta.py) · [CapCut transition names incl. Pro (pyCapCut metadata)](https://github.com/GuanYixuan/pyCapCut/blob/main/pycapcut/metadata/transition_meta.py)

## Spin

<a id="spin-rotate"></a>The frame rotates fast around its centre (with blur) and comes out of the spin on the next shot.

Built on [Revolve](https://github.com/gl-transitions/gl-transitions/blob/master/transitions/Revolve.glsl) by bread (gl-transitions), MIT. The write-up and recipes are varg's.

A spins 90–360° and blurs; B spins in from the same direction and stops upright.

- **When:** Party, music, playful and transformation edits; matches footage with rotating motion.
- **Watch out:** Long slow spins (nausea) and spinning text-heavy shots.
- **Timing:** 0.3–0.8 s (CapCut Rotate CW II 0.8 s), ease-in-out
- **Also called:** Rotate CW II, Rotate CCW II, Center Rotate, Axis Rotation, CW Swirl, spin transition, roll transition
- **Card:** https://skills.varg.ai/skills/spin-rotate/

### FFmpeg

Spin out of A in its last 0.3 s, spin into B in its first 0.3 s (rotate's angle is a per-frame expression):
```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
"[0:v]trim=0:5,setpts=PTS-STARTPTS,rotate=a='if(gte(t,4.7),PI*((t-4.7)/0.3)^2,0)',gblur=sigma=10:enable='gte(t,4.85)'[a];\
 [1:v]trim=0:4,setpts=PTS-STARTPTS,rotate=a='if(lt(t,0.3),-PI*(1-t/0.3)^2,0)',gblur=sigma=10:enable='lt(t,0.15)'[b];\
 [a][b]concat=n=2:v=1:a=0[v]" -map "[v]" out.mp4
```
Corners show `fillcolor` (black); scale both by 1.5 before rotating to hide them.

### HyperFrames

```js
tl.to("#s1", { rotation: 180, scale: 1.4, filter: "blur(10px)", opacity: 0, duration: 0.35, ease: "power3.in" }, T);
tl.fromTo("#s2", { rotation: -180, scale: 1.4, filter: "blur(10px)", opacity: 0 }, { rotation: 0, scale: 1, filter: "blur(0px)", opacity: 1, duration: 0.35, ease: "power3.out" }, T);
```

### Remotion

Custom presentation: `transform: rotate(${presentationProgress * 180}deg) scale(...)` on the exiting side, the reverse on the entering side; or `glTransition({name: 'Revolve_Left'})` (1.x name).

### CapCut

Transitions tab → Camera → Rotate CW II, Rotate CCW II, Center Rotate, Axis Rotation, CW Swirl.

### Components

- Revolve (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.revolve/
- DreamyZoom (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.dreamy-zoom/
- 3D Transitions (hyperframes): `npx hyperframes add transitions-3d` · https://skills.varg.ai/component/hf.transitions-3d/

Sources: [FFmpeg filters: rotate](https://ffmpeg.org/ffmpeg-filters.html#rotate) · [Remotion: custom presentations](https://www.remotion.dev/docs/transitions/presentations/custom) · [CapCut Help: transitions](https://www.capcut.com/help/transitions-in-capcut) · [CapCut: transition categories](https://capcut.com/resource/add-video-transition-online) · [CapCut transition names + default durations (VectCut metadata)](https://github.com/sun-guannan/VectCutAPI/blob/main/pyJianYingDraft/metadata/capcut_transition_meta.py) · [CapCut transition names incl. Pro (pyCapCut metadata)](https://github.com/GuanYixuan/pyCapCut/blob/main/pycapcut/metadata/transition_meta.py)

## Camera Shake

<a id="camera-shake"></a>A short violent shake (often with a zoom) hits on the cut, like an impact or a bass hit.

Built on [Camera Shake](https://github.com/heygen-com/hyperframes/tree/main/registry/components/camera-shake) by HeyGen (HyperFrames), Apache-2.0. The write-up and recipes are varg's.

The image jolts in x/y and slightly in scale for a few frames around the cut, then calms.

- **When:** Drops, punches, slams, gaming and hype edits.
- **Watch out:** Shaking calm or informational content; long shakes.
- **Timing:** 0.2–0.8 s (CapCut Shake 3 0.8 s); strongest on the first 3–4 frames
- **Also called:** Shake 3, Jerky Camera, Zoom Shake 2, Shake down, impact shake, shake transition
- **Card:** https://skills.varg.ai/skills/camera-shake/

### FFmpeg

Shake the first 0.4 s of B with crop offsets driven by sin/cos (crop x/y are evaluated per frame):
```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
"[1:v]crop=w=iw-48:h=ih-48:x='24+24*sin(t*61)*max(0,1-t/0.4)':y='24+24*cos(t*47)*max(0,1-t/0.4)',scale=1280:720,setsar=1[b];\
 [0:v][b]concat=n=2:v=1:a=0[v]" -map "[v]" out.mp4
```

### HyperFrames

`npx hyperframes add camera-shake` (nine measured handheld/telephoto/rig profiles for any wrapper).

### Remotion

Wrap B in `<AbsoluteFill style={{transform: `translate(${dx}px, ${dy}px)`}}>` where dx/dy come from `noise2D` (@remotion/noise) times a decaying envelope from `interpolate(frame, [0, 12], [1, 0])`. remocn `impact-shake`, `lens-zoom` include shake.

### CapCut

Transitions tab → Camera → Shake 3, Jerky Camera, Zoom Shake 2, Shake down. Or Effects → Video effects → a Shake effect over the first frames of B.

### Components

- Camera Shake (hyperframes): `npx hyperframes add camera-shake` · https://skills.varg.ai/component/hf.camera-shake/
- Impact Shake (remocn): `npx shadcn@latest add @remocn/impact-shake` · https://skills.varg.ai/component/remocn.impact-shake/
- Lens Zoom (remocn): `npx shadcn@latest add @remocn/lens-zoom` · https://skills.varg.ai/component/remocn.lens-zoom/

Sources: [FFmpeg filters: crop](https://ffmpeg.org/ffmpeg-filters.html#crop) · [CapCut Help: transitions](https://www.capcut.com/help/transitions-in-capcut) · [CapCut: transition categories](https://capcut.com/resource/add-video-transition-online) · [CapCut transition names + default durations (VectCut metadata)](https://github.com/sun-guannan/VectCutAPI/blob/main/pyJianYingDraft/metadata/capcut_transition_meta.py) · [CapCut transition names incl. Pro (pyCapCut metadata)](https://github.com/GuanYixuan/pyCapCut/blob/main/pycapcut/metadata/transition_meta.py)

## Freeze Transition

<a id="freeze-transition"></a>Trend: freeze on a frame with a flash, cut out or zoom the subject, add a label, then cut to the next shot.

Built on [Beat Freeze Cut](https://github.com/heygen-com/hyperframes/tree/main/registry/blocks/beat-freeze-cut) by HeyGen (HyperFrames), Apache-2.0. The write-up and recipes are varg's.

Motion stops with a white flash, the subject pops (outline, cut-out, zoom or paper texture), a beat later the edit moves on.

- **When:** Friend-group intros, sports highlights, outfit reveals, "that's me" memes, on a beat hit.
- **Watch out:** Freezing on motion-blurred frames; using it on every cut.
- **Timing:** Flash 2–3 frames, hold 0.5–1.5 s, then hard cut on the next beat
- **Also called:** freeze frame transition, freeze cutout, freeze + flash, character freeze, photo freeze
- **Card:** https://skills.varg.ai/skills/freeze-transition/

### FFmpeg

Freeze 1 s at 2.0 s with a 2-frame flash and a slow 1.0→1.15 zoom on the held frame:
```bash
ffmpeg -i in.mp4 -filter_complex \
"[0:v]split[v1][v2];[v1]trim=0:2,setpts=PTS-STARTPTS,tpad=stop_mode=clone:stop_duration=1[f];\
 [v2]trim=2,setpts=PTS-STARTPTS[r];[f][r]concat=n=2:v=1:a=0,\
scale=w='trunc(1280*(1+if(between(t,2,3),(t-2)*0.15,0))/2)*2':h=-2:eval=frame,crop=1280:720,\
eq=brightness=0.7:enable='between(t,2,2.066)'[v]" -map "[v]" out.mp4
```
Subject cut-out needs a matte (background removal) composited over the frozen frame.

### HyperFrames

`npx hyperframes add beat-freeze-cut` (speed ramp, freeze hit and hard cut) plus `freeze-frame-dressing` (paper, tape and flash dressing for a frozen or background-removed subject).

### Remotion

`<Sequence freeze={60}>` around the shot for the hold, a white `<AbsoluteFill>` flash for 2 frames, `scale` interpolated on the frozen layer; cut-out via an alpha video/PNG above it.

### CapCut

Freeze (toolbar) → on the frozen clip add Effects (Flash, Shake) and Remove background / Cutout on a duplicated layer; add a text label; cut on the next beat.

### Components

- Beat Freeze Cut (hyperframes): `npx hyperframes add beat-freeze-cut` · https://skills.varg.ai/component/hf.beat-freeze-cut/
- Freeze-Frame Dressing (hyperframes): `npx hyperframes add freeze-frame-dressing` · https://skills.varg.ai/component/hf.freeze-frame-dressing/
- Editorial Flash Overlay (hyperframes): `npx hyperframes add editorial-flash-overlay` · https://skills.varg.ai/component/hf.editorial-flash-overlay/

Sources: [FFmpeg filters: tpad](https://ffmpeg.org/ffmpeg-filters.html#tpad) · [Remotion: <Sequence>](https://www.remotion.dev/docs/sequence) · [CapCut: freeze frame (resource article)](https://www.capcut.com/resource/davinci-resolve-freeze-frame)

## Velocity Edit

<a id="velocity-edit"></a>Trend: speed curves on every clip (fast-slow-fast) synced to the beat, often with shake and flash on hits.

Built on [Beat Freeze Cut](https://github.com/heygen-com/hyperframes/tree/main/registry/blocks/beat-freeze-cut) by HeyGen (HyperFrames), Apache-2.0. The write-up and recipes are varg's.

Each clip rushes in, drops into slow motion on the beat and rushes out; transitions are hidden in the fast parts.

- **When:** Dance, car, sport, gaming and fan edits on TikTok/Reels.
- **Watch out:** Footage below 60 fps for the slow parts; curves that ignore the beat.
- **Timing:** Fast parts 2–5×, slow parts 0.2–0.5×, slow point exactly on the beat
- **Also called:** velocity, velocity transition, speed curve edit, Montage curve, Hero curve, Bullet curve
- **Card:** https://skills.varg.ai/skills/velocity-edit/

### FFmpeg

Per clip: 3× in, 0.4× on the beat, 3× out, then concat clips (pitch kept by atempo; often the music replaces clip audio):
```bash
ffmpeg -i clip.mp4 -filter_complex \
"[0:v]split=3[s1][s2][s3];\
 [s1]trim=0:1.2,setpts=(PTS-STARTPTS)/3[v1];\
 [s2]trim=1.2:1.6,setpts=(PTS-STARTPTS)/0.4,minterpolate=fps=60[v2];\
 [s3]trim=1.6:3,setpts=(PTS-STARTPTS)/3[v3];\
 [v1][v2][v3]concat=n=3:v=1:a=0,fps=30[v]" -map "[v]" -an part.mp4
```

### HyperFrames

`rate` lane in `data-automation` with points like `{t:0,v:3},{t:0.4,v:0.4},{t:0.8,v:3}`; Studio speed presets include Montage, Hero, Bullet, Jump cut, Flash in, Flash out.

### Remotion

Per-frame speed function → accumulated `trimBefore` (Remotion speed-ramp snippet), with the slow point at the beat frame; add shake/flash overlays on the beat.

### CapCut

Speed → Curve → Montage / Hero / Bullet / Jump Cut / Flash In / Flash Out (or Custom), align the slow point to Beats markers, then add Shake/Flash effects on hits.

### Components

- Beat Freeze Cut (hyperframes): `npx hyperframes add beat-freeze-cut` · https://skills.varg.ai/component/hf.beat-freeze-cut/
- Beat Accent (hyperframes): `npx hyperframes add beat-accent` · https://skills.varg.ai/component/hf.beat-accent/
- Camera Shake (hyperframes): `npx hyperframes add camera-shake` · https://skills.varg.ai/component/hf.camera-shake/
- Motion Blur (hyperframes): `npx hyperframes add motion-blur` · https://skills.varg.ai/component/hf.motion-blur/

Sources: [FFmpeg filters: setpts](https://ffmpeg.org/ffmpeg-filters.html#setpts) · [Remotion: speed ramp snippet](https://www.remotion.dev/docs/miscellaneous/snippets/accelerated-video) · [HyperFrames: speed ramps](https://hyperframes.heygen.com/reference/speed-ramps) · [CapCut: speed curve tool](https://www.capcut.com/tools/speed-ramp)
