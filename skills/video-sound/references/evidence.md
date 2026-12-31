# Evidence

482 findings from 6 research passes on 2026-11-03 (film/trailer/ad/radio craft; verified experts on X; official
model docs; GitHub), 160 earlier X tips, and our own tests that day, distilled. Verbatim quotes, sources and links
are in the detail files at the end.

Official docs and measured studies outrank practitioner posts. **[engagement flagged, credits unverified]** sources
lose to a verified source for the same advice. Detail metrics are fetch-time snapshots.

## Our tests, 2026-11-03 (varg, about $0.60)

- **Voice tags work and stay unspoken.** One emotional line on eleven_v4, 2 voices, 16 takes: tags read aloud in
  0/16, script words intact in 16/16. Punctuation slowed it (231 to 207 wpm; pause after "break it" 0.36 to 0.51 s);
  bodily tags (`[exhales]`, `[sniffs]`, `[swallows]`) stretched it further (194 wpm, 0.92 s pause) and cost 3.3 dB;
  adding `[quietly, ashamed]` cost 5.1 dB vs bare text. Budget time and level for tags.
- **Music models hold tempo, not structure.** eleven_music_v2_5 at a stated 120 BPM, 3 takes: BPM held 3/3 (within
  0.05), entry order 2/3, planned half-bar silence + impact 0/3, asked 20 s length 2/3. Ask the model for tempo, key,
  instruments and order; make stops, drops and exact length in the edit (cut on a downbeat, room tone through the
  gap, impact on the next downbeat). librosa `beat_track` said 117.45 BPM (its tempo bins); average beat gap gave
  120.0, and its downbeat guess was half a bar off — the bass entry showed the real bar line.
- **Measure every generated effect.** 1 of 4 SFX v3 one-shots was near silence (-54 dBFS peak, unusable); a room-tone
  loop came back at -53.5 LUFS needing +18 dB. Place a whoosh by its peak (0.40 s silent lead-in, loudest at 1.21 s),
  an impact by its onset.
- **Designed beats plain.** Same 20 s launch lines: voice over music at 300 Hz-4 kHz was +15.9 dB designed vs
  -6.6 dB plain; cuts on beat 4/4 vs 1/4; room tone through the stop vs 1.2 s digital silence. Both were about
  -14 LUFS / -1.5 dBTP, so loudness alone doesn't tell you the mix works. Designed recipe: bed cut at a bar line, 1 s
  stop with room tone, whoosh peak + impact on the reveal, music ducked 8 dB under lines (voice band most, lows
  least; 4 frames down, 24 up).
- **Varg cache:** identical requests return the same file at 0 credits; change the request for a second take.

## Voice

- **Direct, don't label.** Name role, listener and precise adjectives; "conversational" is too vague — give a
  concrete situation. Pick the voice that makes you feel the emotion; better no voice than poor voice. Cut narration
  first; wall-to-wall dialogue with grunts in every gap leaves no room for sound.
- **A clean voice in no space sounds fake.** Dead-booth replacement dialogue sounds lifeless; place the voice in a
  real acoustic (room tone, handling noise, breaths, or ElevenLabs `audio_effects` at generation). Never drop
  dialogue to dead silence; keep room tone under pauses and handles past the last word. Reduce loud breaths, don't
  delete them all.
- **One voice across clips is the hard part.** Reliable routes: re-dub every episode with the same TTS voice and
  delete the model's voices; clone from one clean model line (loop to about 10 s, or prompt a 15 s "studio
  recording" to train on); voice-changer drifting clips to one target; reuse exact character reference images (Veo 3,
  Seedance 2.5) and same project folder + voice description (Veo 3.1). Seedance sources disagree: Kavan Cardoza's
  method wraps a clean, dry voice print as black-screen video (3-5 s per character in the 15 s cap; model adds room
  reverb from the prompt), PJ Ace later advised an ElevenLabs v4 profile uploaded as mp3. MiniMax/Hailuo H3 follows
  a recorded dialogue reference closely; Seedance 2.0 did not. Lock narrator voice/model/pace for a series; stop
  rather than silently substitute.
