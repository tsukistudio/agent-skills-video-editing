# Cuts — FFmpeg joins and Remotion overlay: full recipes

FFmpeg concat demuxer (lossless), concat filter (re-encode), audio crossfades and J/L in FFmpeg, and Remotion overlay on a cut. Full recipes, component credits and sources for the takes summarised in cuts.md.

## FFmpeg Concat Demuxer (Lossless)

<a id="ffmpeg-concat-demuxer"></a>Join files that share codec, resolution, fps and audio format without re-encoding, from a text list.

Plain hard cuts; output quality identical to the inputs.

- **When:** Joining segments rendered by the same pipeline (same encoder settings), chunked renders, camera files from one device.
- **Watch out:** Mixed sources: different codecs, sizes, fps or audio sample rates give glitches, wrong durations or no audio.
- **Timing:** Hard cuts only; inpoint/outpoint snap to packets
- **Also called:** concat demuxer, -f concat, ffconcat, lossless join, stream copy join
- **Card:** https://skills.varg.ai/skills/ffmpeg-concat-demuxer/

### FFmpeg

```bash
cat > list.txt <<'EOF'
ffconcat version 1.0
file 'part1.mp4'
file 'part2.mp4'
inpoint 1.0
outpoint 3.0
EOF
ffmpeg -f concat -safe 0 -i list.txt -c copy out.mp4
```
`inpoint`/`outpoint` work best with intra-frame codecs; with H.264 the first packets before the in-point leak in (a 2 s outpoint test gave 2.09 s). For frame-accurate trims, re-encode with the concat filter. `-safe 0` allows absolute/odd paths.

