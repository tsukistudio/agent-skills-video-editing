# Evidence detail: provenance and our tests

Verbatim detail behind `evidence.md`, from the 2026-11-03 research passes. Each finding keeps its quote, source and link; X/GitHub metrics are fetch-time snapshots. **[engagement flagged, credits unverified]** means more saves than likes on a small following and credits that could not be verified — prefer a verified source for the same advice.

Every finding behind this skill: 482 new findings from 6 research passes on 2026-11-03 (film, trailer, ad and radio
craft from interviews and essays; verified experts on X; official model docs; GitHub skills, repos and READMEs),
plus the 160 earlier sound tips from an X sweep. Each quote was copied from the page or post and machine-checked
as a verbatim substring of the saved source. X metrics are from the API at fetch time.

X has hidden all likes since June 2024 and bookmarks are private, so what experts liked or saved could not be read;
their own posts and pages are the evidence. Accounts with more saves than likes on a small following and credits
we could not verify are marked **[engagement flagged, credits unverified]**; prefer the verified source for the same advice.

## Our tests, 2026-11-03

All runs on varg (MCP, OAuth). Total model spend about $0.60.

### 1. Voice line test (eleven_v4)

One emotional line, four versions, 2 premade voices (Jessica `cgSgspJ2msm6clMCkdW9`, Liam `TX3LPaxmHKxFdv7VOQHJ`),
2 takes each = 16 takes, 1-2 credits each. Measured with `audition.py score` (ffmpeg) and faster-whisper small.en
word timestamps.

| version | text | seconds | words/min | pause after "break it" | lead-in before first word | loudness |
|---|---|---|---|---|---|---|
| V0 bare | `I didn't mean to break it. I was only trying to fix the light before you got home. I'm sorry.` | 5.72 | 231 | 0.36 s | 0.00 s | -26.5 LUFS |
| V1 + punctuation | `...` after "it", `—` before "before" | 6.48 | 207 | 0.51 s | 0.00 s | -26.8 |
| V2 + bodily actions | `[exhales]`, `[sniffs]`, `[swallows]` between sentences | 8.66 | 194 | 0.92 s | 0.30 s | -29.8 |
| V3 + emotion tags | V2 + `[quietly, ashamed]`, `[voice breaking]` | 8.00 | 200 | 0.89 s | 0.39 s | -31.6 |

- Tags read aloud: 0 of 16 takes. Script words intact: 16 of 16 (whisper transcript).
- `[quietly, ashamed]` made the read 5.1 dB quieter than bare text; the bodily-action tags alone 3.3 dB.
- Varg result cache: an identical request (same text, voice, model) returns the same file at 0 credits once the
  first one has finished. A second take needs a changed request (a trailing space was enough). Requests sent at the
  same moment are not de-duplicated.
- Pitch range from librosa pyin was too noisy on breaths and sniffs to report.
- Files: `voice-test/` (takes, audition.json, transcripts.json, summary.json, audition.html, ab_*.mp4).

### 2. Music prompt test (eleven_music_v2_5, 20 s asked, instrumental)

Detailed prompt written from the ElevenLabs Music best-practices page (answer genre, mood, instruments, tempo, era;
narrate the arrangement with "start with just ... then bring in ..."; mark the silence):
"Minimal electronic launch score, 120 BPM, in D minor, ... Start with just a soft muted synth pulse and a ticking
closed hi-hat for four bars. Then bring in a warm sub bass and a rising filtered pad for two bars, building. Then half
a bar of complete silence. Then one big low impact ... End on a single held chord that rings out and fades."
3 takes ($0.05 each) + 1 vague take ("upbeat electronic track for a product launch").

| take | length | measured BPM | bass after four bars | half-bar silence + impact + kick section |
|---|---|---|---|---|
| detailed 1 | 29.0 s | 120.0 | yes (~8 s) | no (pulse, then a 13 s ring-out) |
| detailed 2 | 20.0 s | 120.05 | yes (~8 s) | no |
| detailed 3 | 20.0 s | 119.97 | no (full from the start) | no |
| vague | 20.0 s | 128.0 | — | — |

- Stated BPM held in 3 of 3 (within 0.05 BPM); the arrangement's entry order in 2 of 3; the planned stop and hit in
  0 of 3; the asked length in 2 of 3.
- librosa `beat_track` reported 117.45 BPM for the 120 BPM takes (its tempo bins); the average beat gap gives 120.0.
  The downbeat guess was half a bar off on a uniform pulse; the bass entry showed the real bar line.
- Conclusion used in the guide: ask the model for tempo, key, instruments and order; make stops, drops and the exact
  length in the edit (cut on a downbeat, room tone through the gap, impact on the next downbeat).

### 3. Sound effects (eleven_sound_effects_v3)

| prompt | asked | came back |
|---|---|---|
| "Single crisp click on a laptop trackpad, close-mic'd, dry, quiet room, one-shot" | 1 s | 1.0 s of near silence: true peak -54 dBFS. Unusable |
| "Loud, crisp computer mouse click, close-up, one-shot" | model picks | 0.48 s, peak -9.3 dBTP. Usable |
| "Fast airy whoosh that rises and swells into a hit, clean and modern, close, one-shot" | 2 s | 0.40 s silent lead-in, loudest point at 1.21 s |
| "Deep cinematic impact: a punchy low boom with a short sub-bass drop and a soft airy tail, one-shot" | 3 s | onset 0.00 s, 2.6 s of sound |
| "Quiet modern studio room tone, soft air conditioning hum, ..." loop | 10 s | -53.5 LUFS, needed +18 dB under the mix |

- Measure every generated effect: 1 of 4 one-shots was silent.
- A whoosh is placed by its peak (start = hit time - 1.21 s), an impact by its onset.

### 4. Launch soundtrack, designed vs. plain (20 s)

Same three voice lines (Brian `nPczCjzI2devNBz1zQrb`, eleven_v4). `sound.py mix` + `sound.py check`.

| check | designed (cues.json) | plain (cues_naive.json) |
|---|---|---|
| loudness | -14.2 LUFS ok | -14.0 ok |
| true peak | -1.5 dBTP ok | -1.5 ok |
| voice above music, 300 Hz-4 kHz, worst line | +15.9 dB ok | -6.6 dB (music louder than the voice) |
| sfx on their moments | 3/3 within 1 frame | no sfx |
| cuts on the beat | 4/4 | 1/4 (44-125 ms off) |
| no dead air | ok (room tone through the stop) | 1.2 s of digital silence at the end |
| mono safe | 3.3 dB | 3.4 dB |

Designed = detailed music bed 2 cut at the 12.0 s bar line, 1 s stop with room tone, whoosh peak + impact at 13.0 s,
bed re-enters at 13.0, music ducked 8 dB under lines (voice band 100%, lows 35%, highs 65%; 4 frames down, 24 up),
cuts on bar lines. Plain = vague bed at full level, no ducking,
no effects, cuts where they fell.

Previews (waveform + spectrogram + playhead, voice lines blue, effects red, cuts white):
- designed: https://s3.varg.ai/files/194b94d0-58ff-4e8b-91de-4f1959d04013/file_111e6016cdb8.mp4
- plain: https://s3.varg.ai/files/194b94d0-58ff-4e8b-91de-4f1959d04013/file_1bac44684a40.mp4
- voice versions, Jessica: https://s3.varg.ai/files/194b94d0-58ff-4e8b-91de-4f1959d04013/file_076fee44a6b5.mp4
- voice versions, Liam: https://s3.varg.ai/files/194b94d0-58ff-4e8b-91de-4f1959d04013/file_34d7208c4b58.mp4
