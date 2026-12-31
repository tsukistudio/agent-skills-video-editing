# Transitions

Joining two shots: CapCut-style zooms, whips, glitches, masks, FFmpeg xfade, Remotion, HyperFrames (HF), GL shaders. 60 takes. Previews: https://skills.varg.ai/browse/skills/transitions/

Index: look, use, mistake, timing, build name. Full code, CapCut steps, installs, credits and sources are in the detail files at the end.

Shared mechanics: `xfade` inputs must match size, fps, SAR, format, timebase — normalise `fps=30,scale=1920:1080,setsar=1,settb=AVTB,format=yuv420p` (`fps` alone leaves timebase mismatch); `offset = duration(A) - T`, sound `acrossfade=d=T`; `custom` progress `P` runs 1→0. HF shaders: `HyperShader.init({bgColor, scenes, transitions:[{time, shader, duration}]})` (`@hyperframes/shader-transitions`); each `.scene` background-color must equal `bgColor`; omit `shader` for CSS crossfade. HF CSS: overlap, tween both inner wrappers at T, never the timed clip. Remotion `<TransitionSeries>` overlaps neighbours (total = A + B − transition); no adjacent transitions/overlays, none longer than a neighbour, default `slide()`; shaders render `--gl=angle` (`--gl=swangle` no GPU), Studio needs Chrome `chrome://flags/#canvas-draw-element`. CapCut: desktop drag tile onto cut, set Duration ("Apply to all"); mobile tap white square between clips, pick, slider, ✓. GL names: editly/@gl-transitions/remotion 0.1.0 use 1.x (`cube`, `crosswarp`), 2.0 PascalCase (`Cube`, `CrossWarp`).

## Fades and light

**Mix (Cross Dissolve)** — A fades out, B in. Time passing, calm, slideshows; busy shots muddy. 0.4–1.0 s. xfade `fade` (`dissolve`=dithered); HF `cross-warp-morph`/CSS; Remotion `fade()`; CapCut Mix. https://skills.varg.ai/skills/mix-dissolve/

**Dip to Black** — A to black, B rises out. Chapters, endings, titles; every shot feels like ending. 0.5–1.2 s, hold black 2–6f. xfade `fadeblack`; HF CSS dip/`fade-through`; Remotion `fade({shouldFadeOutExitingScene:true})` over black; CapCut Black Fade. https://skills.varg.ai/skills/black-fade/

**White Flash** — blows to white on cut. Beat drops, memories, hype. Long holds tire; no strobing. 0.2–0.4 s, peak on beat. xfade `fadewhite` or `eq=brightness`; HF `flash-through-white`; Remotion `pushCut({flashColor,flashFrames})`; CapCut White Flash. https://skills.varg.ai/skills/white-flash/

**Blur Through** — defocus, swap at peak, sharpen. Calm/premium, clashing colours; too short = focus mistake. 0.5–1.0 s. xfade `fade`+`gblur` or `hblur`; HF `transitions-blur`/`rack-focus`; Remotion `linearBlur()`; CapCut Blur. https://skills.varg.ai/skills/blur-transition/

**Light Leak** — warm wash blows out at cut. Memories, travel, weddings, film look; not cold/tech. 0.7–1.2 s. Screen-blend leak clip over crossfade; HF `light-leak`; Remotion `lightLeak()` Overlay; CapCut Light Leaks. https://skills.varg.ai/skills/light-leak/

**Film Burn** — glowing holes eat A. Vintage, music video, archive; clashes with clean UI. 0.5–1.0 s. Screen-blend overlay or GL `FilmBurn` via editly; HF `ridged-burn`; Remotion `filmBurn()`; CapCut Film Burn. https://skills.varg.ai/skills/film-burn/

**Light Sweep** — bright band crosses, change at peak. Product, luxury, beauty, logos; keep soft/matched. 0.5–0.8 s. Soft band screen-blended over fade; HF `transitions-light`; Remotion gradient Overlay; CapCut Light Sweep II. https://skills.varg.ai/skills/light-sweep/

