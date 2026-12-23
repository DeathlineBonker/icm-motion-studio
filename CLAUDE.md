# ICM Motion Studio — Map / Router

Studio animasi/motion graphics dengan source di GitHub. ICM (Interpretable Context Methodology, dari
Jake Van Clief) adalah fundamental workflow; **Remotion** adalah engine animasi/render.
Adaptasi James: bukan klaim bahwa Jake memakai Remotion.

## Aturan utama

- Studio ini hanya untuk animasi/motion graphics. Render dapat berjalan lokal
  atau melalui GitHub Actions sesuai batch contract James.
- **Jangan membangun engine/runtime/kit/renderer sendiri.** Pakai tool mature:
  Remotion + Remotion Agent Skills (`.agents/skills/`), `@remotion/media`,
  `@remotion/transitions`, `@remotion/captions`, `@remotion/whisper-webgpu`,
  Lucide React, FFmpeg, Git, Node.js.
- `CONTEXT.md` adalah pipeline dalam satu tabel. Baca sebelum mulai.
- Baca contract stage yang relevan (`stages/NN_*/CONTEXT.md`) sebelum bekerja di
  stage itu.
- Baca Remotion Agent Skills sebelum menulis/mengubah composition. Jangan mengarang
  API Remotion.
- Satu video = satu folder `videos/<slug>/`. Buat dari `_templates/video`, salin ke
  `videos/YYYY-MM-DD-<slug>`; jangan mengubah template sumber.
- Voice datang lebih dulu dan menentukan timing. Cues dikunci ke kata/frasa
  transcript. Scene mengikuti cues.
- Person check adalah gate wajib antar-stage. Jangan lanjut ke stage berikutnya
  sebelum James lulus-kan gate.
- Aset bersama di `_shared/` (sumber kebenaran + `licenses.md`). Aset yang dipakai
  render disalin eksplisit ke `public/_shared/...` atau `public/videos/<slug>/...`;
  Remotion hanya membaca `public/` via `staticFile()`.
- Jangan menyentuh Cloudflare, Chrome pribadi, atau layanan eksternal tanpa
  batch contract baru dari James. Repository ini public: jangan commit secret
  atau asset yang tidak boleh diredistribusi.
- Jangan mengedit file generated secara manual: `words.json`, `captions.json`,
  `cues.json`, contact sheet, thumbnail hasil render, dan MP4. Kembali ke stage
  sebelumnya bila perlu mengubah.
- Laporkan fakta terverifikasi, asumsi, dan unknown secara terpisah. Jangan mengklaim
  sesuatu selesai sebelum terbukti.