- **Performing beats prompting:** speech-to-speech/voice-changer keeps cadence and laughs, adds range. Pro AI
  productions hire voice actors (ideally performance capture); actor/vid2vid lip-sync re-timing is slow and poor.
- **Eleven v4/v3:** square-bracket tags (laughs, whispers, sighs, emotion; experimental SFX/accent/singing tags test
  per voice). Tags must clearly describe the voice or v4 reads them as a sound cue; no visual/music tags; place tags
  beside the words they modify. Punctuation steers (ellipses pause, CAPS emphasis); no SSML breaks on v4/v3 — use
  `[pause]`, ellipsis, line break; `[drawn out]`/`[rushed]`, `[shouts]`/CAPS. Overlap: dash-cut line one,
  `[jumping in]` line two. Only Stability + Similarity on v4 (Clone Strength for PVCs, start 0%); stability
  0.30-0.50 emotional/wobbly, 0.60-0.85 steady/monotone. Narrative cues steer but are read aloud — cut in post. IPA
  in slashes for names; spell out numbers/symbols/URLs/abbreviations. Text to Dialogue: up to 10 voices, requests
  at or under 2,000 characters, several takes. Separate takes: pass previous/next text or up to 3 request IDs each
  way. A v4 voice can differ from its v3 version; clones lose native accent in another language by default — test
  before committing a recurring character.
- **Other engines differ; test tags on yours.** Gemini 3.8: style in `speech_metadata.style`, momentary sounds inline
  in angle brackets; long persona blocks drift — build persona in Voice design, split turns on emotion shifts.
  Google Cloud Gemini-TTS speaks emotion tags aloud. Fish tags affect everything after them; pair reaction +
  emotion. Hume instructions under about 100 characters. Dia: alternating `[S1]`/`[S2]`, 5-20 s generations, seed
  unreliable. Expressive is not natural; open-weight TTS drifts over 10+ minutes.
- **Design and cloning.** Prompt: language/dialect, gender, age, quality, persona, emotion, timbre/pacing; "thick"
  not "strong" for accent, no FX words. 3 candidates per preview charge; guidance low with long prompts (20-40%).
  Design explores; consistency wants a Professional Clone. A clone copies its source (ums, pauses, noise, pace):
  clean it, -23 to -18 dB RMS, -3 dB peak; fast/flat takes mean fix the reference, don't stretch below 0.9x. No
  child voices in ElevenLabs' library.
- **Consent:** only clone with right and consent — ElevenLabs Professional clones are your own verified voice only;
  Gemini needs a 10-30 s clip plus consent recording; Fish Drama 3/Sesame CSM licences ban unconsented mimicking.
  References: 5-15 s, quiet room, natural energy, consent on file. YouTube: own-voice cloning needs no AI label;
  making someone seem to say what they didn't, or AI music, does.
- **Judging takes:** WER/WavLM/UTMOS reject bad takes; ears pick the winner. Native dialogue can contain gibberish.

## Dialogue

- **Give lines room.** 20 lines in 30 s makes the model rush; split exchanges across generations so characters
  react. 4 s holds one/two short exchanges, 8 s a few more; long speeches lose sync. Short simple lines with
  intentional pauses; two clipped lines across a cut beat one long line; in a 15 s storyboard each 2-3 s shot gets
  at most one 3-6 word line.
- **Prompt behaviour, not emotion** ("afraid" gets the cliché). Fixed voice block per character (age, exact accent
  and what it is NOT, timbre, delivery now), line marked separately with an explicit DELIVERY note, accent always
  stated or the model defaults to American (a real reference does the heavy lifting). Timecoded slices with
  `Dialogue:`, parenthetical delivery, breaths/ambience work.
- **Write for the ear:** plain words, one idea per sentence, contractions, rounded numbers, one-breath sentences.
  Double dash = cut off, ellipsis = trails away. Screen a radio cut before picture.
- **Per model** (detail): Veo quotes speech after speaker, `SFX:`/`Ambient noise:` labels, timestamped segments,
  extends only a voice present in the last second; Sora 2 dialogue in a separate block; Kling unique labels, action
  before line, voice description, linking words ("Immediately,"), 10 s/two speakers max, don't re-describe a bound
  voice; Seedance quote line, playing notes, name room sound + "no score". Lip-sync input: front-facing, evenly lit,
  unobstructed, stable, one face, 480p min (1080p recommended), clean single-speaker audio near video length; long
  jobs chunk 30-40 s. Prompt speaking if lip-syncing later.