**Fade Through Gray** — drain to B&W, blend gray, colour returns. Flashbacks; invisible if desaturated already. 0.8–1.2 s. xfade `fadegrays`; HF `saturate` tweens. https://skills.varg.ai/skills/xfade-fade-grays/

**Fast and Slow Fades** — `fadefast` commits early, `fadeslow` lingers. Linear dissolve too mushy. FFmpeg 7+ only. 0.5–1 s. Remotion eased `fade()`. https://skills.varg.ai/skills/xfade-fade-fast-slow/

## Camera moves

**Pull In (Zoom In)** — rush into A blurred, land in B settling 150%→100%. Hooks, travel/fashion, on beat; not slow pieces/every cut. 0.3–0.5 s. Two-sided scale+`gblur` or xfade `zoomin`; HF `cinematic-zoom`; Remotion `zoomInOut()`; CapCut Pull in. https://skills.varg.ai/skills/pull-in-zoom/

**Pull Out (Zoom Out)** — jerk back from A, B settles 140%→100%. Reveals, endings; low-res B soft. 0.3–0.5 s. A to 60% over blurred self; HF `parallax-unzoom`; Remotion custom; CapCut Pull Out. https://skills.varg.ai/skills/pull-out-zoom/

**Zoom Blur** — radial streaks peak at cut. Promos, gaming, sport; distorts faces. 0.4–0.7 s. GL `CrossZoom` or `zoomin`+`gblur`; HF `cinematic-zoom`; Remotion `crossZoom()`; CapCut Radial Blur. https://skills.varg.ai/skills/zoom-blur/

**Whip Swipe** — synthetic whip pan, B snaps in. Travel, product, whoosh; keep direction, ≤0.4 s. 0.2–0.35 s. xfade `slideleft`+horizontal `gblur`; HF `whip-pan`/`whip-pan-cut`; Remotion `whipPan()`; CapCut Swipe Left. https://skills.varg.ai/skills/whip-swipe/

**Spin** — rotate 90–360° blurred, B unwinds upright. Party, music, playful; long spins nauseate. 0.3–0.8 s. `rotate`+`gblur`, scale 1.5; HF rotation tweens; Remotion custom/GL `Revolve`; CapCut Rotate CW II. https://skills.varg.ai/skills/spin-rotate/

**Camera Shake** — violent jolt on cut. Drops, punches, gaming; not calm content. 0.2–0.8 s, peak first 3–4f. `crop` sin/cos decay; HF `camera-shake`; Remotion `noise2D` decay; CapCut Shake 3. https://skills.varg.ai/skills/camera-shake/

**Zoom Into Next** — A scales up, fades to B; no blur (blurred: Pull In). Quick push. 0.3–0.5 s. xfade `zoomin`; HF `zoom-through-transition`; CapCut Zoom in. https://skills.varg.ai/skills/xfade-zoom-in/

## Glitch and distortion

**Glitch** — slices tear, channels split, noise. Tech, gaming, cyber; not corporate, <20f. 0.2–0.5 s. Cut+`rgbashift`+`noise`, or xfade `pixelize`; HF `glitch`; Remotion `glitchCut()`; CapCut Glitch. https://skills.varg.ai/skills/glitch-transition/

**Chromatic Split** — RGB channels apart, snap back; lighter glitch. Fashion, music, tech; hurts text. 0.2–0.5 s. Stacked `rgbashift`; HF `chromatic-split`; Remotion tinted screen copies; CapCut RGB Glitch. https://skills.varg.ai/skills/chromatic-split/

**Pixelate** — pixels grow, swap, sharpen. Gaming, retro, censorship; not serious brand. 0.4–0.8 s. xfade `pixelize`; HF `grid-pixelate-wipe`; Remotion GL `pixelize`; CapCut Mosaic. https://skills.varg.ai/skills/pixelate-mosaic/

**Swirl Vortex** — centre spiral unwinds as B. Dreams, magic, kids; avoid centre faces. 0.5–1.8 s. Editly+GL `Swirl`; HF `swirl-vortex`; Remotion GL `Swirl`; CapCut Whirlpool. https://skills.varg.ai/skills/swirl-vortex/

