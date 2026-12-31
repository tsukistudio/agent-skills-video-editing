# Evidence per dimension (from 1,540 X posts read by agents)

⚑ = promo-style post: craft tip kept, claims not checked.
Each dimension: verdict, tips that held up, fails, vocabulary worth copying. Every tip, failure quote,
example, link and full vocabulary list is in the detail files at the end. Never paste a vague word without
a number or a named thing.

Recurring rules:

- **Name it or the model defaults.** No reference, palette, shot or font given means the default look arrives:
  centred text on a purple/blue gradient, everything fading in, a boring medium shot, Inter, flat even light,
  plastic skin ([@rexan_wong](https://x.com/rexan_wong/status/2103707054108299437),
  [@cloudxdev](https://x.com/cloudxdev/status/2002526815022190985)).
- **A reference beats an adjective.** Copy grade, type, pacing, transitions and motion from a real frame or
  clip (JSON extraction, style bible, Match Color), not invented words.
- **"Cinematic, realistic, 4K" directs nothing.** It describes a vibe, not a shot
  ([@beginnersblog1](https://x.com/beginnersblog1/status/2105685837812007258)). Replace it with lens mm,
  Kelvin, hex, % of frame, seconds, a named font or device.
- **Lock it, then repeat it identically.** Character sheet and actor look, outfit colours, light, time of day,
  grade and audio stay the same across clips; inconsistency makes AI ads look fake
  ([@brendanhaze](https://x.com/brendanhaze/status/2031092943000346814)).
- **Realism is deliberate imperfection.** Pores, asymmetry, off-centre framing, window light, phone grain.
  Perfect light, flawless skin, perfect symmetry get flagged as AI.
- **Prompt the medium, not just the scene.** Game look: game camera, flat exposure, deep focus, no grain.
  UGC: handheld, wide-angle, imperfect framing.

## Palette

**Verdict:** A real lever: hex-coded fields in code-made video, a post-grade step for photoreal AI, never a
prompt adjective. Small named palette with roles, one warm/cold contrast, grade copied from a reference.
Failure mode: model defaults (flat grey, purple gradients) or mood words instead of hex and a stated grade.

- Give exact hex for the big colour fields (sky, floor, canvas, gradient ends):
  `a vertical gradient #081d2c to #102348` ([@finnardley](https://x.com/finnardley/status/2114305886420086817)).
  For a backdrop, two hex values (centre and corners) make light falloff read as a studio floor:
  `#f9fbfb in the middle, #f2f3f6 in the corners`
  ([@twoclipping](https://x.com/twoclipping/status/2110329502676951367)).
- Tiny named palette with roles: `warm cream paper (#EBE7E1, fine noise grain), ink #1E1C1A, red #D7372C,
  grey #8A857E`. Brand colours derive from the logo (hex, usage roles); pair colour with Kelvin (`3200K`).
- Build on one warm versus cold contrast and name both sides: `a cold, rainy night against warm pockets of
  firelight and glowing windows` ([@zer0point_eth](https://x.com/zer0point_eth/status/2116832762912973220)).
- Grade photoreal AI for realism: drop contrast, push shadows up, slight fade, then grain. HDR-style in words:
  deep clean blacks, rich but controlled saturation, luminous specular highlights.
- Take the grade from a real reference photo (LLM-extracted colour-grading JSON pasted into the prompt), match
  shots to one reference frame (Match Color, color-matcher), and when restyling tell the model to
  `keep the same motion, color grading and camera quality`.
- Stylised: one ink colour (optional restrained second overprint) with white space, or limited vintage warm
  muted tones on ivory paper.
- Lock outfit colours in the subject line with muted, specific names (`faded charcoal-grey sleeveless crop
  top, loose high-waisted light-wash jeans, black canvas sneakers`) so they survive across shots.
- Never hand over a vague palette: ban the slop default explicitly, `NO purple/blue gradients on white
  backgrounds`.

**Fails:** Nano Banana Pro comes out grey and flat unless the grade is specified; AI pixel art drifts off-palette
(blurry, off-grid); generated product colour can look unnatural and need a manual edit; two-image match-ups
stay too dark until a Match Color pass; white text lands on light backgrounds.

**Vocabulary:** `hex per field`, `warm/cold contrast`, `color grading JSON`, `Match Color`, `drop contrast, push shadows up, slight fade`, `deep clean blacks`, `one accent color`, `3200K tungsten`, `chiaroscuro`

## Light

**Verdict:** The main realism lever. AI films look fake because nobody directed the light. Write it as physical
source, direction and colour temperature, identical across clips and reference sheets. Failure mode:
"cinematic lighting", evenly bright scenes, perfect clean light where the target needs imperfect, motivated
or flat light.

- Measurable specs, not adjectives: `85mm. Hard key upper left. 3200K tungsten. 4:1 fill ratio.`
  ([@starks_arq](https://x.com/starks_arq/status/2035367453711360340)). Start with one key light 30–60° to one
  side, slightly above eye level; put the camera toward the shadow side of the face for depth.
- Motivate every light: name the window, lamp, monitor or streetlight it comes from. Light the whole scene
  from one source family ("light everything from one sun") so every shot and extra shares it.
- Warm/cold contrast: cold ambient base, warm pockets from practicals, firelight or windows.
- UGC/influencer realism: `Natural window light only`, no "perfect lighting"
  ([@recap_david](https://x.com/recap_david/status/2021970126091039028) ⚑). Amateur night footage: name the
  harsh built-in phone flash, shaky handheld, grain, motion blur, auto-exposure flicker.
- Character reference sheets on a flat 18% gray background with shadowless light, so no lighting is baked
  into the identity and characters never get the plastic-y look.
- Named lighting types (`window light with bounce`), not "good lighting"; reverse-engineer lens, lighting
  and Kelvin from a reference frame first.
- Skin realism: `soft diffuse directional light, gentle rim light, authentic skin texture with visible pores
  and natural highlights`.

**Fails:** evenly bright footage reads artificial even at 4K; perfect clean light and flawless skin give away
AI influencers; unspecified lighting is a slot machine (random lighting, plastic skin, misspelled labels);
lit reference sheets bake in plastic sheen; mismatched clip lighting makes ads fake.

**Vocabulary:** `key light 30–60° to one side`, `hard key upper left`, `3200K tungsten`, `4:1 fill ratio`, `natural window light only`, `window light with bounce`, `gentle rim light`, `warm practicals`, `halation`, `flat exposure`

## Framing

**Verdict:** Core but under-specified. AI defaults to a medium shot unless you name shot size, angle, lens in
mm and aspect ratio; vibe words do not direct a shot. Failure mode: shot and lens left unstated, or polished
symmetric composition forced where a raw look was wanted.

- Name shot size and angle explicitly (establishing, full, medium, close-up, macro close-up, over-the-shoulder,
  high/low angle, profile, three-quarter, back view)
  ([@tetsuoai](https://x.com/tetsuoai/status/1997397799936139739)). Label the shot size at the start of each
  time block: `0-4s: [Medium Wide] …`.
- Write the prompt as a directed shot: `INTENT → SUBJECT + ACTION → FRAME → OPTICS → CAMERA → PERFORMANCE +
  PHYSICS → LIGHT + SPACE → CONTINUITY`.
- Numbers for lens, tilt and subject size: `85mm prime lens; low-angle, Dutch/canted perspective, tilted
  15-25°; logo occupies ~50% of vertical frame`. Portraits: `head from hair crown to chin occupying 50–60%
  of frame height, little headroom`. Portrait optics: `85mm, f/1.8 shallow depth of field, natural optical
  compression`.
- Front-load the non-negotiables (aspect ratio, medium, shot type, location, framing); pair aspect ratio with
  lens for phone video: `A photoreal selfie video, 3:4, 22 mm`. Reverse-engineer lens, light and placement
  from a reference frame (ShotDeck or your own still) and paste the numbers in.
- Too tight? Describe the subject as a "tiny silhouette" to push the camera back; legs cropped in landscape
  means a full-body or wider shot term.
- Coverage grid: `MCU/MS/OS/HA/LA/ThreeQ` = macro close-up, medium, over-the-shoulder, high/low angle,
  three-quarter.
- Raw UGC: wide-angle, deep focus, handheld, imperfect off-centre framing. Game look: rigid follow distance,
  snap turns, flat exposure — describe the camera like a game camera.
- Keep orbit/arc moves under 30° for product and hero shots. Exception: once strong anchor frames exist, let
  the video model choose framing and camera operation rather than over-specifying
  ([@CharlieDFilm](https://x.com/CharlieDFilm/status/2098929162735997071)).
- Storyboard annotations confuse the model unless colour-coded by type (body, camera, framing, light).

**Fails:** vague vibe prompt with no shot, lens or camera position; default medium shot every time; perfect
symmetry and evenly spaced grids flagged as AI; cinematic framing makes influencer clips look fake.

**Vocabulary:** `establishing shot`, `macro close-up`, `over-the-shoulder`, `three-quarter view`, `85mm prime`, `f/1.8`, `deep focus`, `Dutch/canted 15-25°`, `tiny silhouette`, `subject in right third`, `arc/orbit under 30°`

## Texture

**Verdict:** A main anti-slop lever. The plastic, too-clean look is the top tell of AI video; fix it with a
named capture device and era, specific skin flaws and grain. Flaws must be physical (pores, asymmetry,
fingerprints, halation, handheld flicker), and a cheap grain/compression pass in post is worth doing.
Failure mode: generic "photorealistic, 8k, cinematic", or grain added to mediums that should be clean.

- List specific skin flaws (visible pores, uneven texture, facial asymmetry, under-eye darkness, smile lines)
  plus `shot on iPhone` and `subtle phone-camera grain` instead of perfect skin. Fix face texture at the
  image stage (nose pores, eye capillaries, lip texture) before animating.
- Name a real capture device and its flaws, and say "not cinematic" for candid:
  `Amateur vertical iPhone video, 9:16, … phone's harsh built-in flash, shaky handheld, grainy, slight
  motion blur, auto-exposure flicker, candid real home video look, not cinematic`.
- Pick an era-specific consumer medium as the first style line: `Raw friend-recorded early-2000s consumer DV
  footage`, VHS, webcam, 35mm analog. For 35mm: flash glow and `blurred and slightly halated streetlights`.
  Keep a swipe file of camera-style prompts.
- In the prompt: `slight grain and motion of a professional TV camera broadcast`, or heavy film grain with
  handheld texture. Pair optics and directional light with named skin texture (85mm, f/1.8, subtle grain,
  rim light, visible pores).
- Post pass: add 2–3% film grain, a light room-tone bed, export 1080p, one compression round — kills the
  clean digital look in picture and voice alike ([@knoxtwts](https://x.com/knoxtwts/status/2028840621423644728)).
- Stylised worlds need tactile craft cues: `soft clay with fingerprints, lumpy edges, stop-motion at 12 fps`,
  fabric fibers, material wear, paper grain. Flat/paper looks: base hex plus noise grain, halftone dot size
  and grid.
- Negative list: `no plastic skin, no CGI glow, no symmetry artifacts, no doll face, no synthetic lighting`.
  But no film grain on a game or clean digital medium: `gameplay capture, flat exposure, deep focus, no film
  grain`.

**Fails:** clean generation looks digital until grain/noise; too-clean audio reads fake without room tone;
dark scenes band after platform compression; upscalers handle texture but fail where scene understanding
is needed; vague adjectives give oily plastic skin.

**Vocabulary:** `film grain 2-3%`, `35mm analog`, `visible pores`, `subtle phone-camera grain`, `halated streetlights`, `early-2000s consumer DV`, `old school VHS`, `auto-exposure flicker`, `halftone`, `gameplay capture, no film grain`

## Type

**Verdict:** A minor, code-side dimension here: almost no post discusses text rendered inside Seedance, Kling
or Veo. Text is built in code with named fonts and hex palettes, captions come from word-timed transcripts,
and a reference supplies the type. Failure mode: fonts left unspecified (Inter, centred fade-in text appears)
or a video model asked to draw readable text.

- Exact text (headlines, labels, UI, numbers) is built in code (HTML/Remotion/HyperFrames/GSAP) and overlaid
  on generated footage ([@twoclipping](https://x.com/twoclipping/status/2103273003555402193)).
- Name one specific font and a fixed palette (`one clean UI font (Geist)`), not "modern". Premium pairing:
  serif italic display with light sans body, both by exact name (`Instrument Serif (italic) — headings`).
  Ban the defaults: `NO generic fonts (Inter, Roboto, Arial, system-ui)`.
- Copy type, pacing and transitions from a reference; extract a style bible (mood, typography, pacing, why
  each animation exists), feed a written style guide every time, load real fonts (Fontsource, Google Fonts)
  and set the hierarchy per scene.
- Captions from audio with faster-whisper word timings, burned in with an editor layer — never prompted from
  the video model.
- Lock graphics to the world, not the screen; counting numbers without jitter.
- Text from an image model (posters, logos): short, quoted, on a model known for text rendering. Recreating a
  photo: tell the model to remove all text, captions, UI, timestamps and watermarks. Storyboards for video
  models: clean keyframes, not text-heavy boards.
- Exact spoken script in the prompt, audio locked, so lines are not invented.
- Strip AI-slop type defaults: purple gradients, gradient text, glows, emoji labels, all-caps labels with
  wide letter spacing.

**Fails:** no reference means centred text on a gradient, everything fading in; Inter and purple gradients
signal slop; screen-pinned graphics drift and counting numbers jiggle; text-heavy storyboard boards make a
poor video reference.

**Vocabulary:** `Geist`, `Instrument Serif (italic)`, `kinetic typography`, `type hierarchy`, `captions timed to every word`, `faster-whisper`, `Remotion`, `HyperFrames`, `style bible`, `short quoted text`

## Motion

**Verdict:** High leverage. Naming camera moves, giving a reference clip and writing timestamped physical beats
separates directed shots from generic output. Short clips cut in post, locked audio, camera behaviour spelled
out. Failure mode: vibe words ("cinematic", "smooth") instead of a named move, duration and ordered action,
and no motion reference.

- Attach 1–2 reference videos and match their pacing, transitions and cuts instead of describing motion in
  words. To copy motion from a real clip, supply the clip plus a character sheet: `keep the same movements,
  camera quality and audio`; a 2–3 s hook clip works.
- Name moves with film terms (push-in, pull-back, pan, tilt, tracking, orbit, crane, dolly zoom, FPV,
  handheld) and what each is for: where the shot begins and ends, where the camera is, what reacts.
- Timeline of timestamped beats, one camera setup and one action per beat (`0-4s: [Medium Wide] …`).
  Describe action as ordered physical beats (walks, reaches the centre, stops, faces camera, one slow drag,
  exhales).
- Handheld/UGC behaviour spelled out: handheld throughout, casual sway, shaky, slight motion blur,
  auto-exposure flicker. Game camera: rigid follow distance, snap turns.
- Product/object motion: one simple move with a duration, everything else locked (`slowly flips horizontally
  over 5 seconds`, background static, no extra effects).
- Short-form pace: a new image or motion about every 2 seconds; win the first 3 seconds. Generate short
  clips and do the cutting yourself in post.
- Code-made motion: one continuous take, shapes morphing instead of cutting, springs with a tiny overshoot.
- Secondary motion (cloth swing and settle, slight awkwardness, tiny-movement sound) reads physical.
- Lock dialogue audio and script separately and tell the model not to add movements, or it invents body
  motion to compensate. With strong plates and anchor frames, let the model operate camera and framing.

**Fails:** vibe prompts give no direction; one-prompt motion falls back to centred text, gradient, fade-ins;
model zooms too close without a size cue; fights come out turn-based and stiff; plain prompts are bland and
stock-looking; screen-pinned graphics slide; rerunning the same prompt fixes neither drifting faces nor
unnatural movement; "smoother, more premium" lands as slide flips.

**Vocabulary:** `push-in`, `pull-back`, `tracking shot`, `arc/orbit under 30°`, `dolly zoom`, `FPV`, `handheld throughout`, `casual sway`, `locked camera`, `match cuts`, `secondary motion`, `springs, tiny overshoot`

## Moodboards overall

**Verdict:** Character and light references decide cinematic versus fake: locked sheet on flat 18% gray, real
camera physics (85mm, f/1.8, grain), deliberate imperfection. Direct moodboard evidence here is thin (mostly
code-video, UGC funnels, tool lists); strongest claims name texture/light and subject lock, one voice for
sound. Failure mode: vague adjectives, perfect framing, no approved sheet, no named capture format.

- Character turnaround sheet first (front, side, back plus close-ups), clean gray background, consistent
  natural lighting, approved before spending on video: a bad character sheet just wastes tokens.
- Locked identity block (face, hair, outfit, accessories, proportions) written once, repeated in every scene
  prompt: `Keep face, hair, outfit, proportions, and accessories perfectly consistent.`
- One concrete capture format as the style anchor (early-2000s consumer DV, phone selfie video, documentary
  home video), whole prompt kept inside it, no polished or commercial elements. Anchor in camera physics, not
  adjectives: `85mm portrait lens, f/1.8 shallow depth of field, subtle film grain`.
- Commit to one named aesthetic direction and reject the defaults (Inter, purple gradient, generic hero).
  Encode style as a rule set (one ink colour, whitespace, halftone, grain, registration offset).
- Location plates (Midjourney, edited in Nano Banana) become anchor frames; the video model then handles
  framing/moves. Or `--sref` style codes as anchor, room and subject fixed.
- Sound on the board: generate the voice separately, lock the audio, direct dialogue with bodily actions
  between short lines (sniffles, pauses) to stop theatrical or monotone delivery.

**Fails:** prompt-only with no references is bland and stock-looking; defaults are the slop look; perfect
lighting, flawless skin and cinematic framing read fake in influencer realism; generic adjectives give a
greasy plastic fake-person feel; model zooms too close or crops legs without a framing cue; generated
dialogue sounds like a practice read-through.

**Vocabulary:** `18% gray background`, `shadowless light`, `character turnaround sheet`, `off-center imperfect framing`, `visible pores`, `85mm, f/1.8`, `documentary realism`, `--sref`, `one continuous camera, never a cut`

## Detail Files

- `references/dimensions-evidence-palette-light.md` — every palette and light tip, failure quote, example,
  link, metric and full vocabulary list. Open with `muse.read` when writing or checking a palette or light
  line.
- `references/dimensions-evidence-framing-texture.md` — every framing and texture tip, failure, example,
  link and full vocabulary list. Open with `muse.read` for shot/lens numbers, capture-medium wording, or the
  source behind a line.
- `references/dimensions-evidence-type-motion.md` — every type and motion tip, failure, example, link and
  full vocabulary list. Open with `muse.read` for font/caption routes, camera-move terms, or motion beats.
- `references/dimensions-evidence-overall.md` — every moodboards-overall tip, failure, example, link and
  full vocabulary list. Open with `muse.read` for character-sheet, identity-lock, style-anchor, sound.
