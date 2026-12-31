# Cuts — match and hidden cuts: full recipes

Graphic, action and sound match cuts, cut on action, invisible cut and in-camera whip pan cut. Full recipes, component credits and sources for the takes summarised in cuts.md.

## Graphic Match Cut

<a id="graphic-match-cut"></a>Cut between two shots that share a shape, colour or position on screen, so the eye slides from one to the other.

Built on [Match Cut](https://github.com/heygen-com/hyperframes/tree/main/registry/components/match-cut) by HeyGen (HyperFrames), Apache-2.0. The write-up and recipes are varg's.

A round clock face becomes a round moon; a spinning wheel becomes a spinning record. The shape stays put, the world changes.

- **When:** Time jumps, before/after, product reveals, and linking two ideas without words.
- **Watch out:** If the shapes are not in the same place and size the match is lost; align them first.
- **Timing:** Hard cut, or 2–6 frames of crossfade for a softer match
- **Also called:** match cut, shape match, visual match, form cut
- **Card:** https://skills.varg.ai/skills/graphic-match-cut/

### FFmpeg

Align B to A (scale/position) and cut on the frame where the shapes coincide; a very short fade can soften it:
```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
"[1:v]scale=iw*1.08:-2,crop=1920:1080:x=40:y=10[b2];\
 [0:v]trim=0:3,setpts=PTS-STARTPTS[a2];[b2]trim=0:3,setpts=PTS-STARTPTS[b3];\
 [a2][b3]concat=n=2:v=1:a=0[v]" -map "[v]" out.mp4
```

### HyperFrames

Ready primitives: `npx hyperframes add match-cut` (a circle that hard-swaps scenes and matches the incoming circle), `text-match-cut`, `type-match-cut`, `morph-swap`.

### Remotion

Wrap B in a transform that lines its subject up with A's, then cut with `<Series>`; for a soft match use `fade()` with `linearTiming({durationInFrames: 4})`.

### CapCut

Align the shapes with Basic → Position/Scale (use the overlay track at reduced opacity as a guide), then cut. CapCut also publishes AI camera transitions for match cuts.

### Components

- Match Cut (hyperframes): `npx hyperframes add match-cut` · https://skills.varg.ai/component/hf.match-cut/
- Text Match Cut (hyperframes): `npx hyperframes add text-match-cut` · https://skills.varg.ai/component/hf.text-match-cut/
- Type Match Cut (hyperframes): `npx hyperframes add type-match-cut` · https://skills.varg.ai/component/hf.type-match-cut/
- Morph Swap (hyperframes): `npx hyperframes add morph-swap` · https://skills.varg.ai/component/hf.morph-swap/

Sources: [Wikipedia: match cut](https://en.wikipedia.org/wiki/Match_cut) · [CapCut: whip pan and match cut transitions](https://www.capcut.com/resource/ai-camera-transitions-whip-pan-match-cut) · [HyperFrames: compositions](https://hyperframes.heygen.com/concepts/compositions)

## Action Match Cut

<a id="action-match-cut"></a>A movement started in shot A finishes in shot B: a jump, a throw, a door swing carried across two angles.

Built on [Cut the Curve](https://github.com/heygen-com/hyperframes/tree/main/registry/components/cut-the-curve) by HeyGen (HyperFrames), Apache-2.0. The write-up and recipes are varg's.

The motion is continuous even though the angle or location changes, so the cut disappears into the action.

- **When:** Action, sports, dance and transformation edits (outfit changes, location jumps on a jump or spin).
- **Watch out:** If speed or direction differs between the two halves the jump becomes visible; match velocity, not just pose.
- **Timing:** Cut at peak velocity, usually 2–4 frames into the move
- **Also called:** match on action, movement match, kinetic match
- **Card:** https://skills.varg.ai/skills/action-match-cut/

### FFmpeg

Find the frame pair by eye (or with `ffmpeg -vf select` thumbnails), then trim both so the move continues:
```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
"[0:v]trim=end_frame=73,setpts=PTS-STARTPTS[a];[1:v]trim=start_frame=12,setpts=PTS-STARTPTS[b];\
 [a][b]concat=n=2:v=1:a=0[v]" -map "[v]" out.mp4
```

### HyperFrames

`npx hyperframes add cut-the-curve`: the outgoing subject accelerates (power4.in), swaps at peak speed, the incoming one continues on the same curve.

### Remotion

Same as a hard cut; tune `trimBefore` on B frame by frame in the Studio until the motion lines up.

### CapCut

Step frame by frame with the arrow keys, split both clips at the matching moment of the move, and butt them together.

### Components

- Cut the Curve (hyperframes): `npx hyperframes add cut-the-curve` · https://skills.varg.ai/component/hf.cut-the-curve/
- Match Cut (hyperframes): `npx hyperframes add match-cut` · https://skills.varg.ai/component/hf.match-cut/

Sources: [Wikipedia: match cut](https://en.wikipedia.org/wiki/Match_cut) · [Wikipedia: cutting on action](https://en.wikipedia.org/wiki/Cutting_on_action) · [FFmpeg filters: trim](https://ffmpeg.org/ffmpeg-filters.html#trim)

## Sound Match Cut

<a id="sound-match-cut"></a>Two different sounds that rhyme (a scream and a train whistle) bridge the cut and link the two scenes.

The sound of A morphs into a similar sound in B at the cut point; the picture change rides on the sound.

- **When:** Scene transitions with a twist, comedic links, trailers.
- **Watch out:** If the two sounds do not share pitch or rhythm the link reads as noise.
- **Timing:** Hard cut on the sound peak; 50–200 ms audio crossfade
- **Also called:** sound bridge match, audio match cut, sonic match
- **Card:** https://skills.varg.ai/skills/sound-match-cut/

### FFmpeg

Hard-cut picture; crossfade the two rhyming sounds over 0.15 s:
```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
"[0:v][1:v]concat=n=2:v=1:a=0[v];[0:a][1:a]acrossfade=d=0.15:c1=qsin:c2=qsin[a]" \
  -map "[v]" -map "[a]" out.mp4
```
Note: acrossfade overlaps the audio (o=1), so audio ends 0.15 s before video; pad with `apad` if needed.

### HyperFrames

Two `<audio>` clips overlapping by 0.15 s with `data-fade-out` / `data-fade-in`, picture cut on the same second.

### Remotion

Place the two sound effects as `<Audio>` in overlapping `<Sequence>`s around the cut frame; interpolate their volume over 4–6 frames.

### CapCut

Separate audio, drag the second sound under the cut and use Fade in/out on both audio clips.

Sources: [Wikipedia: match cut](https://en.wikipedia.org/wiki/Match_cut) · [FFmpeg filters: acrossfade](https://ffmpeg.org/ffmpeg-filters.html#acrossfade)

## Cut on Action

<a id="cut-on-action"></a>Change angle while the subject moves. The movement hides the cut and keeps continuity.

Built on [Cut the Curve](https://github.com/heygen-com/hyperframes/tree/main/registry/components/cut-the-curve) by HeyGen (HyperFrames), Apache-2.0. The write-up and recipes are varg's.

Wide to close-up as a hand reaches, a person sits or a head turns; viewers watch the motion, not the edit.

- **When:** Any coverage of the same action from two angles: interviews, cooking, product handling, sport.
- **Watch out:** Cutting before the movement starts or after it ends loses the cover; cut in the first third of the motion.
- **Timing:** Cut 2–4 frames after movement begins; overlap a frame or two of action
- **Also called:** cutting on action, continuity cut, movement cut
- **Card:** https://skills.varg.ai/skills/cut-on-action/

### FFmpeg

Same as a hard cut: pick the out-frame on A and in-frame on B inside the motion (`trim=end_frame=` / `trim=start_frame=`).

### HyperFrames

Two `<video>` clips with `data-media-start` chosen so the move continues; `data-start="a"` keeps them butted.

### Remotion

Use `<Series>`; preview at full speed, the cut must be judged in motion.

### CapCut

Split both angles at the motion point; multi-camera clips can also be lined up on stacked tracks and cut between.

### Components

- Cut the Curve (hyperframes): `npx hyperframes add cut-the-curve` · https://skills.varg.ai/component/hf.cut-the-curve/

Sources: [Wikipedia: cutting on action](https://en.wikipedia.org/wiki/Cutting_on_action) · [Walter Murch, In the Blink of an Eye (rule of six)](https://en.wikipedia.org/wiki/In_the_Blink_of_an_Eye_(Murch_book)) · [FFmpeg filters: trim](https://ffmpeg.org/ffmpeg-filters.html#trim)

## Invisible Cut

<a id="invisible-cut"></a>Hide a cut inside a frame that is fully covered (a passing object, a dark wall, a blur) to fake one continuous shot.

Built on [Whip Pan Cut](https://github.com/heygen-com/hyperframes/tree/main/registry/components/whip-pan-cut) by HeyGen (HyperFrames), Apache-2.0. The write-up and recipes are varg's.

The camera passes behind a pillar or into darkness; when it comes out we are somewhere else, with no visible edit.

- **When:** One-take illusions, travel and transformation reels, product reveals through an object.
- **Watch out:** If the cover does not fill the whole frame for at least one frame, the edge of the cut flashes.
- **Timing:** Cut on a fully covered frame; optionally a 2–4 frame crossfade inside the cover
- **Also called:** hidden cut, seamless cut, stitch cut, one-shot illusion, wipe-by
- **Card:** https://skills.varg.ai/skills/invisible-cut/

### FFmpeg

Cut on the fully covered frame and smooth it with a very short fade inside the cover (offset = A length - T):
```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
"[0:v]fps=30,settb=AVTB[a];[1:v]fps=30,settb=AVTB[b];\
 [a][b]xfade=transition=fade:duration=0.1:offset=3.9[v]" -map "[v]" out.mp4
```

### HyperFrames

Cover-and-cut overlays: `hw-scribble-transition` and `mk-clone-wall-transition` fill the frame, the host cuts beneath, then they clear. Camera versions: `whip-pan-cut`, `zoom-through-transition`.

### Remotion

Use `fade()` with `linearTiming({durationInFrames: 3})` placed exactly on the covered frames, or `TransitionSeries.Overlay` to drop a cover element over the cut without changing timing.

### CapCut

Cut on the dark/covered frame; add a short Mix (0.1–0.2 s) or a mask that follows the passing object if the cover is not perfect.

### Components

- Whip Pan Cut (hyperframes): `npx hyperframes add whip-pan-cut` · https://skills.varg.ai/component/hf.whip-pan-cut/
- Zoom Through Transition (hyperframes): `npx hyperframes add zoom-through-transition` · https://skills.varg.ai/component/hf.zoom-through-transition/
- Scribble Transition (hyperframes): `npx hyperframes add hw-scribble-transition` · https://skills.varg.ai/component/hf.hw-scribble-transition/
- Text Clone Wall Transition (hyperframes): `npx hyperframes add mk-clone-wall-transition` · https://skills.varg.ai/component/hf.mk-clone-wall-transition/
- Push Through (remocn): `npx shadcn@latest add @remocn/push-through` · https://skills.varg.ai/component/remocn.push-through/

Sources: [FFmpeg filters: xfade](https://ffmpeg.org/ffmpeg-filters.html#xfade) · [Remotion: <TransitionSeries>](https://www.remotion.dev/docs/transitions/transitionseries) · [HyperFrames: compositions](https://hyperframes.heygen.com/concepts/compositions)

## In-Camera Whip Pan Cut

<a id="in-camera-whip-cut"></a>End shot A and start shot B with real fast pans in the same direction, and cut inside the motion blur.

Built on [Whip Pan Cut](https://github.com/heygen-com/hyperframes/tree/main/registry/components/whip-pan-cut) by HeyGen (HyperFrames), Apache-2.0. The write-up and recipes are varg's.

The image streaks sideways into a blur and comes out of the same blur in a new place.

- **When:** Travel, energy reels, time jumps, "meanwhile" moments; shoot both whips at the same speed and direction.
- **Watch out:** Pans in opposite directions or at different speeds break the illusion.
- **Timing:** Cut in the 2–4 blurriest frames; whole whip 6–10 frames at 30 fps
- **Also called:** whip pan cut, swish pan, flash pan, whip transition (shot)
- **Card:** https://skills.varg.ai/skills/in-camera-whip-cut/

### FFmpeg

Cut on the blurriest frames; add synthetic horizontal blur around the cut to merge the two whips:
```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
"[0:v][1:v]concat=n=2:v=1:a=0,gblur=sigma=30:sigmaV=0:enable='between(t,3.9,4.1)'[v]" -map "[v]" out.mp4
```
(`sigmaV=0` blurs horizontally only; A is 4 s long here.)

### HyperFrames

`whip-pan-cut` primitive (matched velocity, capped directional motion blur) or the `whip-pan` shader block.

### Remotion

Hard cut in `<Series>`; for footage without real whips use remocn `whipPan()` as a presentation.

### CapCut

Cut both clips at the blurriest frames; add a Blur effect for 2–3 frames over the cut, or use a whip-style transition (see the Whip Swipe card).

### Components

- Whip Pan Cut (hyperframes): `npx hyperframes add whip-pan-cut` · https://skills.varg.ai/component/hf.whip-pan-cut/
- Whip Pan (hyperframes): `npx hyperframes add whip-pan` · https://skills.varg.ai/component/hf.whip-pan/
- Whip Pan (remocn): `npx shadcn@latest add @remocn/whip-pan` · https://skills.varg.ai/component/remocn.whip-pan/

Sources: [Wikipedia: whip pan](https://en.wikipedia.org/wiki/Whip_pan) · [FFmpeg filters: gblur](https://ffmpeg.org/ffmpeg-filters.html#gblur) · [remocn: Whip Pan](https://remocn.dev/docs/transitions/whip-pan)