**Squeeze and Stretch** — rubbery squash, B springs out. Playful, meme, UI; comic on people. 0.4–1.2 s. xfade `squeezev/h`; HF `rubber-band-bumper`; Remotion custom `scaleX`; CapCut Squeeze. https://skills.varg.ai/skills/squeeze-stretch/

**Ripple and Wave** — water distortion, swap inside. Dream, memory, summer; avoid text/faces. 0.5–2.0 s. Editly+GL `WaterDrop`, or xfade `hlwind`; HF `ripple-waves`; Remotion `ripple()`; CapCut Wave. https://skills.varg.ai/skills/ripple-wave/

**Pixel Dissolve** — B speckles in; dithered, lo-fi Mix. Retro/games; <720p looks like compression. 0.5–0.8 s. xfade `dissolve`; HF `ordered-dither-pass`. https://skills.varg.ai/skills/xfade-pixel-dissolve/

**Wind Wipe** — streaky edge blows A off. Travel, action; tears text. 0.5–0.8 s. xfade `hlwind|hrwind|vuwind|vdwind`; HF GL `Wind`. https://skills.varg.ai/skills/xfade-wind/

## Wipes and slides

**Slide / Push** — panels push/cover/reveal one direction. Lists, steps, demos; one "forward" direction. 0.3–0.5 s. xfade `slide*/cover*/reveal*`; HF `transitions-push`; Remotion `slide()` (default); CapCut Slide. https://skills.varg.ai/skills/slide-push/

**Wipe** — edge crosses, images still. "Meanwhile", retro, before/after. 0.4–0.8 s. xfade `wipe*`, `wipetl…`, `diag*`, `smooth*`; HF clip-path/`before-after-wipe`; Remotion `wipe()`; CapCut Wipe Left. https://skills.varg.ai/skills/wipe/

**Gradient (Luma) Wipe** — B in grayscale-map order, organic. Elegant, nature, dreamy; noisy matte = artefacts. 0.6–1.2 s. xfade `custom`/`maskedmerge`/GL `LumaWipe`; HF `domain-warp`; Remotion `dissolve()` = glowing shader; CapCut Gradient Wipe. https://skills.varg.ai/skills/luma-gradient-wipe/

**Cover and Reveal** — B over still A, or A off B. Walkthroughs, decks; add edge shadow in HTML. 0.4–0.6 s. xfade `cover*/reveal*`; HF `transitions-cover`; CapCut Cover/Uncover. https://skills.varg.ai/skills/xfade-cover-reveal/

**Soft-Edge Wipe** — feathered blend band. Travel/landscapes; mushes busy shots. 0.6–1 s. xfade `smoothleft|right|up|down`; HF gradient `maskImage`; CapCut Gradient wipe. https://skills.varg.ai/skills/xfade-smooth-wipe/

**Color-Distance Blend** — similar colours swap first. Matching palettes only; else muddy. 0.8–1.2 s. xfade `distance`; HF `cross-warp-morph`. https://skills.varg.ai/skills/xfade-distance/

**Diagonal Wipe** — corner-to-corner slanted edge. Sports, promos; one geometry per video. 0.4–0.6 s. xfade `diagtl|tr|bl|br`; Remotion `wipe({direction:'from-top-left'})`; CapCut Diagonal. https://skills.varg.ai/skills/xfade-diagonal-wipe/

**Corner Wipe** — corner rectangle grows full-frame. PiP, UI reveals, retro; start on B's action. 0.5–0.7 s. xfade `wipetl|tr|bl|br`; HF clip-path inset. https://skills.varg.ai/skills/xfade-corner-wipe/

## Masks and shape reveals

**Circle Iris** — circle expands from subject. Spotlight, retro, product; centre on subject. 0.5–0.8 s. xfade `circleopen/close/crop`; HF `sdf-iris`; Remotion `iris({width,height})`; CapCut Mask Circle. https://skills.varg.ai/skills/circle-iris/

