# Cuts — basic joins: full recipes

Hard cut, jump cut, punch-in, J/L-cuts, smash cut, cutaway, cross-cutting and B-roll overlay. Full FFmpeg, HyperFrames, Remotion and CapCut recipes (plus MoviePy for the hard cut), component credits and sources for the takes summarised in cuts.md.

## Hard Cut

<a id="hard-cut"></a>One shot ends, the next begins on the very next frame. The default join: invisible when the content flows.

Frame N is shot A, frame N+1 is shot B. No overlap, no effect.

- **When:** Most joins in any edit. Use it whenever the change of shot is motivated by story, speech or rhythm.
- **Watch out:** Two near-identical framings of the same subject cut together read as a mistake (a jump cut) unless you mean it.
- **Timing:** 0 frames
- **Also called:** straight cut, cut, butt cut
- **Card:** https://skills.varg.ai/skills/hard-cut/

### FFmpeg

Re-encode with the concat filter (any sources) or losslessly with the concat demuxer (identical codecs).
```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
"[0:v]trim=2:5,setpts=PTS-STARTPTS[v0];[0:a]atrim=2:5,asetpts=PTS-STARTPTS[a0];\
 [1:v]trim=0:3,setpts=PTS-STARTPTS[v1];[1:a]atrim=0:3,asetpts=PTS-STARTPTS[a1];\
 [v0][a0][v1][a1]concat=n=2:v=1:a=1[v][a]" -map "[v]" -map "[a]" out.mp4
```

### HyperFrames

```html
<video id="a" src="a.mp4" data-start="0" data-duration="3" data-media-start="2" data-track-index="0" data-has-audio="true"></video>
<video id="b" src="b.mp4" data-start="a" data-duration="3" data-track-index="0" data-has-audio="true"></video>
```
`data-start="a"` means "start when clip a ends".

### Remotion

```tsx
import {Series} from 'remotion';
import {Video} from '@remotion/media';

<Series>
  <Series.Sequence durationInFrames={90}><Video src={staticFile('a.mp4')} trimBefore={60} /></Series.Sequence>
  <Series.Sequence durationInFrames={90}><Video src={staticFile('b.mp4')} /></Series.Sequence>
</Series>
```
`trimBefore` replaced `startFrom` in v4.0.319.

### CapCut

Put the playhead on the cut point and Split (Ctrl/Cmd+B on desktop, Split in the bottom toolbar on mobile), delete the unwanted part; clips on the main track snap together.

### MoviePy

```python
from moviepy import VideoFileClip, concatenate_videoclips
a = VideoFileClip('a.mp4').subclipped(2, 5)
b = VideoFileClip('b.mp4').subclipped(0, 3)
concatenate_videoclips([a, b]).write_videofile('out.mp4')
```