- **ACX spec:** -23 to -18 dB RMS, peaks under -3 dB, noise under -60 dB, 1-5 s room tone head/tail.

## Effects

- **Generate clean, design in post.** Prompt diegetic/natural sound only with music explicitly off (audio rule up
  front, ordered sound-design line at the end, ban generic whoosh/zoom), add your own music/atmos to glue clips.
  Native signatures get replaced (Seedance echo, Veo 3.1 sound); library SFX + few native sounds + stem-edited music
  is common. Seedance 2.5 cannot output silence. Models bleed unprompted music; muting kills dialogue, so keep the
  take and regenerate effects/ambience around speech where possible.
- **Restraint:** design is choosing what deserves attention. Measured on 8 pro launch films: few effects, one clear
  gesture each, about 13-17 dB over music; no measurable hit on every cut (chance level) — dense music covers cuts,
  accents on reveal/logo/key UI. That contradicts whoosh-on-every-transition tables. Big hits about once per 7-10 s
  in narrated shorts; one riser per film; riser, 0.1-0.5 s silence, impact once or twice.
- **Timing:** place by measured peak/onset, not file start. Whoosh peak within about 150 ms of cut, energy
  straddling it; impacts/clicks start 30-200 ms before cut, body within about 80 ms; accents lead picture by about
  45 ms or trail 75 ms max (median +8) — move picture to beat, not sound off cause. Fine point disputed: OpenMontage
  starts whoosh 10-20 ms before visual, HyperFrames peaks one frame after picture. Two frames off waveform can look
  more in sync; tap and nudge.
- **Measured recipes:** UI sounds about 0.5 s; typing = noise ticks 3-12 kHz, about 11 keys/s, mostly silent;
  appearing elements thump 80-150 Hz 25-40 ms after cut; UI sounds out of 300 Hz-1 kHz, objects mono, textures wide;
  pops under 200 ms/-15 to -12 dB, clicks under 100 ms/-20 to -15 dB, impacts -12 to -6 dB; repeat from 4+ takes,
  +-1-2 dB, at most +-0.5 semitone; one material family per film; record 10 s room tone.
- **Generating:** ElevenLabs SFX prompt action/setting/atmosphere/performance; repetition counts often ignored
  (repeat one hit yourself); set v3 explicitly; 0.5-30 s; `prompt_influence` 0.3 default, raise for literal UI.
  Frame-exact sequences: generate separately, place yourself. MMAudio: 8 s windows, centre crop, known failures.

## Music

- **Dose it:** wall-to-wall music dictates feeling; subtle moods over obvious ones; silence after a fade spotlights
  what follows; indifferent music can beat sad music. Beds feel incomplete, no vocals, avoid voice range; check
  lyrics; keep an instrumental version.
- **Prompt every slot or get the average.** Eleven Music: genre, mood, instruments, tempo, era; BPM/key as numbers;
  narrate arrangement ("start with just... then bring in..."), mark silences; loops state bars/BPM/key + bans.
  Composition plans to 30 chunks (`duration_ms`, styles; first chunk sets genre; `[section]` `(sung)` `{cue}`).
  Never name band/artist/song (error + terms ban). Video-to-music scores a cut to 600 s, separate stems. Lyria order:
  genre, mood, instruments, tempo, vocal style/language, lyrics; timed segments + intensity; `negative_prompt` keeps
  beds even; test 30 s Clip, render Pro. Suno pre-v6 retired Sept 2026 (re-test tag tricks); Exclude field; lyrics
  field as timeline; tempo can drift — track whole file. ACE-Step metadata BPM/key outside caption, 6-10 syllables
  per line, caption/tags agree. Beds: sparse, repetitive, "background music", strip with stems.
- **Cutting/spotting:** whole bars downbeat to downbeat; back-time real ending, don't fade; Remix about +-5 s,
  instrumentals. Trailers: intro/build/massive unresolved end, line then punctuating hit, section change after each
  information lands. Spot hits first — they decide tempo; few catches; sudden silence is the strongest hit. Locked
  song: shots end on beat. Dialogue timing: cut performances, generate music to fit.
