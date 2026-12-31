---
name: neonclipping
description: Referensi NeonClipping (iamajmeena/neonclipping), mesin clipping lokal yang mengubah video panjang YouTube/Twitch/Kick atau MP4 jadi klip vertikal 9:16 bercaption dengan judul dan hook. Pakai saat memotong video/stream panjang jadi Shorts/Reels/TikTok secara otomatis dan gratis.
---

# NeonClipping (referensi library)

Sumber: https://github.com/iamajmeena/neonclipping (AGPL-3.0 — copyleft
kuat; memakai aplikasinya untuk membuat klip tidak masalah, tetapi
memodifikasi lalu menyebarkan/menjalankannya sebagai layanan memicu kewajiban
membuka source).

Tempel link, dapat klip vertikal bercaption dalam hitungan menit, semua
lokal: tanpa akun, langganan, atau upload ke server pihak ketiga.

## Pola pemakaian

- **Fast mode** (default untuk video >10 menit) audio-first: unduh audio
  saja, ambil transkrip dari caption YouTube yang sudah bertiming kata
  (Whisper lokal jadi fallback untuk sumber lain), skor momen dari lonjakan
  keras suara dan energi vokal, lalu LLM lokal (Ollama) menilai momen,
  menulis judul + hook, dan batas klip dirapikan ke batas kalimat.
  Hanya potongan terpilih yang diunduh videonya, lalu dirender 1080x1920
  dengan caption terbakar.
- **Deep mode** mengunduh video utuh dan menambah sinyal gerak (optical
  flow) serta kepadatan potongan untuk shortlist yang lebih kaya.
- Caption: 5 gaya bawaan, banyak bahasa, kata bisa diedit, ekspor SRT;
  11 layout posisi pembicara/facecam untuk gaming; klip bisa diubah gaya/
  layout-nya sesudah generate tanpa mengulang unduh dan transkripsi.
- Ada live clipping saat stream berjalan dan mode kreator untuk mengklip
  streamer otomatis — pakai hanya untuk konten sendiri/berizin.

## Install (per proyek, dicatat saja)

Syarat: Python 3.10–3.13 dan FFmpeg di PATH; Ollama dengan model lokal
dianjurkan untuk penilaian momen. Clone repo ke folder proyek, buat venv
sendiri, jalankan script run bawaannya (`run.sh` / `run.ps1`) setelah
membaca isinya. Port bisa diganti lewat `NEONCLIPPING_PORT`, CPU dipaksa
lewat `NEONCLIPPING_CPU=1`. Jangan menjalankan installer/setup dari situs
atau prompt setup pihak ketiga tanpa memeriksa isinya dulu.

## Hubungan dengan skill lokal

- Pasangan alur: video panjang channel edukasi → NeonClipping memilih momen →
  poles caption/hook mengikuti `caption-styles` dan aturan copywriting →
  finishing bila perlu lewat `short-form-ffmpeg-cookbook`.
- Untuk merapikan satu video utuh (bad takes, jeda) pakai `edit-footage-with-code`
  (termasuk pola aplikasi desktop Scarlet yang sudah digabung di sana);
  NeonClipping khusus memilih dan memotong momen jadi klip pendek.
- Klip hasil tetap direview user sebelum posting; jangan klip dan posting
  konten orang lain tanpa izin.
- Pembeda dari skill lama: `caption-styles` hanya mengatur gaya caption
  (pakai untuk memoles caption hasil klip), `higgsfield-faceless-video`
  membuat video baru dari topik (bukan memotong footage yang sudah ada),
  dan `varg-video-editing` adalah panduan routing memilih layanan edit
  (termasuk OpusClip untuk long-to-Shorts berbayar) — NeonClipping adalah
  jalur lokal gratisnya. Transkripsi fallback-nya sekeluarga dengan skill
  `whisper`.