Sources: [FFmpeg formats: concat demuxer](https://ffmpeg.org/ffmpeg-formats.html#concat)

## FFmpeg Concat Filter (Re-encode)

<a id="ffmpeg-concat-filter"></a>Join any sources frame-accurately by decoding, normalizing and re-encoding them in one filter graph.

Plain hard cuts at exact frames, from mixed cameras, phones and AI generations.

- **When:** Mixed resolutions, fps or codecs; whenever trims must be frame-accurate.
- **Watch out:** Forgetting to normalize: concat needs matching size, SAR and pixel format per stream, and the same stream count per segment.
- **Timing:** Hard cuts
- **Also called:** concat filter, filter_complex concat, re-encode join
- **Card:** https://skills.varg.ai/skills/ffmpeg-concat-filter/

### FFmpeg

Three segments with video + audio each, normalized to 1080×1920 at 30 fps:
```bash
ffmpeg -i a.mp4 -i b.mp4 -i c.mp4 -filter_complex \
"[0:v]scale=1080:1920:force_original_aspect_ratio=decrease,pad=1080:1920:-1:-1,setsar=1,fps=30[v0];[0:a]aresample=48000[a0];\
 [1:v]scale=1080:1920:force_original_aspect_ratio=decrease,pad=1080:1920:-1:-1,setsar=1,fps=30[v1];[1:a]aresample=48000[a1];\
 [2:v]scale=1080:1920:force_original_aspect_ratio=decrease,pad=1080:1920:-1:-1,setsar=1,fps=30[v2];[2:a]aresample=48000[a2];\
 [v0][a0][v1][a1][v2][a2]concat=n=3:v=1:a=1[v][a]" -map "[v]" -map "[a]" -c:v libx264 -crf 18 -c:a aac out.mp4
```
Input order is segment by segment: v,a of segment 1, then v,a of segment 2. A clip without audio needs a silent stream (`anullsrc` + `atrim`) so every segment has the same streams.

Sources: [FFmpeg filters: concat](https://ffmpeg.org/ffmpeg-filters.html#concat-filter) · [FFmpeg filters: trim](https://ffmpeg.org/ffmpeg-filters.html#trim)

## Audio Crossfades, J and L in FFmpeg

<a id="ffmpeg-audio-crossfade-jl"></a>Crossfade audio with acrossfade, or build J/L-cuts by delaying one track with adelay and mixing with amix.

Sound changes smoothly or leads/trails the picture cut.

- **When:** Every join with dialogue or music; J/L-cuts for interviews and scene changes.
- **Watch out:** amix's default normalization halves levels per input; set `normalize=0` and control gain yourself.
- **Timing:** Crossfade 0.05–1 s; J/L lead or tail 0.3–2 s
- **Also called:** acrossfade, afade, adelay amix, audio split edit, audio overlap
- **Card:** https://skills.varg.ai/skills/ffmpeg-audio-crossfade-jl/

### FFmpeg

Crossfade (overlap by d, curves from afade: tri, qsin, hsin, esin, log, exp…):
```bash
[0:a][1:a]acrossfade=d=0.5:c1=tri:c2=tri[a]
```
J-cut (B's audio 1 s before B's picture, cut at 4 s):
```bash
[0:a]atrim=0:4,asetpts=PTS-STARTPTS,afade=t=out:st=3.4:d=0.6[aa];
[1:a]atrim=0:4,asetpts=PTS-STARTPTS,afade=t=in:d=0.3,adelay=3000:all=1[ab];
[aa][ab]amix=inputs=2:normalize=0:duration=longest[a]
```
`adelay` takes milliseconds per channel (`1500|500`), `S` suffix for samples, `s` for seconds; `all=1` applies one delay to all channels.

Sources: [FFmpeg filters: acrossfade](https://ffmpeg.org/ffmpeg-filters.html#acrossfade) · [FFmpeg filters: adelay](https://ffmpeg.org/ffmpeg-filters.html#adelay) · [FFmpeg filters: amix](https://ffmpeg.org/ffmpeg-filters.html#amix)

## Remotion Overlay on a Cut

<a id="remotion-overlay-cut"></a>Keep a hard cut but draw something over it (flash, light leak, SFX graphic) without shortening the video.

Built on [Light Leak](https://remocn.dev/r/light-leak.json) by Kapish Dima (remocn), MIT. The write-up and recipes are varg's.

A hard cut hidden under a short overlay centred on the cut point.

- **When:** Light leaks, flashes, whoosh graphics and stickers on cuts where the timing must not change.
- **Watch out:** Putting an overlay next to a transition or another overlay (not allowed).
- **Timing:** Overlay 8–30 frames, centred on the cut; shift with offset
- **Also called:** TransitionSeries.Overlay, cut overlay, light leak overlay, flash on cut
- **Card:** https://skills.varg.ai/skills/remotion-overlay-cut/

### Remotion

Requires v4.0.415+:
```tsx
import {TransitionSeries} from '@remotion/transitions';
import {lightLeak} from '@remotion/effects/light-leak';
import {Solid, interpolate, useCurrentFrame} from 'remotion';

const Leak = () => {
  const f = useCurrentFrame();
  return <Solid width={1920} height={1080} effects={[lightLeak({seed: 3, progress: interpolate(f, [0, 30], [0, 1], {extrapolateRight: 'clamp'})})]} />;
};

<TransitionSeries>
  <TransitionSeries.Sequence durationInFrames={90}><A /></TransitionSeries.Sequence>
  <TransitionSeries.Overlay durationInFrames={30}><Leak /></TransitionSeries.Overlay>
  <TransitionSeries.Sequence durationInFrames={90}><B /></TransitionSeries.Sequence>
</TransitionSeries>
// total stays 180 frames
```
`offset` (default 0) moves the overlay earlier (negative) or later. `lightLeak()` uses WebGL2.

### Components

- Light Leak (remocn): `npx shadcn@latest add @remocn/light-leak` · https://skills.varg.ai/component/remocn.light-leak/
- Editorial Flash Overlay (hyperframes): `npx hyperframes add editorial-flash-overlay` · https://skills.varg.ai/component/hf.editorial-flash-overlay/

Sources: [Remotion: <TransitionSeries>](https://www.remotion.dev/docs/transitions/transitionseries) · [Remotion: lightLeak() effect](https://www.remotion.dev/docs/effects/light-leak)