- **Rights:** Eleven Music self-serve commercial except film/TV/radio/studio games (Enterprise); licensed-catalog
  claim is vendor's. Suno rights only for songs downloaded on a paid plan (Pro 20/month, Premier 60, no rollover),
  survive cancelling; free = Suno-owned non-commercial; 100% AI music not US-copyrightable. Udio downloads disabled
  (UMG deal). Lyria SynthID-watermarked, similar output may go to others. Stable Audio 3.0 self-hosted free under
  $1M revenue, you own outputs. Mureka paid API = commercial. Brand TikTok: Commercial Music Library. Keep a cue
  sheet per video.

## Mix

- **Carve, don't just lower.** Duck about 4 frames down at line start, 20-30 back up; low-pass/spectral-carve voice
  bands so bed stays present (flat duck fights at 1-3 kHz). Working levels differ by context: our test ducked 8 dB;
  bed about -18 dB under narration; music 18-20 dB under dialogue; WCAG background 20 dB under speech; try 4 dB
  lower than feels right (BBC). Check voice-over-music 300 Hz-4 kHz (about +9 to +16 dB measured). Dip only the
  fighting stem. Tiny fades every clip, about 4-frame crossfades. Don't over-clean dialogue (soft consonants);
  4-6 dB sentence declination is normal, level only 12 dB+ unevenness.
- **EQ by symptom:** rumble HP 80 Hz; boomy -4 dB 200 Hz; muffled -3 dB 250 Hz; unclear +2.5 dB 3 kHz or duck; harsh
  -3 dB 3.2 kHz; limiter last. AI TTS: HP 80-100 Hz, cut about 500 Hz, +2-3 dB 2-5 kHz, gentle 6-8 kHz cut, 3:1 comp,
  limiter -1.5 dBTP; cut 2-4 kHz on bed.
- **Loudness by destination** (true peak at/below -1 dBTP unless stated; encoding adds peaks): web/social convention
  -14 LUFS (TikTok/Instagram publish none); YouTube turns loud down to about -14, never quiet up, mobile Stable
  volume squeezes dynamics; Spotify -14 (TP under -2 if louder; quiet lifts only to headroom); Apple about -16; AES
  speech/mixed -18, music -16; EU broadcast -23; US TV about -24; Netflix -27 dialogue-gated (-24 whole-program under
  15% dialogue), peaks under -2. -14 is not a film/TV spec. Effects-only nearer -18. 6/7 pro launch films clip after
  AAC — don't copy peaks. Check TV/phone/earbuds/one mono speaker.
- **ffmpeg traps:** loudnorm defaults -24/LRA 7/TP -2, upsamples 192 kHz — explicit targets, two passes (measure JSON,
  feed measured + offset, `linear=true`), resample 48 kHz; linear silently reverts if LRA/TP conditions fail. `amix`
  normalizes by default — `normalize=0` + weights. `sidechaincompress` defaults need speech settings; `asplit` voice.
  `afade` before `adelay`; `adelay` per channel. Measure `ebur128 peak=true`, `silencedetect`.

## Film craft, trailers, ads, branding

- **Layers/focus:** max five layers per five seconds across kinds; same-kind blurs past about 2.5 — clear the rest
  for two talkers. Pull music for a key line unnoticed. Dialogue centre, music/ambience wide. Choose point-of-view
  ears; pre-lap next scene's sound; sync footsteps for 1-2 characters only. Separate effects by frequency/time/space.
- **Silence/subtraction:** full silence a few times per film, entered gradually; background drop signals danger;
  pull backgrounds down before shocks; hits startle after brief silence; withhold expected sound at the peak,
  release later. Remove obvious sounds, add one slightly at odds. Backgrounds can be the score. Otherworldly from
  real recordings altered, not synths first; animal sweeteners carry metaphor; map off-screen sounds at real
  distances (lose bass/top, gain reflections), quiet duplicate at walls, sound about 0.5 s before reaction. Spotting
  sessions are the sound bible; six weeks' redesign raised a preview score eight points.