**Heart Mask** — heart grows full-frame. Couples, weddings, social; not corporate. 0.5–0.8 s. xfade `custom` heart curve; HF SVG clipPath; Remotion GL `heart`; CapCut Mask Heart. https://skills.varg.ai/skills/heart-mask/

**Ink and Brush Reveal** — ink/brush/smoke spreads, B through it. Art, travel, food; hi-res matte, not tech. 0.5–2.0 s. Matte `maskedmerge`; HF `hw-scribble-transition`; Remotion GL `luma`; CapCut White Ink. https://skills.varg.ai/skills/ink-brush/

**Circle Crop Through Black** — close to circle on black, reopen; cartoon gag. Playful ends, comedy. 0.8–1.2 s. xfade `circlecrop`; HF clip-path circles; CapCut Mask Circle ×2. https://skills.varg.ai/skills/xfade-circle-crop/

**Box Crop Through Black** — rectangle to black, B grows out. Tech/UI, screen-in-screen. 0.6–1 s. xfade `rectcrop`; HF clip-path inset; CapCut Mask Rectangle. https://skills.varg.ai/skills/xfade-rect-crop/

## 3D and geometric

**3D Cube** — cube faces turn A away, B in. Slideshows, carousels; template-y. 0.5–1.0 s. Editly+GL `cube`; HF `transitions-3d`; Remotion `glTransition({name:'cube'})` (no built-in); CapCut Cube. https://skills.varg.ai/skills/cube-3d/

**3D Flip** — card flip 180°, B on reverse. Before/after, reveals; text mirrors. 0.4–1.0 s. Approx xfade `squeezeh`; HF `transitions-3d`; Remotion `flip()`; CapCut Flip. https://skills.varg.ai/skills/flip-3d/

**Page Turn** — A peels like page over B. Story, scrapbook, recipes, kids; slows action. 0.5–1.0 s. Editly+GL `InvertedPageCurl`; HF `rotationY` left origin; Remotion `bookFlip()`; CapCut Page Turning. https://skills.varg.ai/skills/page-turn/

**Split and Slices** — bars/doors open, B behind. Tech, sport, openers; thin slices = noise. 0.4–0.6 s. xfade `vert/horzopen/close`, `hlslice…`; HF `transitions-mechanical`; Remotion custom halves; CapCut Split. https://skills.varg.ai/skills/split-slices/

**Shutter and Blinds** — bars close, reopen on B. Mechanical, retro, slideshows; 6–16 bars. 0.5–0.6 s. xfade `custom` blinds expr; HF `transitions-cover`; Remotion GL `windowblinds`; CapCut Shutter. https://skills.varg.ai/skills/shutter-blinds/

**Clock Wipe** — hand sweeps 360°. Countdowns, time, retro; too retro for minimal brands. 0.5–1.0 s. xfade `radial`; HF `transitions-radial`; Remotion `clockWipe({width,height})`; CapCut Clock wipe. https://skills.varg.ai/skills/clock-wipe/

## Freeze and velocity trends

**Freeze Transition** — freeze+flash, subject pops with label, cut on beat. Intros, sports, outfits; not blurred frames/every cut. Flash 2–3f, hold 0.5–1.5 s. `tpad=clone`+`eq` flash, matte cut-out; HF `beat-freeze-cut`; Remotion `<Sequence freeze>`; CapCut Freeze+effects. https://skills.varg.ai/skills/freeze-transition/

**Velocity Edit** — fast-slow-fast curves on beat, joins in fast parts. Dance, car, sport, fan edits; needs 60 fps+. Fast 2–5×, slow 0.2–0.5×. Segments `setpts`+`atempo`+`minterpolate`; HF `rate` lane; Remotion speed→`trimBefore`; CapCut Speed → Curve. https://skills.varg.ai/skills/velocity-edit/

## Implementation: FFmpeg, GL and MoviePy

**FFmpeg xfade Chain for N Clips** — same transition every join, one render. Slideshows, AI sequences; offsets from running output, clips > T. T 0.3–1.0 s. Offset_k = d1+…+dk − k·T; total = Σd − (N−1)·T. Tested script in detail file. https://skills.varg.ai/skills/ffmpeg-xfade-chain/

