# ODGJ — Memandang Manusia, Bukan Labelnya

Presentasi web ISBD (41 slide, GSAP) dengan video wawancara dan subtitle karaoke.

## Presentasi

Buka `index.html` di Chrome/Edge/Brave (klik dua kali), tekan **F** untuk layar penuh.
Yang perlu dibawa: `index.html`, folder `assets/`, dan folder `video/` (berisi `wawancara.mp4`). Bun tidak diperlukan saat presentasi.

Tombol: → / Spasi / klik = lanjut · ← = mundur · O = ikhtisar · N = catatan pembicara · `12` + Enter = lompat ke slide 12.

## Mengembangkan

```bash
bun install
bun run dev      # build dev + build ulang otomatis + server di http://localhost:5173
bun run build    # build final -> assets/app.js + assets/app.css (jalankan sebelum presentasi)
bun run subs     # video/wawancara.ass -> src/data/subs.ts, lalu build
bun run test     # uji alat subtitle
bun run check    # cek tipe TypeScript
```

Build memakai format IIFE karena modul ES tidak bisa dimuat dari `file://`.

## Tipografi

Dibuat supaya terbaca dari jauh saat diproyeksikan. Panggung 1920 px, jadi 1pt PowerPoint = 2 px.

- Judul: Archivo, lebar normal (`font-stretch:100%`), tebal 900.
- Isi: [Atkinson Hyperlegible Next](https://www.brailleinstitute.org/freefont/) (OFL, di `assets/fonts/`). Huruf yang
  mirip (I l 1, O 0) dibuat berbeda.
- Teks paling kecil 22 px (label, sumber), isi kartu 24 px ke atas. Teks redup minimal 75% opasitas.
- Teks outline hanya untuk judul atau hiasan besar, bukan kalimat yang perlu dibaca.

## Subtitle video wawancara

Sumbernya `video/wawancara.ass`, diedit dengan [Aegisub](https://aegisub.org). Video ikut terbuka otomatis kalau
`video/wawancara.mp4` ada di folder yang sama. Setelah menyimpan, jalankan `bun run subs`.
Kalau mengekspor ulang video dari editor, simpan sebagai `video/wawancara.mp4`.

- Satu baris Dialogue = satu baris subtitle di layar. Baris yang dijadikan Comment tidak ditampilkan.
- Style = pembicara: **Pewawancara** (ungu) atau **Narasumber** (putih).
- Timing per kata memakai tag karaoke `{\k..}`: *Timing → Karaoke* di Aegisub, geser batas kata di waveform.
- Kolom Effect (tanpa koma, pisahkan dengan `;`): `segmen: <label>` untuk penanda Q1, Q2, ... di garis waktu video,
  `kutipan <n>` untuk kutipan kunci ke-n di slide 31. Teks rapi kutipannya ada di `src/data/kutipan.ts`.

`bun run subs` memberi peringatan kalau ada baris yang tumpang tindih, terlalu panjang, atau kutipan yang belum ditandai.
Preview di Aegisub memakai font "Atkinson Next SemiBold" kalau terpasang (TTF dibuat `bun run pptx` di `out/pptx/fonts/`).

File ini satu-satunya sumber subtitle, termasuk gayanya. Ubah Style di Aegisub (*Subtitle → Styles Manager*):

| Isi Style | Web (slide 29) | Video PPTX |
|---|---|---|
| warna utama / sekunder (kata sudah / belum diucapkan, termasuk transparansinya) | ✓ | ✓ |
| warna garis tepi + BorderStyle 3 (kotak latar) | ✓ | ✓ |
| ukuran huruf, italic | ✓ | ✓ |
| font, margin, posisi | – (tetap Atkinson Hyperlegible Next 600, posisi tata letak slide) | ✓ |

Setelah mengubah: `bun run subs` (web) dan `bun run pptx:video` (video PPTX, membaca `.ass` langsung).

## Versi PowerPoint

Hasil: `out/pptx/presentasi.pptx`. Satu slide PowerPoint per langkah klik, tanpa animasi, semua teks bisa diedit,
font Archivo + Atkinson Hyperlegible Next ditanam di dalam file (tidak perlu di-install), video wawancara dengan subtitle tertanam.

```bash
bun run pptx:video   # sekali saja (atau setelah subtitle berubah): video/wawancara.mp4 + .ass -> out/pptx/wawancara.mp4
bun run pptx         # ekspor dari browser (Edge) -> buat font tertanam -> tulis presentasi.pptx
bun run pptx:cek     # render lewat PowerPoint dan bandingkan dengan web -> out/pptx/cmp/N.png (kiri web, kanan PPT)
```

Butuh Microsoft Edge, [uv](https://docs.astral.sh/uv/) (Python untuk font), ffmpeg (video), dan PowerPoint (hanya untuk `pptx:cek`).
Catatan: ekspor gambar PowerPoint lewat skrip mengabaikan font tertanam, jadi `pptx:cek` merender lewat PDF.

## Struktur

```
src/
  main.ts              titik masuk
  config.ts            ukuran panggung, daftar babak
  types.ts             SlideDef, Orb, Sub, ...
  engine/              navigasi, orb latar, HUD/catatan/ikhtisar, input, boot
  fx/                  helper animasi (FX.rise, FX.count, ...), templat HTML, svgText
  slides/              index.ts = urutan slide; satu folder per babak (00-pembuka ... 09-penutup),
                       satu slide = NN-nama.ts + NN-nama.css
  data/info.ts         nama kelompok, anggota, dosen
  data/kutipan.ts      teks kutipan kunci slide 31
  data/subs.ts         dibuat otomatis oleh bun run subs (jangan diedit)
  styles/              base.css (panggung, tipografi, komponen), shared.css
tools/
  build.ts, dev.ts     build dan server lokal
  subtitle/            core.ts (pembaca .ass), cli.ts, core.test.ts
  pptx/                export.ts + extract.ts (browser -> dump.json), fonts.py (font tertanam), build.ts (-> .pptx),
                       video.ts (subtitle dibakar ke video), render.ps1 + compare.ts (cek hasil)
assets/                font, gambar, dan hasil build (app.js, app.css)
video/                 wawancara.ass (subtitle), wawancara.mp4 (master, tidak masuk git),
                       wawancara-web.mp4 (versi kecil untuk GitHub Pages / cadangan)
docs/                  STORYBOARD.md (rancangan slide), materi-odgj.md (materi sumber)
out/                   hasil ekspor PPTX (tidak masuk git)
```

Alat uji di build dev: `?tick` (animasi tetap jalan di jendela tersembunyi), `?shot` (panggung untuk screenshot),
dan `test(29, 1)` di konsol untuk lompat ke slide 29 langkah 1.
