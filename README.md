# HistoAR

Arsip digital prasejarah Indonesia yang bisa diperiksa langsung lewat **Augmented Reality**.

HistoAR adalah web pembelajaran Sejarah Indonesia (SMA Kelas X) untuk masa praaksara,
dari periodisasi geologi sampai temuan manusia purba. Siswa mengarahkan kamera HP ke
marker cetak, lalu model 3D (fosil, alat batu, diorama kehidupan purba) muncul di atas
meja mereka, lengkap dengan narasi audio dan penjelasan tiap bagian. Semuanya berjalan di
browser, tanpa instal aplikasi.

- Situs: https://histoar.com
- Mirror Vercel: https://histo-ar-one.vercel.app

## Fitur

- **Scan AR**: arahkan kamera ke marker materi, model 3D muncul di dunia nyata. Tiap
  materi punya beberapa hotspot yang bisa di-tap satu per satu, masing-masing dengan
  narasi suara dan teks penjelasan.
- **Mode 3D tanpa kamera**: model yang sama bisa diputar dan dijelajahi di layar untuk
  HP dengan kamera bermasalah atau saat marker fisik tidak ada.
- **Teks materi**: ringkasan dan konten tiap bab, dibuka sebelum atau sesudah AR.
- **HistoAI**: chatbot tanya-jawab yang dibatasi pada Sejarah Indonesia dan materi
  HistoAR. Ada dua jalur: pemandu di landing page, dan diskusi per materi atau setelah kuis.
  Pertanyaan di luar topik ditolak dengan sopan.
- **Kuis akhir**: 10 soal pilihan ganda dari seluruh bab. Skor dan jawaban per butir
  tersimpan otomatis untuk penelitian.
- **Progres belajar** ("core sample"): strip visual ala lapisan tanah arkeologi, satu
  lapisan per materi, terisi warna saat materi selesai. Progres tersimpan di perangkat
  siswa (`localStorage`).

## Cakupan materi

15 materi:

| Bab | Materi |
|---|---|
| 1 | Praaksara: Kehidupan Sebelum Ada Tulisan |
| 2 | Periodisasi Geologi |
| 3 | Zaman Batu: Paleolitikum, Mesolitikum, Neolitikum |
| 3.4 | Peninggalan Megalitik (delapan bentuk) dan situs Sumatra (Nias, Pasemah), Bali (Gilimanuk), Toraja |
| 3.5 - 3.6 | Sistem Kepercayaan (Animisme dan Dinamisme), Zaman Logam |
| 4 | Ragam Temuan Manusia Purba, Meganthropus, Pithecanthropus, Homo sapiens |

Konten ada di `src/data/` (`materi.json`, `quiz.json`, `ar.json`).

## Tumpukan teknologi

| Lapisan | Teknologi |
|---|---|
| Framework | TanStack Start (SSR, file routing) di atas Nitro, preset Vercel |
| UI | React 19, Tailwind CSS v4, shadcn/ui, Framer Motion, GSAP, Lenis |
| AR marker | A-Frame 1.5.0 + MindAR 1.2.5, di-host sendiri di `public/vendor/` |
| 3D non-AR | react-three-fiber, drei, three |
| AI | Kie.ai (gateway), model default `deepseek-v4-1-flash` |
| Database | Supabase Postgres |
| Rate limit | Upstash Redis (opsional) |
| Monitoring | Sentry (opsional) |
| Bahasa | TypeScript, ESLint 9, Prettier |

Detail arsitektur ada di [ARCHITECTURE.md](ARCHITECTURE.md), sistem desain di
[DESIGN.md](DESIGN.md).

## Struktur proyek

```
src/
├── routes/            # file-based routing
│   ├── index.tsx      # landing
│   ├── materi/        # daftar materi + $id/{index, ar, viewer, diskusi}
│   ├── quiz/          # kuis akhir
│   ├── rekap.tsx      # ekspor data penelitian (terkunci)
│   └── api/           # chat, students, quiz-attempts, export-*, health
├── components/
│   ├── sections/      # bagian landing
│   ├── histoar/       # ArScan, Chatbot, QuizPanel, MateriGrid, CoreSample, ...
│   ├── viewer/        # viewer 3D landing (react-three-fiber)
│   └── ui/            # primitif shadcn
├── lib/               # ar-engine, histo-ai, histo-guard, progress, supabase, ...
└── data/              # materi.json, quiz.json, ar.json
public/
├── assets/            # model GLB, marker .mind, audio narasi (per materi)
├── models/            # model viewer landing
└── vendor/            # A-Frame + MindAR (dikunci checksum)
scripts/               # check-vendor, compress-glb, supabase-schema.sql
```

## Menjalankan secara lokal