**FFmpeg xfade Transition Reference** — all 58 built-ins + custom. No camera effects in xfade. Duration 0–60 s. Fades `fade/fadefast/fadeslow/fadeblack/fadewhite/fadegrays/dissolve/distance`; wipes `wipe*/diag*/smooth*`; moves `slide*`/`cover*`/`reveal*`; shapes `circleopen/close/crop`, `rectcrop`, `vert/horzopen/close`, `radial`; slices/wind `hlslice…`/`hlwind…`; `squeezeh/v`, `zoomin`, `pixelize`, `hblur`, `custom`. https://skills.varg.ai/skills/ffmpeg-xfade-reference/

**Normalize Clips Before xfade** — #1 xfade failure: mismatched size/fps/timebase; fps-only fix still fails. Per input `fps,scale…decrease,pad,setsar=1,format=yuv420p,settb=AVTB,setpts`; audio `aresample=48000`, stereo. VFR: `fps=` first; stills `-loop 1 -t`; silent `anullsrc`. https://skills.varg.ai/skills/ffmpeg-normalize-before-xfade/

**GL Transitions via editly or FFmpeg** — ~125 GLSL transitions server-side. Mind 1.x/2.0 names. 0.5–1.0 s. Editly (transition on clip = next join; `random`/`directional-*`), or patched `gltransition` filter (OpenGL/EGL, only `progress`/`ratio`). https://skills.varg.ai/skills/gl-transitions-ffmpeg-editly/

**MoviePy Crossfade and Slide** — v2 Python; v1 syntax breaks, long renders slow. `vfx.CrossFadeIn(T)` (composite only) + `concatenate_videoclips(method='compose',padding=-T)` + `afx` fades; `SlideIn/Out`, `Freeze`, `MultiplySpeed`. https://skills.varg.ai/skills/moviepy-crossfade/

**Custom xfade Expression** — per-pixel `custom:expr=…` (A, B, X, Y, W, H, P, PLANE, a0..a3/b0..b3). Slow: per pixel per overlap frame. `if(gt(X/W,P),B,A)` reveals B from right. https://skills.varg.ai/skills/xfade-custom-expr/

## Implementation: Remotion and HyperFrames

**Remotion TransitionSeries** — presentations between scenes, overlapping (40+60f, 30f transition = 70f). `linearTiming`/`springTiming({damping:200})` ~23f; first/last = entrance/exit. Built-ins 4.0.539: CSS `fade/slide/wipe/flip/clockWipe/iris/none/pushCut`; shader `blurSlide/bookFlip/crossZoom/crosswarp/dissolve/dreamyZoom/filmBurn/linearBlur/ripple/swap/zoomBlur/zoomInOut` via `@remotion/transitions/<kebab>`; no cube. https://skills.varg.ai/skills/remotion-transitionseries/

**Remotion Custom Presentation** — progress 0→1 + entering/exiting; any CSS, or shader `makeHtmlInCanvasPresentation`. Scenes stack: keep absolute. `<AbsoluteFill>` computed transform/opacity; shader gets `prevImage/nextImage/width/height/time/passedProps`. https://skills.varg.ai/skills/remotion-custom-presentation/

**GL Transitions in Remotion** — any gl shader as presentation. 0.1.0=1.x names, 1.0.0=2.0. 24–30f. Remotion ≥4.0.500; `glTransition({name,params,textures})`; Studio Chrome 149+; transparency = captured scene/black. https://skills.varg.ai/skills/remotion-gl-transitions/

**HyperFrames Shader Transition** — WebGL between scenes, mixes with CSS. html2canvas: no `transparent` gradients/`var()` captured. Calm 0.5–0.8 s, energy 0.15–0.3. Shaders: `domain-warp/ridged-burn/whip-pan/sdf-iris/ripple-waves/gravitational-lens/cinematic-zoom/chromatic-split/glitch/swirl-vortex/thermal-distortion/flash-through-white/cross-warp-morph/light-leak`. Add tweens to returned `tl`. https://skills.varg.ai/skills/hyperframes-shader-transition/