- **Trailers/ads/branding:** rhythm from film's diegetic sounds; drums from effects/stems; effect before picture,
  repeat next bar with it; custom braams from film sounds. Ads: pick shine moments, finish hero cut first, derive
  60/30/7 s. Grade sound like picture. Sonic logos very short, several sweetened sounds, test by evoked words;
  throwaway first note clears prior sound; timbre can beat melody for recognition. Owned sonic cues beat borrowed
  music (2,000-ad meta-analysis).

## Code, tools, licences

- **Agents can't hear; measure:** earshot-style description/sync/score, spectrograms vs references, human blind test.
  Model critics get satisfied, not listeners — synthesized sounds out-score real ones on them. Dispute: HyperFrames
  forbids code-synthesized tones/music (deliver silent instead); earshot/Cinetic synthesize with measurement; a
  popular prompt says licensed only. Code UI sounds can beat stock MP3s via Tone.Offline; live Tone.js needs a click.
- **Timing:** forced alignment for timestamps (whisperX gives numbers no timing; MFA phone-accurate). librosa beats
  not downbeats, 120 BPM prior — pass known `bpm=`; MP3 to WAV first. Beat This! beats+downbeats. Demucs
  `--two-stems=vocals`, `--clip-mode clamp`. Remotion: one TTS file/scene, voice drives length.
- **Licences:** only CC0/CC BY fetched sounds (never NC/SA/ND), credit CC BY; check each Freesound file; Pixabay not
  redistributable standalone; Sonniss bans AI training/SFX redistribution. Weight licences, not code: F5-TTS MIT
  code/CC-BY-NC weights (same trap AudioCraft, MMAudio, Higgs v3, madmom). Chatterbox MIT + watermark; IndexTTS2/Fish
  custom; VibeVoice-TTS pulled, not for commercial.
- **Defaults:** one written mix protocol; loudness gate every render (VO about -16, render -14/-1); approve
  hardest-section sample before batch. Films over 15 s get bed + action sounds unless silence/muted. Audit cheap
  tells: synth beeps, machine-gunned sample, whoosh every cut, boom every logo, random-pitch typing, audible loop,
  mid-note ending. Logo: stop on bar line, 0.2-0.7 s near-silence, one soft element, 0.5-2.5 s tail.
- **Workflow/views:** sound at storyboard, composer in pre-production, early ideas to picture editor. Sound-on stats
  are platform-commissioned (88% essential; 2.4x attention; about 80% Reels sound-on) vs 92% muted on mobile (2019) —
  design for sound, work silent, caption. Tip-bank core: narration/timestamps drive cuts, lock reference audio,
  verify dialogue word-for-word.

## Deadlines

OpenAI `tts-1`/`tts-1-hd`/`gpt-4o-mini-tts` shut down 2027-01-06 (marin/cedar until then; disclose AI voice).
ElevenLabs SFX v2 removed 2027-03-01 — set v3 now. Veo 3.1 Preview (Gemini API) shut down 2026-10-22; Gemini Omni
Flash can't add dialogue to uploaded talking video or take audio references. Suno pre-v6 retired Sept 2026.
Model-specific findings need re-testing after version changes.

## Detail Files

Open with `muse.read` when a claim above needs its quote, source or full table. All findings verbatim.

- `references/evidence-tests.md` — provenance, test tables, prompts, preview links.
- `references/evidence-voice-craft.md` — voice craft, consistency, engine direction (1-79).
- `references/evidence-voice-design.md` — voice design, cloning, consent, judging (80-107).
- `references/evidence-dialogue.md` — dialogue (38). `references/evidence-effects.md` — effects (63).
- `references/evidence-music-prompting.md` — music choice/prompting (1-53).
- `references/evidence-music-cutting.md` — spotting, cutting, trailers, rights (54-90).
- `references/evidence-mix.md` — mix (40). `references/evidence-film.md` — film craft, trailers/ads/branding (45).
- `references/evidence-code-tools.md` — code tools, measurement, defaults (1-66).
- `references/evidence-code-models.md` — open models, licences, workflow, views (67-90 + 9).
- `references/evidence-tip-bank-voice.md` — X tips, voice/dialogue (1-61), weakest provenance.
- `references/evidence-tip-bank-sound.md` — X tips, music/effects/mix (62-160), weakest provenance.