Prasyarat: [Bun](https://bun.sh) (atau Node.js 22+).

```bash
bun install
cp .env.example .env.local   # lalu isi nilainya
bun run dev                  # http://localhost:3000
```

| Perintah | Fungsi |
|---|---|
| `bun run dev` | server pengembangan |
| `bun run build` | cek checksum vendor, lalu build produksi |
| `bun run preview` | pratinjau hasil build |
| `bun run lint` | ESLint |
| `bun run format` | Prettier |
| `node scripts/check-vendor.mjs` | verifikasi sha256 A-Frame dan MindAR |
| `node scripts/compress-glb.mjs [--dry]` | perkecil tekstur GLB untuk HP |

### Variabel lingkungan

| Variabel | Wajib | Keterangan |
|---|---|---|
| `KIE_AI_API_KEY` | ya | kunci Kie.ai untuk HistoAI |
| `KIE_MODEL` | tidak | ganti model tanpa ubah kode |
| `SUPABASE_URL` | ya | URL proyek Supabase |
| `SUPABASE_SERVICE_ROLE_KEY` | ya | kunci service role, hanya di server, jangan pakai prefix `VITE_` |
| `UPSTASH_REDIS_REST_URL`, `UPSTASH_REDIS_REST_TOKEN` | tidak | rate limit AI (15 permintaan per 60 detik); kosong berarti nonaktif |
| `VITE_SENTRY_DSN` | tidak | pelacakan error di perangkat siswa; kosong berarti nonaktif |
| `EXPORT_ENABLED`, `EXPORT_PASSWORD` | tidak | gerbang halaman `/rekap` (lihat di bawah) |

Jangan pernah commit nilai asli. Isi di `.env.local` dan di pengaturan environment Vercel.

### Database

Jalankan `scripts/supabase-schema.sql` di Supabase SQL Editor (aman dijalankan ulang).
Skema membuat tiga tabel: `students`, `quiz_attempts`, `chat_messages`. RLS aktif tanpa
policy publik, jadi data hanya bisa diakses lewat `service_role` dari server.

`GET /api/health` melaporkan status Supabase, keberadaan kunci Kie, dan status Redis tanpa
membuka nilai rahasia.

## Data penelitian

HistoAR dipakai sebagai instrumen penelitian. Siswa mengisi nama, kelas, dan sekolah
beserta persetujuan sebelum kuis, tanpa akun login. Yang tercatat: identitas itu, hasil
kuis akhir beserta jawaban per butir, dan log percakapan HistoAI. Progres belajar hanya
disimpan di perangkat siswa.

Halaman `/rekap` mengekspor data ke CSV. Halaman ini tidak ada di navigasi, dilindungi
password, dan punya kill-switch: selama `EXPORT_ENABLED` bukan `true`, halaman dan endpoint
ekspornya menjawab 404. Nyalakan hanya saat data akan diunduh.

## Catatan AR

- A-Frame dan MindAR sengaja di-host sendiri, bukan dari CDN, supaya AR tetap jalan di
  jaringan sekolah yang memfilter atau membatasi CDN. Alasan dan cara memperbarui ada di
  [public/vendor/VENDOR.md](public/vendor/VENDOR.md). Build gagal jika checksum tidak cocok.
- Ukuran model dinormalisasi otomatis saat dimuat, jadi nilai `zoom` di `ar.json`
  berarti kelipatan lebar marker.
- Tidak ada pengujian otomatis untuk pelacakan marker. Setiap perubahan pada marker,
  model, atau `ar-engine.ts` perlu dicoba di HP asli dengan marker tercetak.
- Model, marker, dan audio tidak ber-hash di nama filenya, jadi di-cache pendek (5 menit)
  agar perbaikan cepat sampai ke HP siswa. Konfigurasinya ada di `vite.config.ts`.

## Desain

Gelap dan hangat, terinspirasi jurnal lapangan situs purbakala: tipografi serif editorial
untuk judul, label bergaya kartu katalog museum, dan motif lukisan gua (cap tangan, hewan
buruan, sosok manusia) yang digambar sebagai SVG, bukan foto atau aset stok. Prinsip dan
token lengkapnya ada di [DESIGN.md](DESIGN.md).

## Deploy

Dideploy ke Vercel lewat preset Nitro `vercel`. Isi environment variable di atas di
dashboard Vercel sebelum deploy pertama. Header keamanan dasar dipasang lewat `routeRules`
di `vite.config.ts`.

## Kredit

Pengembangan HistoAR didukung penelitian di Universitas Pendidikan Indonesia
(UPI): Prof. Wawan Darmawan, S.Pd., M.Hum. (ketua), Dr. Tarunasena, M.Pd.,
Dimas Aldi Pangestu, M.Pd., dan R. Beryan Sya'banna.

Sumber dan kredit model 3D museum: lihat
[public/assets/models/ragam-temuan-manusia-purba/CREDITS-museum-bukti-dan-hipotesis.md](public/assets/models/ragam-temuan-manusia-purba/CREDITS-museum-bukti-dan-hipotesis.md).
