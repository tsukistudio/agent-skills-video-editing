# Transitions — FFmpeg, GL and MoviePy implementation: full recipes

Full recipes, component credits and sources for FFmpeg xfade Chain for N Clips, FFmpeg xfade Transition Reference, Normalize Clips Before xfade, GL Transitions via editly or FFmpeg, MoviePy Crossfade and Slide and Custom xfade Expression, summarised in transitions.md.

Shared mechanics (CapCut apply steps, HyperFrames `.scene` background, Remotion overlap and shader flags, xfade normalisation and offset) are stated once in transitions.md.

## FFmpeg xfade Chain for N Clips

<a id="ffmpeg-xfade-chain"></a>Chain xfade + acrossfade across N clips; offset of the k-th transition = d1+…+dk − k·T.

Every join gets the same transition; total length = sum of clip durations − (N−1)·T.

- **When:** Batch slideshows, AI-shot sequences and reels where an agent must join many clips with transitions in one render.
- **Watch out:** Offsets computed from the source clips instead of the running output; and clips shorter than T.
- **Timing:** T usually 0.3–1.0 s; same T for every join keeps the math simple
- **Also called:** xfade offset math, chained xfade, acrossfade chain, slideshow transitions
- **Card:** https://skills.varg.ai/skills/ffmpeg-xfade-chain/

### FFmpeg

Each xfade's offset is measured on its first input, which is the output of the previous xfade (already shortened by (k−1)·T). So offset_k = (d1 + … + dk) − k·T. `acrossfade` overlaps audio by the same T, keeping it in sync.
```bash
#!/usr/bin/env bash
# xfade-chain.sh <transition> <T> out.mp4 clip1 clip2 [clip3 ...]   (tested with ffmpeg 8.1)
set -euo pipefail
TR=$1; T=$2; OUT=$3; shift 3
W=1080; H=1920; FPS=30; n=$#; i=0; off=0; f=""; inputs=()
for c in "$@"; do
  inputs+=(-i "$c")
  f+="[$i:v]fps=$FPS,scale=$W:$H:force_original_aspect_ratio=decrease,pad=$W:$H:(ow-iw)/2:(oh-ih)/2,setsar=1,format=yuv420p,settb=AVTB,setpts=PTS-STARTPTS[v$i];"
  f+="[$i:a]aresample=48000,aformat=channel_layouts=stereo,asetpts=PTS-STARTPTS[a$i];"
  i=$((i+1))
done
vp=v0; ap=a0; i=1
for c in "${@:1:$((n-1))}"; do
  d=$(ffprobe -v error -show_entries format=duration -of csv=p=0 "$c")
  off=$(echo "$off + $d - $T" | bc -l)            # offset_k = d1+..+dk - k*T
  f+="[$vp][v$i]xfade=transition=$TR:duration=$T:offset=$off[vx$i];"
  f+="[$ap][a$i]acrossfade=d=$T[ax$i];"
  vp=vx$i; ap=ax$i; i=$((i+1))
done
ffmpeg -y "${inputs[@]}" -filter_complex "${f%;}" -map "[$vp]" -map "[$ap]" \
  -c:v libx264 -crf 18 -pix_fmt yuv420p -c:a aac -movflags +faststart "$OUT"
```
Tested: 5 s + 4 s + 6 s with T = 0.5 → 14.0 s output.

