---
name: rea-video
description: Referensi rea-video (JuneYaooo/rea-video), reverse-engineering video shot by shot. Pakai saat membedah video viral/referensi untuk menentukan tiap shot hasil syuting, AI, 3D/animasi, atau kode, lalu menyusun rencana remake-nya.
---

# rea-video (referensi library)

Sumber: https://github.com/JuneYaooo/rea-video (Apache-2.0).
Syarat: FFmpeg dan Python 3.10+. Repo ini alat analisis untuk agent,
bukan renderer: ia tidak menghasilkan video jadi.

## Pola pemakaian

- Input: file video lokal (mis. unduhan TikTok/YouTube) yang mau dibedah.
  Install per proyek saja saat benar-benar dipakai (clone repo / plugin
  agent sesuai README), jangan jalankan script instalasi tanpa memeriksa
  isinya dulu, dan jangan install global tanpa persetujuan user.
- Output dua lapis: `report.html`/PDF untuk dibaca manusia, dan
  `VIDEO.md` (format terbuka berlapis) untuk dibaca agent seperlunya saja
  supaya hemat token.
- Alur analisisnya: (1) potong video jadi shot dan pisahkan audio
  (suara, musik, efek); (2) kumpulkan bukti terukur — cadence frame,
  noise sensor, gerakan bidang datar, tag AIGC di metadata, BPM/tempo —
  plus cek visual (tangan, teks, fisika); (3) putuskan asal tiap shot,
  bukti keras mengalahkan kesan "kelihatannya AI", konflik ditandai untuk
  dicek visual oleh agent; (4) susun rencana remake per shot.
- Yang dibedah bukan cuma visual: caption/teks bergaya (ekspor SRT/ASS),
  stiker/emoji/PiP, ritme cut dan sinkron beat, suara manusia vs AI,
  musik dan posisi sound effect, sampai material yang harus disiapkan
  sendiri (screen recording, foto produk, screenshot).
- Rencana remake disesuaikan targetnya: untuk shot AI ada prompt hasil
  reverse-engineering per shot dan pengelompokan generasi sesuai batas
  model video tujuan (durasi klip, multi-shot, jumlah gambar referensi);
  untuk shot live ada setup kamera, framing, gerakan, lighting, dan
  color grade; untuk shot kode/template ada teks, layout, dan timing
  gerak yang siap dibangun ulang sebagai proyek Remotion.
- Mode tools-only berjalan offline dan gratis, dan menurut README akurat
  pada file asli; video hasil rekompresi platform kehilangan bukti noise,
  jadi akurasi pulih bila ditambah model vision (Gemini/Doubao, berbayar
  sesuai layanan) atau review visual agent. Model vision juga menambah
  prompt per shot. Jangan kirim video user ke layanan eksternal tanpa
  persetujuan.
- Jenis yang ditangani: live footage, video AI, avatar lip-sync,
  3D/animasi, kode/template, screen recording, dan campuran — tiap shot
  dinilai sendiri lalu disusun ulang di timeline aslinya. Video sulap
  punya mode khusus mencari momen reveal frame by frame.

## Hubungan dengan skill lokal

- Pasangan hulu untuk `popost`: rea-video menjawab "video ini dibuat
  bagaimana dan remake-nya bagaimana", popost yang mengeksekusi remake
  dari link. Untuk lookalike cepat popost lebih ringkas; untuk paham
  cara buat dan remake murah/terkontrol, mulai dari sini.
- Hasil bedah shot kode/template diteruskan ke `remotion` atau
  `hyperframes`; shot 3D/animasi ke `blender-animation` (bekas `animation`, lihat references/merged-animation.md di skill itu)/`threejs-animatic`;
  kebutuhan caption ke `caption-styles`.
- Cocok untuk riset format viral sebelum produksi brand produk/Tsuki
  Studio: bedah dulu struktur hook, cut, dan audionya, baru buat versi
  sendiri — jangan menyalin materi berhak cipta mentah-mentah.
- Bukan pengganti skill tetangga: `find-movie-clips` mencari klip adegan film/TV sebagai referensi, `varg-ad-library-remix` membedah iklan kompetitor yang menang jadi angle iklan sendiri, dan `scene-recast-video` me-remake adegan dengan cast baru lewat model video. rea-video unik di analisis forensik per shot (asal shot: syuting/AI/3D/kode) plus rencana remake-nya, tanpa menghasilkan video jadi.
