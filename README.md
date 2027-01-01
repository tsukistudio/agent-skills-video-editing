# agent-skills-video-editing

Edit video: ffmpeg, caption, clipping, transisi, sound, riset footage.

Kumpulan 17 skill untuk AI agent (Muse, Claude Code, dan agent lain yang membaca format `SKILL.md`). Setiap skill ada di folder `skills/<nama-skill>/` dengan `SKILL.md` sebagai pintu masuknya, plus file pendukung (referensi, script, template) bila ada.

## Cara pakai di agent lain

1. Clone repo ini, atau ambil folder skill yang dibutuhkan saja dari `skills/`.
2. Salin folder skill ke direktori skill agent kamu (mis. `~/.claude/skills/` untuk Claude Code, atau folder custom-skills agent kamu).
3. Agent membaca `name` + `description` di frontmatter `SKILL.md` untuk memutuskan kapan skill dipakai; isi lengkapnya dibaca saat skill terpicu.
4. Skill yang menyebut tool/library eksternal (mis. Blender, ffmpeg, Remotion) butuh tool itu terinstall terpisah; cara install per proyek dicatat di dalam skill-nya, tidak ada script instalasi yang dijalankan otomatis dari repo ini.

## Daftar skill (17)

| Skill | Deskripsi |
|---|---|
| [caption-styles](skills/caption-styles/SKILL.md) | >- |
| [edit-footage-with-code](skills/edit-footage-with-code/SKILL.md) | >- |
| [find-movie-clips](skills/find-movie-clips/SKILL.md) | >- |
| [find-references](skills/find-references/SKILL.md) | >- |
| [footage-effects](skills/footage-effects/SKILL.md) | >- |
| [media-download](skills/media-download/SKILL.md) | >- |
| [media-judge](skills/media-judge/SKILL.md) | >- |
| [neonclipping](skills/neonclipping/SKILL.md) | Referensi NeonClipping (iamajmeena/neonclipping), mesin clipping lokal yang mengubah video panjang YouTube/Twitch/Kick atau MP4 jadi klip vertikal 9:16 bercapti |
| [rea-video](skills/rea-video/SKILL.md) | Referensi rea-video (JuneYaooo/rea-video), reverse-engineering video shot by shot. Pakai saat membedah video viral/referensi untuk menentukan tiap shot hasil sy |
| [reference_first_video_production](skills/reference_first_video_production/SKILL.md) |  |
| [short-form-ffmpeg-cookbook](skills/short-form-ffmpeg-cookbook/SKILL.md) | >- |
| [title-design](skills/title-design/SKILL.md) | >- |
| [transition-craft](skills/transition-craft/SKILL.md) | >- |
| [varg-video-formats](skills/varg-video-formats/SKILL.md) | Paket format video Varg: birthday, occasion, music video, podcast, mockups, video editing, edit library, publish skill sebagai bab referensi. |
| [video-asset-sources](skills/video-asset-sources/SKILL.md) | >- |
| [video-moodboard](skills/video-moodboard/SKILL.md) | >- |
| [video-sound](skills/video-sound/SKILL.md) | >- |

## Atribusi & lisensi

Sebagian skill di repo ini adalah ringkasan pola pemakaian yang ditulis ulang dari repo/dokumentasi pihak ketiga, bukan salinan mentah. Sumber dan lisensi aslinya dicantumkan di [ATTRIBUTION.md](ATTRIBUTION.md) dan di dalam `SKILL.md` masing-masing; hak cipta tetap milik pemilik aslinya. Skill tanpa atribusi pihak ketiga boleh dipakai bebas dengan atribusi ke repo ini. Periksa lisensi asal sebelum pemakaian komersial, terutama skill berlisensi GPL/AGPL dan yang lisensinya source-available.

Bagian dari seri repo klaster skill: lihat indeks di repo `agent-skills-index`.