Sources: [FFmpeg filters: concat](https://ffmpeg.org/ffmpeg-filters.html#concat-filter) · [FFmpeg formats: concat demuxer](https://ffmpeg.org/ffmpeg-formats.html#concat) · [Remotion: <Series>](https://www.remotion.dev/docs/series) · [HyperFrames: data attributes](https://hyperframes.heygen.com/concepts/data-attributes) · [CapCut Help: transitions](https://www.capcut.com/help/transitions-in-capcut)

## Jump Cut

<a id="jump-cut"></a>Cut out a stretch inside one continuous shot, so the subject visibly jumps. Removes pauses, adds pace.

Same camera, same framing; the subject pops to a new position or expression and time skips forward.

- **When:** Talking heads, vlogs, tutorials and shorts where dead air or filler words must go and speed matters more than polish.
- **Watch out:** Tiny jumps (a few pixels of head movement) look like glitches; either jump far enough or hide the cut with a punch-in or B-roll.
- **Timing:** Cut on the gap: leave 2–4 frames of silence before the next word
- **Also called:** jumpcut, talking-head trim, pause removal
- **Card:** https://skills.varg.ai/skills/jump-cut/

### FFmpeg

Keep segments [0–3.2 s] and [4.1–8 s] of one take (times from silencedetect or a transcript):
```bash
ffmpeg -i take.mp4 -af silencedetect=noise=-35dB:d=0.4 -f null - 2>&1 | grep silence_
ffmpeg -i take.mp4 -filter_complex \
"[0:v]split[s1][s2];[0:a]asplit[t1][t2];\
 [s1]trim=0:3.2,setpts=PTS-STARTPTS[v1];[t1]atrim=0:3.2,asetpts=PTS-STARTPTS[a1];\
 [s2]trim=4.1:8,setpts=PTS-STARTPTS[v2];[t2]atrim=4.1:8,asetpts=PTS-STARTPTS[a2];\
 [v1][a1][v2][a2]concat=n=2:v=1:a=1[v][a]" -map "[v]" -map "[a]" out.mp4
```

### HyperFrames

Same source, two clips, independent `data-media-start`:
```html
<video id="p1" src="take.mp4" data-start="0" data-duration="3.2" data-media-start="0" data-track-index="0" data-has-audio="true"></video>
<video id="p2" src="take.mp4" data-start="p1" data-duration="3.9" data-media-start="4.1" data-track-index="0" data-has-audio="true"></video>
```

### Remotion

Two `<Series.Sequence>` of the same file with different `trimBefore` values (in frames).
```tsx
<Series>
  <Series.Sequence durationInFrames={96}><Video src={take} /></Series.Sequence>
  <Series.Sequence durationInFrames={117}><Video src={take} trimBefore={123} /></Series.Sequence>
</Series>
```

### CapCut

Split around each pause and delete it; on desktop the transcript-based editing tools can mark pauses and filler words for removal (names vary by version).

Sources: [Wikipedia: jump cut](https://en.wikipedia.org/wiki/Jump_cut) · [FFmpeg filters: trim](https://ffmpeg.org/ffmpeg-filters.html#trim) · [HyperFrames: HTML schema](https://hyperframes.heygen.com/reference/html-schema) · [Remotion: <OffthreadVideo> (trimBefore)](https://www.remotion.dev/docs/offthreadvideo)

## Jump-Zoom Punch-In

<a id="jump-zoom-punch-in"></a>Hide a jump cut by scaling the next segment 110–130%. Reads as a second camera angle in talking heads.

Built on [Camera Punch-In](https://github.com/heygen-com/hyperframes/tree/main/registry/components/yt-camera-move) by HeyGen (HyperFrames), Apache-2.0. The write-up and recipes are varg's.

After the cut the same shot is suddenly tighter (or wider), so the jump feels like a deliberate camera change.

- **When:** Every 2–3 jump cuts in a talking head, on emphasis words, punchlines or a change of point.
- **Watch out:** Punching past ~130% on 1080p footage shows softness; alternate in and out rather than zooming tighter every time.
- **Timing:** Instant (0 frames) or a 3–6 frame ease into the new scale
- **Also called:** punch-in, zoom cut, digital zoom cut, punch in on a jump cut
- **Card:** https://skills.varg.ai/skills/jump-zoom-punch-in/

### FFmpeg

Static 125% punch-in on the second segment (crop keeps the centre, scale restores the size):
```bash
ffmpeg -i take.mp4 -filter_complex \
"[0:v]split[p][q];\
 [p]trim=0:2.5,setpts=PTS-STARTPTS[w];\
 [q]trim=2.5,setpts=PTS-STARTPTS,crop=iw/1.25:ih/1.25,scale=1920:1080,setsar=1[t];\
 [w][t]concat=n=2:v=1:a=0[v]" -map "[v]" -map 0:a out.mp4
```
`crop` evaluates w/h only once, so for an animated push use `scale=w='...t...':h=-2:eval=frame,crop=1920:1080` or `zoompan=...:d=1`.

### HyperFrames

Tween the inner wrapper, never the timed clip:
```js
tl.set("#seg2 .inner", { scale: 1.25 }, 2.5);           // instant punch
// or eased: tl.fromTo("#seg2 .inner", {scale:1.1}, {scale:1.25, duration:0.15, ease:"power2.out"}, 2.5);
```

### Remotion

```tsx
<Series.Sequence durationInFrames={75}>
  <AbsoluteFill style={{transform: 'scale(1.25)'}}><Video src={take} trimBefore={75} /></AbsoluteFill>
</Series.Sequence>
```
`pushCut()` from `@remotion/transitions/push-cut` (v4.0.500+) is a ready hard cut with a short punch-in and a 2-frame flash.

### CapCut

Select the segment after the split → Basic → Scale (e.g. 125%), or add Position/Scale keyframes for an eased push.

### Components

- Camera Punch-In (hyperframes): `npx hyperframes add yt-camera-move` · https://skills.varg.ai/component/hf.yt-camera-move/
- Push In (hyperframes): `npx hyperframes add push-in` · https://skills.varg.ai/component/hf.push-in/
- Lens Zoom (remocn): `npx shadcn@latest add @remocn/lens-zoom` · https://skills.varg.ai/component/remocn.lens-zoom/
- Drift (remocn): `npx shadcn@latest add @remocn/drift` · https://skills.varg.ai/component/remocn.drift/

Sources: [FFmpeg filters: crop](https://ffmpeg.org/ffmpeg-filters.html#crop) · [FFmpeg filters: zoompan](https://ffmpeg.org/ffmpeg-filters.html#zoompan) · [Remotion: pushCut](https://www.remotion.dev/docs/transitions/presentations/push-cut) · [HyperFrames: HTML schema](https://hyperframes.heygen.com/reference/html-schema)

## J-Cut

<a id="j-cut"></a>Shot B's sound starts before its picture. The ear arrives first and pulls the viewer into the next scene.

We still see A while B's voice or ambience fades in; then the picture cuts to B. On a timeline the audio forms a J.

- **When:** Scene changes, interview answers (hear the reply, then see the speaker), and pulling into a location by its sound.
- **Watch out:** A lead longer than 1–2 s without a visual cue confuses who is speaking.
- **Timing:** Audio leads by 0.3–2 s; short fade-in on B's audio
- **Also called:** J cut, audio lead, sound advance, split edit
- **Card:** https://skills.varg.ai/skills/j-cut/

### FFmpeg

Video cuts at 4 s; B's audio starts 1 s earlier. B's picture uses source 1–4 s, its audio source 0–4 s placed at 3 s:
```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
"[0:v]trim=0:4,setpts=PTS-STARTPTS[va];[1:v]trim=1:4,setpts=PTS-STARTPTS[vb];\
 [va][vb]concat=n=2:v=1:a=0[v];\
 [0:a]atrim=0:4,asetpts=PTS-STARTPTS,afade=t=out:st=3.4:d=0.6[aa];\
 [1:a]atrim=0:4,asetpts=PTS-STARTPTS,afade=t=in:d=0.3,adelay=3000:all=1[ab];\
 [aa][ab]amix=inputs=2:normalize=0:duration=longest[a]" -map "[v]" -map "[a]" out.mp4
```
`normalize=0` stops amix from halving the level.

### HyperFrames

Mute B's video and add its sound as an `<audio>` clip that starts earlier, with the matching source offset:
```html
<video id="b" src="b.mp4" data-start="4" data-duration="3" data-media-start="1" muted data-track-index="0"></video>
<audio id="b-snd" src="b.mp4" data-start="3" data-duration="4" data-media-start="0" data-fade-in="0.3" data-track-index="2"></audio>
```

### Remotion

Picture and sound in separate sequences: B's `<Audio>` starts 30 frames before B's picture.
```tsx
<Sequence durationInFrames={120}><Video src={a} /></Sequence>
<Sequence from={120}><Video src={b} trimBefore={30} muted /></Sequence>
<Sequence from={90}><Audio src={b} /></Sequence>
```

### CapCut

Right-click the clip → Separate audio (mobile: Extract audio), then drag B's audio clip left under the end of A and add a fade-in.

Sources: [Wikipedia: J cut / L cut](https://en.wikipedia.org/wiki/J_cut) · [FFmpeg filters: adelay](https://ffmpeg.org/ffmpeg-filters.html#adelay) · [FFmpeg filters: amix](https://ffmpeg.org/ffmpeg-filters.html#amix) · [HyperFrames: HTML schema](https://hyperframes.heygen.com/reference/html-schema)

## L-Cut

<a id="l-cut"></a>Shot A's sound keeps playing after the picture cuts to B. Carries a line or a mood across the edit.

Picture changes to B (a reaction, B-roll, the next place) while A's voice or music continues underneath. On a timeline the audio forms an L.

- **When:** Reactions during dialogue, narration over B-roll, letting a moment breathe as you leave a scene.
- **Watch out:** Carrying speech too long over unrelated images makes the speaker feel disembodied.
- **Timing:** Audio tail 0.5–2 s past the cut; fade the tail out
- **Also called:** L cut, audio overlap, sound carry-over, split edit
- **Card:** https://skills.varg.ai/skills/l-cut/

### FFmpeg

Picture cuts at 3 s; A's audio runs to 4 s; B's audio joins at 4 s in sync (source 1 s):
```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
"[0:v]trim=0:3,setpts=PTS-STARTPTS[va];[1:v]trim=0:3,setpts=PTS-STARTPTS[vb];\
 [va][vb]concat=n=2:v=1:a=0[v];\
 [0:a]atrim=0:4,asetpts=PTS-STARTPTS,afade=t=out:st=3.4:d=0.6[aa];\
 [1:a]atrim=1:3,asetpts=PTS-STARTPTS,afade=t=in:d=0.3,adelay=4000:all=1[ab];\
 [aa][ab]amix=inputs=2:normalize=0:duration=longest[a]" -map "[v]" -map "[a]" out.mp4
```

### HyperFrames

Keep A's sound as its own `<audio>` clip longer than A's muted picture; use `data-fade-out` for the tail:
```html
<video id="a" src="a.mp4" data-start="0" data-duration="3" muted data-track-index="0"></video>
<audio id="a-snd" src="a.mp4" data-start="0" data-duration="4" data-fade-out="0.6" data-track-index="2"></audio>
<video id="b" src="b.mp4" data-start="3" data-duration="3" data-track-index="1" data-has-audio="true"></video>
```

### Remotion

```tsx
<Sequence durationInFrames={90}><Video src={a} muted /></Sequence>
<Sequence durationInFrames={120}><Audio src={a} /></Sequence>  {/* audio runs 30 frames longer */}
<Sequence from={90}><Video src={b} /></Sequence>
```
Use `useCurrentFrame()` + `interpolate()` for the tail fade (the volume callback is no longer recommended).

### CapCut

Separate audio from clip A, trim A's video shorter, then extend A's audio clip under B and fade it out.

Sources: [Wikipedia: J cut / L cut](https://en.wikipedia.org/wiki/J_cut) · [FFmpeg filters: adelay](https://ffmpeg.org/ffmpeg-filters.html#adelay) · [FFmpeg filters: amix](https://ffmpeg.org/ffmpeg-filters.html#amix) · [Remotion: <OffthreadVideo> (trimBefore)](https://www.remotion.dev/docs/offthreadvideo) · [HyperFrames: HTML schema](https://hyperframes.heygen.com/reference/html-schema)

## Smash Cut

<a id="smash-cut"></a>An abrupt cut from one extreme to its opposite (calm to chaos, loud to silent) at the most surprising moment.

Mid-sentence or mid-scream the picture and the sound slam into something completely different.

- **When:** Comedy beats, horror, waking from a dream, hooks that reverse expectation.
- **Watch out:** Cushioning it with a transition or a fade kills the shock.
- **Timing:** 0 frames; cut sound and picture on the same frame
- **Also called:** shock cut, hard contrast cut
- **Card:** https://skills.varg.ai/skills/smash-cut/

### FFmpeg

Cut both streams on the same frame, no fades; drop audio of B in hard (no afade):
```bash
ffmpeg -i calm.mp4 -i loud.mp4 -filter_complex \
"[0:v]trim=0:4.5,setpts=PTS-STARTPTS[v0];[0:a]atrim=0:4.5,asetpts=PTS-STARTPTS[a0];\
 [v0][a0][1:v][1:a]concat=n=2:v=1:a=1[v][a]" -map "[v]" -map "[a]" out.mp4
```

### HyperFrames

Two clips butted with `data-start="a"`, no `data-fade-in` on B.

### Remotion

`<Series>` with no transition; make sure B's audio starts at full volume on its first frame.

### CapCut

Split mid-action and butt the next clip; leave Transitions empty and no audio fade.

Sources: [Wikipedia: smash cut](https://en.wikipedia.org/wiki/Smash_cut) · [FFmpeg filters: concat](https://ffmpeg.org/ffmpeg-filters.html#concat-filter)

## Cutaway / Insert

<a id="cutaway-insert"></a>Briefly leave the main shot for a detail or related shot, then come back. Shows what is talked about and hides edits.

Main speaker, then 1–3 s of the object, screen or place mentioned, then back to the speaker.

- **When:** Explainers, interviews, product demos, and to cover a cut in the main shot.
- **Watch out:** Inserts unrelated to what is being said feel like filler.
- **Timing:** 1–3 s per insert
- **Also called:** insert shot, cutaway, cut-in, detail shot
- **Card:** https://skills.varg.ai/skills/cutaway-insert/

### FFmpeg

Overlay the insert on top of the continuous main shot between 3 and 5 s (main audio continues):
```bash
ffmpeg -i main.mp4 -i insert.mp4 -filter_complex \
"[1:v]trim=0:2,setpts=PTS-STARTPTS+3/TB,scale=1920:1080[ins];\
 [0:v][ins]overlay=eof_action=pass[v]" -map "[v]" -map 0:a out.mp4
```

### HyperFrames

Put the insert on a higher z-index over the main clip:
```html
<video id="ins" class="clip" src="insert.mp4" data-start="3" data-duration="2" muted data-track-index="1" style="z-index:2"></video>
```

### Remotion

```tsx
<AbsoluteFill><Video src={main} /></AbsoluteFill>
<Sequence from={90} durationInFrames={60}><Video src={insert} muted /></Sequence>
```

### CapCut

Drag the insert onto the track above the main track (Overlay on mobile), stretch it to full frame, mute it.

Sources: [Wikipedia: cutaway](https://en.wikipedia.org/wiki/Cutaway_(filmmaking)) · [FFmpeg filters: overlay](https://ffmpeg.org/ffmpeg-filters.html#overlay) · [HyperFrames: data attributes](https://hyperframes.heygen.com/concepts/data-attributes)

## Cross-Cutting

<a id="cross-cutting"></a>Alternate between two or more scenes happening at the same time, building tension or comparison.

A, B, A, B… with shots getting shorter as the two lines converge.

- **When:** Chases, countdowns, before/after stories, two people preparing for the same moment.
- **Watch out:** Alternating without escalation (same lengths throughout) flattens the tension.
- **Timing:** Shorten each pair: e.g. 3 s, 2 s, 1.2 s, 0.8 s
- **Also called:** parallel editing, intercutting, parallel action
- **Card:** https://skills.varg.ai/skills/cross-cutting/

### FFmpeg

Generate segments from two sources with shrinking lengths, then concat:
```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
"[0:v]split=2[a1][a2];[1:v]split=2[b1][b2];\
 [a1]trim=0:3,setpts=PTS-STARTPTS[s1];[b1]trim=0:2,setpts=PTS-STARTPTS[s2];\
 [a2]trim=3:4.2,setpts=PTS-STARTPTS[s3];[b2]trim=2:2.8,setpts=PTS-STARTPTS[s4];\
 [s1][s2][s3][s4]concat=n=4:v=1:a=0[v]" -map "[v]" out.mp4
```

### HyperFrames

Alternate `<video>` clips with relative starts (`data-start="s1"`, `data-start="s2"` …) and source offsets that keep each storyline moving forward.

### Remotion

Build the list of `{src, trimBefore, frames}` in code and map it to `<Series.Sequence>`; shrink `frames` each round.

### CapCut

Lay storyline A on the main track, cut it into pieces and drop pieces of B between them.

Sources: [Wikipedia: cross-cutting](https://en.wikipedia.org/wiki/Cross-cutting) · [FFmpeg filters: trim](https://ffmpeg.org/ffmpeg-filters.html#trim)

## B-Roll Overlay Cut

<a id="b-roll-overlay"></a>Keep the A-roll voice running and lay B-roll pictures over it; edits in the A-roll disappear under the cover.

We hear the speaker continuously while seeing what they describe, returning to their face for key lines.

- **When:** Interviews, explainers, UGC ads, documentaries; whenever the speaker's face is not the information.
- **Watch out:** Covering emotional or key lines; let the face carry those.
- **Timing:** B-roll shots 1.5–4 s; enter and leave on phrase boundaries
- **Also called:** B-roll, cover footage, overlay cut, A-roll/B-roll
- **Card:** https://skills.varg.ai/skills/b-roll-overlay/

### FFmpeg

Overlay B-roll from 1.5 s for 2 s; A-roll audio continues:
```bash
ffmpeg -i aroll.mp4 -i broll.mp4 -filter_complex \
"[1:v]trim=0:2,setpts=PTS-STARTPTS+1.5/TB,scale=1920:1080,setsar=1[b];\
 [0:v][b]overlay=eof_action=pass[v]" -map "[v]" -map 0:a -c:a copy out.mp4
```
`setpts=...+1.5/TB` shifts the B-roll to start at 1.5 s; `eof_action=pass` returns to A-roll after it ends.

### HyperFrames

B-roll `<video muted>` clip on a higher track/z-index over the A-roll clip; A-roll keeps `data-has-audio="true"`.

### Remotion

```tsx
<AbsoluteFill><Video src={aroll} /></AbsoluteFill>
<Sequence from={45} durationInFrames={60}><Video src={broll} muted /></Sequence>
```

### CapCut

Drag B-roll onto the overlay track above the A-roll (mobile: Overlay → Add overlay), resize to full frame, mute it.

Sources: [Wikipedia: B-roll](https://en.wikipedia.org/wiki/B-roll) · [FFmpeg filters: overlay](https://ffmpeg.org/ffmpeg-filters.html#overlay) · [HyperFrames: data attributes](https://hyperframes.heygen.com/concepts/data-attributes)