Sources: [FFmpeg filters: xfade](https://ffmpeg.org/ffmpeg-filters.html#xfade) · [FFmpeg filters: acrossfade](https://ffmpeg.org/ffmpeg-filters.html#acrossfade) · [FFmpeg filters: settb](https://ffmpeg.org/ffmpeg-filters.html#settb_002c-asettb)

## FFmpeg xfade Transition Reference

<a id="ffmpeg-xfade-reference"></a>All 58 built-in xfade transitions plus custom expressions, grouped by look, with the options that matter.

Fades, wipes, slides, covers/reveals, shape opens, slices, wind, squeeze, zoom, pixelize, blur.

- **When:** Pick a transition name for any ffmpeg join; check here before writing a custom expression.
- **Watch out:** Expecting camera-style effects (whip, spin, shake, glitch, light leak, 3D) from xfade; those need filter chains or GL/HTML engines.
- **Timing:** duration 0–60 s (default 1); offset in seconds from the first input's start (default 0)
- **Also called:** xfade list, xfade transitions, xfade names, xfade custom expr
- **Card:** https://skills.varg.ai/skills/ffmpeg-xfade-reference/

### FFmpeg

Options: `transition`, `duration`, `offset`, `expr`. Both inputs must be constant frame rate with the same resolution, pixel format, frame rate and timebase.

Fades: fade, fadefast, fadeslow, fadeblack, fadewhite, fadegrays, dissolve (dithered), distance.
Wipes: wipeleft/right/up/down, wipetl/tr/bl/br, diagtl/tr/bl/br, smoothleft/right/up/down (soft edge).
Moves: slideleft/right/up/down (push), coverleft/right/up/down (B over A), revealleft/right/up/down (A off B).
Shapes: circleopen, circleclose, circlecrop, rectcrop, vertopen, vertclose, horzopen, horzclose, radial (clock).
Slices and wind: hlslice, hrslice, vuslice, vdslice, hlwind, hrwind, vuwind, vdwind.
Other: squeezeh, squeezev, zoomin, pixelize, hblur, custom.

Custom: variables X, Y, W, H, P, PLANE, A, B and a0..a3(x,y), b0..b3(x,y). P runs from 1 at the start of the transition to 0 at the end (verified), so `if(gt(X/W,P),B,A)` reveals B from the right:
```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
"[0:v]fps=30,settb=AVTB,format=yuv420p[a];[1:v]fps=30,settb=AVTB,format=yuv420p[b];\
 [a][b]xfade=transition=custom:duration=0.6:offset=4.4:expr='if(gt(mod(Y*10/H,1),P),B,A)'[v]" -map "[v]" blinds.mp4
```
GPU variants exist (`xfade_opencl`, `xfade_vulkan`) with a smaller set.

Sources: [FFmpeg filters: xfade](https://ffmpeg.org/ffmpeg-filters.html#xfade)

## Normalize Clips Before xfade

<a id="ffmpeg-normalize-before-xfade"></a>The #1 xfade failure: inputs differ in size, fps or timebase. Normalize every input first.

No visual change; it makes the filter graph valid.

- **When:** Every time clips come from different sources (phone + screen recording + AI video).
- **Watch out:** Fixing only fps: `fps=30` alone still leaves a different timebase (1/30 vs 1/15360) and xfade still fails.
- **Timing:** Applies before any transition
- **Also called:** timebase mismatch, xfade error, do not match, settb AVTB, fps normalize
- **Card:** https://skills.varg.ai/skills/ffmpeg-normalize-before-xfade/

### FFmpeg

Errors you will see (reproduced with ffmpeg 8.1):
- `First input link main parameters (size 1280x720) do not match the corresponding second input link xfade parameters (size 1920x1080)`
- `First input link main timebase (1/15360) do not match the corresponding second input link xfade timebase (1/12800)`

Normalize each input (video and audio):
```bash
[i:v]fps=30,scale=1080:1920:force_original_aspect_ratio=decrease,pad=1080:1920:(ow-iw)/2:(oh-ih)/2,\
setsar=1,format=yuv420p,settb=AVTB,setpts=PTS-STARTPTS[vi];
[i:a]aresample=48000,aformat=channel_layouts=stereo,asetpts=PTS-STARTPTS[ai];
```
Also: variable-frame-rate phone video needs `fps=` first; still images need `-loop 1 -t <dur>` (or `loop`) to become video; clips without audio need `anullsrc` for acrossfade.

Sources: [FFmpeg filters: xfade](https://ffmpeg.org/ffmpeg-filters.html#xfade) · [FFmpeg filters: settb](https://ffmpeg.org/ffmpeg-filters.html#settb_002c-asettb)

## GL Transitions via editly or FFmpeg

<a id="gl-transitions-ffmpeg-editly"></a>Run any of the ~125 GLSL gl-transitions between clips: editly (no custom build) or a patched FFmpeg.

Built on [Cube](https://github.com/gl-transitions/gl-transitions/blob/master/transitions/Cube.glsl) by gre (gl-transitions), MIT. The write-up and recipes are varg's.

Cube, page curl, doorway, morph, burn, glitch and other shader transitions xfade cannot do.

- **When:** Server-side batch renders that need 3D or organic transitions without a browser.
- **Watch out:** Mixing name sets: editly depends on gl-transitions 1.x (`crosswarp`, `cube`), the 2.0 catalog uses PascalCase (`CrossWarp`, `Cube`).
- **Timing:** 0.5–1.0 s typical
- **Also called:** gltransition filter, ffmpeg-gl-transition, editly, ffmpeg-concat, GLSL transitions
- **Card:** https://skills.varg.ai/skills/gl-transitions-ffmpeg-editly/

### FFmpeg

FFmpeg itself has no GL transitions. Option 1, editly (Node, standard ffmpeg):
```js
import editly from 'editly';
await editly({
  outPath: 'out.mp4',
  defaults: { transition: { name: 'crosswarp', duration: 0.5 } },
  clips: [
    { layers: [{ type: 'video', path: 'a.mp4' }] },
    { transition: { name: 'cube', duration: 1, params: { persp: 0.5 } }, layers: [{ type: 'video', path: 'b.mp4' }] },
    { layers: [{ type: 'video', path: 'c.mp4' }] },
  ],
});
```
`transition` on a clip applies between it and the next; also `random`, `dummy`, `directional-left|right|up|down`.
Option 2, the third-party `gltransition` filter (rebuild FFmpeg with the patch, needs an OpenGL/EGL context):
```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex "gltransition=duration=1:offset=2:source=CrossWarp.glsl" out.mp4
```
The filter sets only `progress` and `ratio`; bake parameter uniforms into constants, and transitions that need extra textures do not work.

### Components

- Cube (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.cube/
- CrossZoom (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.cross-zoom/
- DirectionalWarp (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.directional-warp/
- Doorway (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.doorway/
- InvertedPageCurl (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.inverted-page-curl/
- FilmBurn (gl-transitions): `npm install gl-transitions` · https://skills.varg.ai/component/glt.film-burn/

Sources: [editly](https://github.com/mifi/editly) · [ffmpeg-gl-transition (third-party filter)](https://github.com/transitive-bullshit/ffmpeg-gl-transition) · [GL Transitions gallery](https://gl-transitions.com) · [gl-transitions 2.0 changelog (renames)](https://github.com/gl-transitions/gl-transitions/blob/master/packages/gl-transitions/CHANGELOG.md)

## MoviePy Crossfade and Slide

<a id="moviepy-crossfade"></a>In MoviePy v2, crossfade with vfx.CrossFadeIn plus negative padding (or with_start in a CompositeVideoClip).

Crossfades and simple slide-ins from Python.

- **When:** Python pipelines that already use MoviePy; quick prototypes.
- **Watch out:** v1 syntax (`crossfadein`, `set_start`, `subclip`) on MoviePy 2.x; and slow renders of long timelines.
- **Timing:** Any; T = 0.5 s in the example
- **Also called:** moviepy, CrossFadeIn, concatenate_videoclips padding, CompositeVideoClip
- **Card:** https://skills.varg.ai/skills/moviepy-crossfade/

### MoviePy

Tested with MoviePy 2.2.1 (5 s + 4 s, T = 0.5 → 8.5 s):
```python
from moviepy import VideoFileClip, CompositeVideoClip, concatenate_videoclips, vfx, afx
T = 0.5
a = VideoFileClip('a.mp4').subclipped(0, 5).with_effects([afx.AudioFadeOut(T)])
b = VideoFileClip('b.mp4').subclipped(0, 4).with_effects([vfx.CrossFadeIn(T), afx.AudioFadeIn(T)])
out = concatenate_videoclips([a, b], method='compose', padding=-T)
# same thing explicitly:
# out = CompositeVideoClip([a, b.with_start(a.duration - T)])
out.write_videofile('out.mp4', fps=30)
```
`CrossFadeIn` only works inside a composite (it fades the clip's mask). Other effects: `vfx.SlideIn(duration, side)`, `vfx.SlideOut`, `vfx.FadeIn/FadeOut` (through black), `vfx.Freeze`, `vfx.MultiplySpeed`.

Sources: [MoviePy v2 video effects (CrossFadeIn, SlideIn)](https://github.com/Zulko/moviepy/tree/master/moviepy/video/fx)

## Custom xfade Expression

<a id="xfade-custom-expr"></a>Write your own transition as a per-pixel expression with xfade=transition=custom:expr=…

Anything you can describe per pixel from A, B, X, Y and progress P: a checkerboard, a diagonal band, a noise threshold.

- **When:** When none of the 50+ named transitions fits and you still want a one-pass FFmpeg render.
- **Watch out:** Slow renders on long clips: the expression runs for every pixel of every frame of the overlap.
- **Timing:** As designed.
- **Also called:** xfade expr
- **Card:** https://skills.varg.ai/skills/xfade-custom-expr/

### FFmpeg

Use `transition=custom` with an `expr` in place of a named transition. P runs from 1 to 0 across the overlap; A and B are the two pixel values.
```bash
# vertical bands that flip at different times
xfade=transition=custom:duration=0.8:offset=4.2:expr='if(gt(P, mod(floor(X/(W/8)),2)*0.5+0.25), A, B)'
```

Sources: [FFmpeg filters: xfade](https://ffmpeg.org/ffmpeg-filters.html#xfade) · [FFmpeg xfade gallery (trac wiki)](https://trac.ffmpeg.org/wiki/Xfade)
