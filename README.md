# agent-skills-video-editing

Edit video: ffmpeg, caption, clipping, transisi, sound, riset footage.

Kumpulan 18 skill untuk AI agent (Muse, Claude Code, dan agent lain yang membaca format `SKILL.md`). Setiap skill ada di folder `skills/<nama-skill>/` dengan `SKILL.md` sebagai pintu masuknya, plus file pendukung (referensi, script, template) bila ada.

## Cara pakai di agent lain

1. Clone repo ini, atau ambil folder skill yang dibutuhkan saja dari `skills/`.
2. Salin folder skill ke direktori skill agent kamu (mis. `~/.claude/skills/` untuk Claude Code, atau folder custom-skills agent kamu).
3. Agent membaca `name` + `description` di frontmatter `SKILL.md` untuk memutuskan kapan skill dipakai; isi lengkapnya dibaca saat skill terpicu.
4. Skill yang menyebut tool/library eksternal (mis. Blender, ffmpeg, Remotion) butuh tool itu terinstall terpisah; cara install per proyek dicatat di dalam skill-nya, tidak ada script instalasi yang dijalankan otomatis dari repo ini.

## Daftar skill (18)

| Skill | Deskripsi |
|---|---|
| [caption-styles](skills/caption-styles/SKILL.md) | Seventeen animated caption looks for talking heads, podcasts, ads, lyric and short-form videos (karaoke fill, active-word pop and colour, sliding pill, word tiles, frosted glass, neon, serif italic, w |
| [edit-footage-with-code](skills/edit-footage-with-code/SKILL.md) | Edit real footage with an agent: turn raw takes of a talking head, podcast, vlog, course or ad into a clean cut, then add captions, B-roll, motion graphics and sound with HyperFrames or Remotion. Read |
| [find-movie-clips](skills/find-movie-clips/SKILL.md) | Finds the video clip of a movie or TV scene and turns it into one clean reference take for an AI remake, a parody, an edit or a motion-control run. Covers which clip database fits a quote, a film and  |
| [find-references](skills/find-references/SKILL.md) | Find real, human-made references before anything is made, for AI image, video and music and for video made with code. Turns a request into one query pack per job (light first, then framing, people, lo |
| [footage-effects](skills/footage-effects/SKILL.md) | Eight effects for footage you already have, each as tested ffmpeg filter chains plus HyperFrames and Remotion equivalents: glow and bloom (soft, film halation, sci-fi, sunset, anamorphic streaks, omin |
| [media-download](skills/media-download/SKILL.md) | Download videos, audio and images to local files from a link. Video and audio come from X/Twitter, YouTube, Instagram, Facebook, TikTok, Threads, Reddit, Vimeo, LinkedIn, Twitch, VK, Rutube, Bilibili, |
| [media-judge](skills/media-judge/SKILL.md) | Judge a finished AI-made video, image or track by measuring it, then rank takes on the defects found. One command reads every frame and writes facts with timestamps and evidence: broken frames, bandin |
| [neonclipping](skills/neonclipping/SKILL.md) | Referensi NeonClipping (iamajmeena/neonclipping), mesin clipping lokal yang mengubah video panjang YouTube/Twitch/Kick atau MP4 jadi klip vertikal 9:16 bercaption dengan judul dan hook. Pakai saat mem |
| [rea-video](skills/rea-video/SKILL.md) | Referensi rea-video (JuneYaooo/rea-video), reverse-engineering video shot by shot. Pakai saat membedah video viral/referensi untuk menentukan tiap shot hasil syuting, AI, 3D/animasi, atau kode, lalu m |
| [reference_first_video_production](skills/reference_first_video_production/SKILL.md) | Workflow reference-first untuk produksi video, 3D, dan ad creative: cari dan baca 1-3 skill paling spesifik dulu sebelum membangun apa pun. |
| [short-form-ffmpeg-cookbook](skills/short-form-ffmpeg-cookbook/SKILL.md) | Short-form FFmpeg cookbook: copyable commands for Reels. Turns raw footage into a 1080×1920 9:16 MP4 for Reels, TikTok and Shorts with burned-in captions (SRT or ASS), trims and joins clips, and lays  |
| [title-design](skills/title-design/SKILL.md) | Nine title templates with broadcast-grade presets: name and place lower thirds, speaker plates (two-line, ticker, caption bar, title card, corner tag), a podcast or show open, headline write-on reveal |
| [transition-craft](skills/transition-craft/SKILL.md) | Six transitions with exact presets and the editing rules behind them: photo collage burst, Droste recursive zoom into a screen, impact tile-flip mosaic, bokeh light-spot transition, 3D photo cloud gal |
| [varg-video-edit-library](skills/varg-video-edit-library/SKILL.md) | A library of named edits an agent adds to footage, each with what it looks like, when to use it, the common mistake and how to build it in FFmpeg, HyperFrames, Remotion and CapCut. Cuts and pacing (J- |
| [varg-video-editing](skills/varg-video-editing/SKILL.md) | Which service to edit an existing video with, and how to edit it without breaking it. A routing guide for ten editing jobs: cut, trim, resize and join (FFmpeg, Rendi), talking-head cleanup (silence an |
| [video-asset-sources](skills/video-asset-sources/SKILL.md) | Find B-roll, stock footage, music, sound effects, motion blocks, lower thirds, transitions, fonts, icons, logos, LUTs and HDRIs that an AI agent can really fetch and legally put in a video. A decision |
| [video-moodboard](skills/video-moodboard/SKILL.md) | Build a moodboard that AI image and video models actually follow, in the order that matters most, and prove it on stills before any video is paid for. Ranked from a 48-still test, 6,086 X posts and 14 |
| [video-sound](skills/video-sound/SKILL.md) | Make the sound of any video so it feels real: AI voices that don't sound fake (cast from candidates a person picks, directed with each model's documented tags), dialogue and narration written for the  |

## Atribusi & lisensi

Sebagian skill di repo ini adalah ringkasan pola pemakaian yang ditulis ulang dari repo/dokumentasi pihak ketiga, bukan salinan mentah. Sumber dan lisensi aslinya dicantumkan di [ATTRIBUTION.md](ATTRIBUTION.md) dan di dalam `SKILL.md` masing-masing; hak cipta tetap milik pemilik aslinya. Skill tanpa atribusi pihak ketiga boleh dipakai bebas dengan atribusi ke repo ini. Periksa lisensi asal sebelum pemakaian komersial, terutama skill berlisensi GPL/AGPL dan yang lisensinya source-available.

Bagian dari seri repo klaster skill: lihat indeks di repo `agent-skills-index`.
