# Cuts — pacing and rhythm: full recipes

Speed ramp, freeze frame, beat-synced cut, split screen, montage, rhythmic cutting and pattern interrupt. Full recipes, component credits and sources for the takes summarised in cuts.md.

## Speed Ramp

<a id="speed-ramp"></a>Change playback speed within a shot (fast into a moment, slow on it, fast out) to stress the beat.

Built on [Beat Freeze Cut](https://github.com/heygen-com/hyperframes/tree/main/registry/blocks/beat-freeze-cut) by HeyGen (HyperFrames), Apache-2.0. The write-up and recipes are varg's.

Motion races, suddenly drops into slow motion on the key moment, then snaps back to speed.

- **When:** Sport, action, product hero shots, music edits; shoot at 60/120 fps for clean slow parts.
- **Watch out:** Slowing 24/30 fps footage below ~0.5× stutters; ramps on talking heads distort speech.
- **Timing:** Ramp transitions of 4–8 frames between speeds; slow section 0.3–0.5×
- **Also called:** time ramp, speed curve, velocity ramp, ramping
- **Card:** https://skills.varg.ai/skills/speed-ramp/

### FFmpeg

FFmpeg has no speed curve; approximate with constant-speed segments (1× → 2× → 0.5×):
```bash
ffmpeg -i in.mp4 -filter_complex \
"[0:v]split=3[s1][s2][s3];[0:a]asplit=3[t1][t2][t3];\
 [s1]trim=0:2,setpts=PTS-STARTPTS[v1];[t1]atrim=0:2,asetpts=PTS-STARTPTS[a1];\
 [s2]trim=2:4,setpts=(PTS-STARTPTS)/2[v2];[t2]atrim=2:4,asetpts=PTS-STARTPTS,atempo=2[a2];\
 [s3]trim=4:5,setpts=(PTS-STARTPTS)*2[v3];[t3]atrim=4:5,asetpts=PTS-STARTPTS,atempo=0.5[a3];\
 [v1][a1][v2][a2][v3][a3]concat=n=3:v=1:a=1[v][a]" -map "[v]" -map "[a]" -r 30 out.mp4
```
atempo accepts 0.5–100; chain it for more. Add `minterpolate=fps=60` for smoother slow motion.

### HyperFrames

A `rate` lane in `data-automation` (0.1–10, log-scale interpolation):
```html
<video src="clip.mp4" data-start="0" data-duration="4" data-track-index="0"
  data-automation='{"version":1,"lanes":[{"target":"rate","points":[{"t":0,"v":1},{"t":2,"v":4},{"t":4,"v":0.5}]}]}'></video>
```

### Remotion

`playbackRate` cannot be interpolated directly. Accumulate the rate per frame and pass it as `trimBefore`, as in Remotion's accelerated-video snippet (each frame wraps the video in `<Sequence from={frame}>`).

### CapCut

Select clip → Speed → Curve → a preset (Montage, Hero, Bullet, Jump Cut, Flash In, Flash Out) or Custom and drag the points.

### Components

- Beat Freeze Cut (hyperframes): `npx hyperframes add beat-freeze-cut` · https://skills.varg.ai/component/hf.beat-freeze-cut/

Sources: [Wikipedia: speed ramping](https://en.wikipedia.org/wiki/Speed_ramping) · [FFmpeg filters: setpts](https://ffmpeg.org/ffmpeg-filters.html#setpts) · [FFmpeg filters: atempo](https://ffmpeg.org/ffmpeg-filters.html#atempo) · [Remotion: speed ramp snippet](https://www.remotion.dev/docs/miscellaneous/snippets/accelerated-video) · [HyperFrames: speed ramps](https://hyperframes.heygen.com/reference/speed-ramps) · [CapCut: speed curve tool](https://www.capcut.com/tools/speed-ramp)

## Freeze Frame

<a id="freeze-frame"></a>Stop on a single frame for a beat, to introduce a character, land a joke or add a caption.

Built on [Beat Freeze Cut](https://github.com/heygen-com/hyperframes/tree/main/registry/blocks/beat-freeze-cut) by HeyGen (HyperFrames), Apache-2.0. The write-up and recipes are varg's.

Motion halts on one frame (often with a flash, a zoom or a name card), then resumes or cuts away.

- **When:** Character intros, "record scratch" moments, highlights in sport, the end of a short.
- **Watch out:** Freezing on a blurred frame; pick a sharp frame with a clear expression.
- **Timing:** 0.5–2 s hold; often a 2-frame white flash on entry
- **Also called:** freeze, hold frame, still frame, frame hold
- **Card:** https://skills.varg.ai/skills/freeze-frame/

### FFmpeg

Freeze at 2 s for 1 s and resume (tpad clones the last frame; apad keeps audio in sync):
```bash
ffmpeg -i in.mp4 -filter_complex \
"[0:v]split[v1][v2];[v1]trim=0:2,setpts=PTS-STARTPTS,tpad=stop_mode=clone:stop_duration=1[f];\
 [v2]trim=2,setpts=PTS-STARTPTS[r];[f][r]concat=n=2:v=1:a=0[v];\
 [0:a]asplit[a1][a2];[a1]atrim=0:2,asetpts=PTS-STARTPTS,apad=pad_dur=1[fa];\
 [a2]atrim=2,asetpts=PTS-STARTPTS[ra];[fa][ra]concat=n=2:v=0:a=1[a]" -map "[v]" -map "[a]" out.mp4
```
Alternative: `loop=loop=29:size=1:start=60,setpts=N/FRAME_RATE/TB` repeats frame 60.

### HyperFrames

Insert the held frame as an image clip (extract it first with ffmpeg), then resume the video with `data-media-start`:
```html
<img class="clip" src="held.png" data-start="2" data-duration="1" data-track-index="0" />
```
Arbitrary mid-source freezes need that pre-extracted still.

### Remotion

`<Sequence freeze={60}>` (v4.0.476+) or `<Freeze frame={60} active={(f) => f >= 60 && f < 90}>`; videos pause while frozen.

### CapCut

Playhead on the frame → Freeze in the toolbar (desktop, inserts a ~3 s still) or Edit → Freeze (mobile); drag its edges to set the hold.

### Components

- Beat Freeze Cut (hyperframes): `npx hyperframes add beat-freeze-cut` · https://skills.varg.ai/component/hf.beat-freeze-cut/
- Freeze-Frame Dressing (hyperframes): `npx hyperframes add freeze-frame-dressing` · https://skills.varg.ai/component/hf.freeze-frame-dressing/

Sources: [Wikipedia: freeze frame shot](https://en.wikipedia.org/wiki/Freeze_frame_shot) · [FFmpeg filters: tpad](https://ffmpeg.org/ffmpeg-filters.html#tpad) · [FFmpeg filters: loop](https://ffmpeg.org/ffmpeg-filters.html#loop) · [Remotion: <Freeze>](https://www.remotion.dev/docs/freeze) · [Remotion: <Sequence>](https://www.remotion.dev/docs/sequence) · [CapCut: freeze frame (resource article)](https://www.capcut.com/resource/davinci-resolve-freeze-frame)

## Beat-Synced Cut

<a id="beat-synced-cut"></a>Place cuts on the beats of the music so the edit feels driven by the track.

Built on [Beat Timeline](https://github.com/heygen-com/hyperframes/tree/main/registry/components/beat-timeline) by HeyGen (HyperFrames), Apache-2.0. The write-up and recipes are varg's.

Every cut lands on a kick, snare or downbeat; bigger changes on the bar or the drop.

- **When:** Montages, music videos, reels, ads with a music bed.
- **Watch out:** Cutting on every single beat for a whole piece gets monotonous; vary between beats, half-bars and bars.
- **Timing:** Cut 1–2 frames before the transient so the change lands with the sound
- **Also called:** cut to the beat, beat sync, music sync, auto beat
- **Card:** https://skills.varg.ai/skills/beat-synced-cut/

### FFmpeg

FFmpeg has no beat tracker. Get beat times elsewhere (e.g. `aubio beat song.wav`, librosa, or `npx hyperframes beats`), then trim each shot to the gap between beats:
```bash
# beats.txt: 0.00 0.52 1.04 1.56 ...
ffmpeg -i s1.mp4 -i s2.mp4 -i s3.mp4 -i song.wav -filter_complex \
"[0:v]trim=0:0.52,setpts=PTS-STARTPTS[a];[1:v]trim=0:0.52,setpts=PTS-STARTPTS[b];\
 [2:v]trim=0:1.04,setpts=PTS-STARTPTS[c];[a][b][c]concat=n=3:v=1:a=0[v]" \
  -map "[v]" -map 3:a -shortest out.mp4
```

### HyperFrames

`npx hyperframes beats` writes a Studio beat grid for the music `<audio>` (`data-timeline-role="music"`); for a full beat-cut video use the music-to-video workflow. Blocks: `beat-timeline`, `beat-accent`, `beat-freeze-cut`.

### Remotion

Convert beat seconds to frames (`Math.round(t * fps)`), compute each `durationInFrames` as the difference, map to `<Series.Sequence>`, and add `<Audio>` for the track.

### CapCut

Select the music → Beats (auto beat markers) → cut clips to the markers; templates also auto-sync clips to beats.

### Components

- Beat Timeline (hyperframes): `npx hyperframes add beat-timeline` · https://skills.varg.ai/component/hf.beat-timeline/
- Beat Accent (hyperframes): `npx hyperframes add beat-accent` · https://skills.varg.ai/component/hf.beat-accent/
- Beat Freeze Cut (hyperframes): `npx hyperframes add beat-freeze-cut` · https://skills.varg.ai/component/hf.beat-freeze-cut/
- varg Music Video (varg): `git clone https://github.com/vargHQ/code2video-templates && python3 code2video-templates/varg-music-video/scripts/songmap.py song.mp3 --lyrics lyrics.txt --out songmap.json` · https://skills.varg.ai/component/varg.music-video/
- Anime Triple Split (varg): `git clone https://github.com/vargHQ/code2video-templates && cd code2video-templates/anime-triple-split && bash make.command` · https://skills.varg.ai/component/varg.anime-triple-split/

Sources: [FFmpeg filters: concat](https://ffmpeg.org/ffmpeg-filters.html#concat-filter) · [FFmpeg filters: trim](https://ffmpeg.org/ffmpeg-filters.html#trim) · [CapCut Help: transitions](https://www.capcut.com/help/transitions-in-capcut)

## Split Screen

<a id="split-screen"></a>Show two or more shots at once in separate panels: comparison, reaction or simultaneous action.

Built on [Comparison Split](https://github.com/heygen-com/hyperframes/tree/main/registry/components/comparison-split) by HeyGen (HyperFrames), Apache-2.0. The write-up and recipes are varg's.

The frame divides into halves, thirds or a grid, each panel playing its own clip.

- **When:** Before/after, reaction videos, duets, comparisons, phone calls.
- **Watch out:** Panels with the important subject cropped off at the divider; reframe each clip for its panel.
- **Timing:** Panels can slide in over 8–12 frames, then hold
- **Also called:** split-screen, side by side, multi-screen, picture grid, triptych
- **Card:** https://skills.varg.ai/skills/split-screen/

### FFmpeg

Left/right halves at 1920×1080 (each clip cropped to its centre half):
```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
"[0:v]crop=iw/2:ih,scale=960:1080[l];[1:v]crop=iw/2:ih,scale=960:1080[r];\
 [l][r]hstack=inputs=2[v]" -map "[v]" -map 0:a -shortest out.mp4
```
For grids use `xstack=inputs=4:layout=0_0|w0_0|0_h0|w0_h0`.

### HyperFrames

Two clips on separate tracks clipped with CSS (`clip-path` or half-width wrappers); animated dividers: `comparison-split`, `before-after-wipe`.

### Remotion

```tsx
<AbsoluteFill style={{flexDirection: 'row'}}>
  <div style={{flex: 1, overflow: 'hidden'}}><Video src={a} style={{height: '100%', objectFit: 'cover'}} /></div>
  <div style={{flex: 1, overflow: 'hidden'}}><Video src={b} muted style={{height: '100%', objectFit: 'cover'}} /></div>
</AbsoluteFill>
```

### CapCut

Stack clips on overlay tracks and set Position/Scale per panel, or use a split-screen layout/template.

### Components

- Comparison Split (hyperframes): `npx hyperframes add comparison-split` · https://skills.varg.ai/component/hf.comparison-split/
- Before After Wipe (hyperframes): `npx hyperframes add before-after-wipe` · https://skills.varg.ai/component/hf.before-after-wipe/
- Anime Triple Split (varg): `git clone https://github.com/vargHQ/code2video-templates && cd code2video-templates/anime-triple-split && bash make.command` · https://skills.varg.ai/component/varg.anime-triple-split/
- Comic Panels (remocn): `npx shadcn@latest add @remocn/comic-panels` · https://skills.varg.ai/component/remocn.comic-panels/

Sources: [Wikipedia: split screen](https://en.wikipedia.org/wiki/Split_screen_(video_production)) · [FFmpeg filters: xstack](https://ffmpeg.org/ffmpeg-filters.html#xstack)

## Montage Sequence

<a id="montage-sequence"></a>A run of short shots, usually on music, that compresses time or builds one feeling.

Many 0.5–2 s shots in a row with a common rhythm, often with one recurring visual motif.

- **When:** Passage of time, progress, travel recaps, product feature runs, brand films.
- **Watch out:** Shots that are all the same size and motion; vary wide, medium and close and the direction of movement.
- **Timing:** 0.5–2 s per shot, on beats or half-bars
- **Also called:** montage, sequence of shots, training montage, time-compression montage
- **Card:** https://skills.varg.ai/skills/montage-sequence/

### FFmpeg

Concat many normalized shots (the concat filter accepts mixed sources after scaling):
```bash
ffmpeg -i s1.mp4 -i s2.mp4 -i s3.mp4 -i song.mp3 -filter_complex \
"[0:v]trim=0:1.2,setpts=PTS-STARTPTS,scale=1080:1920,setsar=1,fps=30[a];\
 [1:v]trim=0:0.8,setpts=PTS-STARTPTS,scale=1080:1920,setsar=1,fps=30[b];\
 [2:v]trim=0:1.6,setpts=PTS-STARTPTS,scale=1080:1920,setsar=1,fps=30[c];\
 [a][b][c]concat=n=3:v=1:a=0[v]" -map "[v]" -map 3:a -shortest out.mp4
```

### HyperFrames

Chain clips with relative `data-start` values; keep music on its own `<audio>` track; see `beat-timeline`.

### Remotion

Map an array of shots to `<Series.Sequence>`; put the music in a single `<Audio>` outside the series.

### CapCut

Import all shots, use AutoCut or a template, or cut manually to Beats markers.

### Components

- varg Music Video (varg): `git clone https://github.com/vargHQ/code2video-templates && python3 code2video-templates/varg-music-video/scripts/songmap.py song.mp3 --lyrics lyrics.txt --out songmap.json` · https://skills.varg.ai/component/varg.music-video/
- Beat Timeline (hyperframes): `npx hyperframes add beat-timeline` · https://skills.varg.ai/component/hf.beat-timeline/

Sources: [Wikipedia: montage (filmmaking)](https://en.wikipedia.org/wiki/Montage_(filmmaking)) · [FFmpeg filters: concat](https://ffmpeg.org/ffmpeg-filters.html#concat-filter)

## Rhythmic Cutting (3-2-1)

<a id="rhythmic-cutting-3-2-1"></a>Shorten shot lengths step by step (3 s, 2 s, 1 s, half a second) to build momentum into a payoff.

Built on [Beat Timeline](https://github.com/heygen-com/hyperframes/tree/main/registry/components/beat-timeline) by HeyGen (HyperFrames), Apache-2.0. The write-up and recipes are varg's.

Each shot is shorter than the last until the edit lands on a longer hero shot or a drop.

- **When:** Before a reveal, a drop in the music, a punchline or the product hero shot.
- **Watch out:** Accelerating with no payoff shot at the end; the rhythm needs a landing.
- **Timing:** e.g. 90, 60, 30, 15, 15 frames at 30 fps, then a 2–3 s hold
- **Also called:** accelerating cuts, shrinking shot lengths, 3-2-1 rhythm, build-up cutting
- **Card:** https://skills.varg.ai/skills/rhythmic-cutting-3-2-1/

### FFmpeg

Generate trims from a list of durations and concat (bash loop builds the filter):
```bash
d=(3 2 1 0.5 0.5); f=""; i=0
for x in "${d[@]}"; do f+="[$i:v]trim=0:$x,setpts=PTS-STARTPTS,fps=30[v$i];"; i=$((i+1)); done
for j in $(seq 0 $((i-1))); do f+="[v$j]"; done
ffmpeg -i s1.mp4 -i s2.mp4 -i s3.mp4 -i s4.mp4 -i s5.mp4 -filter_complex "${f}concat=n=$i:v=1:a=0[v]" -map "[v]" out.mp4
```

### HyperFrames

Set `data-duration` per clip to 3, 2, 1, 0.5, 0.5 with `data-start` chained to the previous id.

### Remotion

```tsx
const lengths = [90, 60, 30, 15, 15, 75];
<Series>{shots.map((s, i) => <Series.Sequence key={i} durationInFrames={lengths[i]}><Video src={s} /></Series.Sequence>)}</Series>
```

### CapCut

Trim clips to shrinking lengths on the main track; use Beats markers for the half-bar and bar positions.

### Components

- Beat Timeline (hyperframes): `npx hyperframes add beat-timeline` · https://skills.varg.ai/component/hf.beat-timeline/

Sources: [Walter Murch, In the Blink of an Eye (rule of six)](https://en.wikipedia.org/wiki/In_the_Blink_of_an_Eye_(Murch_book)) · [FFmpeg filters: concat](https://ffmpeg.org/ffmpeg-filters.html#concat-filter)

## Pattern Interrupt

<a id="pattern-interrupt"></a>Every few seconds of a short, break the visual pattern: angle, zoom, graphic, sound hit, so attention resets.

Built on [Beat Accent](https://github.com/heygen-com/hyperframes/tree/main/registry/components/beat-accent) by HeyGen (HyperFrames), Apache-2.0. The write-up and recipes are varg's.

A sudden zoom, a cut to B-roll, an on-screen graphic, a flash or a sound effect at regular intervals.

- **When:** Shorts, reels, TikToks and YouTube intros where viewers decide in seconds whether to stay.
- **Watch out:** Interrupts that do not relate to the words feel random; tie each one to a beat of the script.
- **Timing:** Every 2–4 s; each interrupt 3–10 frames
- **Also called:** visual reset, retention cut, scroll stopper, hook reset
- **Card:** https://skills.varg.ai/skills/pattern-interrupt/

### FFmpeg

Combine a punch-in segment, a 2-frame flash and a whoosh SFX at 3 s:
```bash
ffmpeg -i talk.mp4 -i whoosh.wav -filter_complex \
"[0:v]split[p][q];[p]trim=0:3,setpts=PTS-STARTPTS[w];\
 [q]trim=3,setpts=PTS-STARTPTS,crop=iw/1.2:ih/1.2,scale=1080:1920,setsar=1[t];\
 [w][t]concat=n=2:v=1:a=0,eq=brightness=0.6:enable='between(t,3,3.066)'[v];\
 [1:a]adelay=2950:all=1[s];[0:a][s]amix=inputs=2:normalize=0:duration=first[a]" \
  -map "[v]" -map "[a]" out.mp4
```

### HyperFrames

`beat-accent` (impact flash + micro scale pulse), `editorial-flash-overlay`, a punch-in tween on `.inner`, plus an SFX `<audio>` clip.

### Remotion

Schedule interrupts as an array of frames; render a `<Sequence>` per interrupt holding a scale change, a flash `<AbsoluteFill>` or an `<Audio>` SFX.

### CapCut

Split every few seconds and alternate Scale, add a Flash/Shake effect or a sticker, and drop a whoosh from Audio → Sound effects.

### Components

- Beat Accent (hyperframes): `npx hyperframes add beat-accent` · https://skills.varg.ai/component/hf.beat-accent/
- Editorial Flash Overlay (hyperframes): `npx hyperframes add editorial-flash-overlay` · https://skills.varg.ai/component/hf.editorial-flash-overlay/
- Impact Shake (remocn): `npx shadcn@latest add @remocn/impact-shake` · https://skills.varg.ai/component/remocn.impact-shake/
- Camera Shake (hyperframes): `npx hyperframes add camera-shake` · https://skills.varg.ai/component/hf.camera-shake/

Sources: [FFmpeg filters: crop](https://ffmpeg.org/ffmpeg-filters.html#crop) · [FFmpeg filters: amix](https://ffmpeg.org/ffmpeg-filters.html#amix) · [HyperFrames: HTML schema](https://hyperframes.heygen.com/reference/html-schema)