**HyperFrames Scene Transition (CSS)** — overlap, tween both wrappers at T. Video needs volume lanes; A-out-then-B-in is a dip. Snappy 0.2 s, smooth 0.4, gentle 0.6. Sub-comps: extend outgoing `data-duration`, pull incoming `data-start` earlier, alternating tracks; paint = z-index. https://skills.varg.ai/skills/hyperframes-scene-transition/

**HyperFrames Whip with Motion Blur** — matched-velocity whip, blur peaks at swap. DOM content; same direction, no lingering blur. 0.3–0.45 s power4. `whip-pan-cut` block or hand tweens; CSS blur isotropic—directional needs `motion-blur`/`whip-pan` shader. https://skills.varg.ai/skills/hyperframes-whip-motion-blur/

## Implementation: NLE handoff and automation

**OTIO and XML Handoff to NLEs** — OTIO → XML for Resolve/Premiere/FCP. Only cuts/dissolves survive; offsets need handles. Tested 0.18: `fcp_xml` kept dissolve (needs `available_range`), `fcpx_xml` dropped it; `.otio` Resolve 18.5+/Premiere 25.6+. https://skills.varg.ai/skills/otio-fcpxml-handoff/

**CapCut Draft Automation** — drafts with real transitions, export in app. No headless export; plaintext draft_content.json. pyCapCut (pin 0.0.4 old): transition on earlier segment; pyJianYingDraft Chinese enums; VectCutAPI seconds; capcut-mate microseconds. https://skills.varg.ai/skills/capcut-draft-automation/

**DaVinci Resolve AddTransition API** — 21.1+ scripted native transitions; earlier: OTIO/FCP7 import. Duration frames, handles needed. `type/category/position/alignment/duration`; returns item/None. FCPXML 1.3–1.7 export unsupported since 18.1. https://skills.varg.ai/skills/resolve-add-transition/

## Detail Files

- `references/transitions-fades-recipes.md` — Mix, Dip to Black, White Flash, Blur Through, Fade Through Gray, Fast and Slow Fades. Open with `muse.read` to build one.
- `references/transitions-light-recipes.md` — Light Leak, Film Burn, Light Sweep. Open with `muse.read` to build one.
- `references/transitions-camera-zoom-recipes.md` — Pull In, Pull Out, Zoom Blur, Zoom Into Next. Open with `muse.read` to build one.
- `references/transitions-camera-motion-recipes.md` — Whip Swipe, Spin, Camera Shake, Freeze, Velocity. Open with `muse.read` to build one.
- `references/transitions-glitch-recipes.md` — Glitch, Chromatic Split, Pixelate, Pixel Dissolve. Open with `muse.read` to build one.
- `references/transitions-distortion-recipes.md` — Swirl Vortex, Squeeze and Stretch, Ripple and Wave, Wind Wipe. Open with `muse.read` to build one.
- `references/transitions-wipes-recipes.md` — Slide / Push, Wipe, Gradient (Luma) Wipe, Cover and Reveal, Soft-Edge Wipe, Color-Distance Blend, Diagonal Wipe, Corner Wipe. Open with `muse.read` to build one.
- `references/transitions-masks-recipes.md` — Circle Iris, Heart Mask, Ink and Brush Reveal, Circle Crop, Box Crop. Open with `muse.read` to build one.
- `references/transitions-3d-shapes-recipes.md` — 3D Cube, 3D Flip, Page Turn, Split and Slices, Shutter and Blinds, Clock Wipe. Open with `muse.read` to build one.
- `references/transitions-ffmpeg-recipes.md` — xfade Chain, xfade Reference, Normalize, GL via editly/FFmpeg, MoviePy, Custom Expression. Open with `muse.read` to build one.
- `references/transitions-remotion-hyperframes-recipes.md` — TransitionSeries, Custom Presentation, GL in Remotion, HF Shader, HF Scene CSS, HF Whip. Open with `muse.read` to build one.
- `references/transitions-nle-handoff-recipes.md` — OTIO/XML Handoff, CapCut Draft Automation, Resolve AddTransition. Open with `muse.read` to build one.
