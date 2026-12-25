# CHECKPOINT: status proyek saat dijeda

Tanggal: 26 Desember 2026. Proyek dijeda. Berkas ini merangkum catatan kerja
dan menjadi titik mulai bila proyek dilanjutkan.

## 1. Ringkasan status

| Bagian | Status |
|--------|--------|
| Situs (`apps/site`) | Online di https://bacteriacv.vercel.app |
| API (`apps/api`) | Kode lengkap, **tidak di-hosting** (Railway sudah mati). `/app` berjalan dalam mode demo |
| Android (`apps/mobile`) | `0.1.0+1`, belum dirilis, belum ada APK bertanda tangan |
| Model | `apps/api/checkpoints/heads.pt` ada di repo. Model int8 Android tidak ada di repo |
| CI | Hijau pada `main` sebelum dijeda |
| Issues | #66 sampai #79, urut Langkah 01 sampai 14 |
| Dependabot | 13 PR terbuka (#51 sampai #63), dicatat di #67 |
| Release | `v0.1.0`. v1.0.0 sampai v1.0.3 dihapus |

## 2. Cara melanjutkan

1. `git clone https://github.com/alfzilham/BacteriaCV.git`
2. Pulihkan berkas dari arsip lokal owner (bagian 3).
3. Jalankan aplikasi menurut `README.md`, lalu cek menurut `docs/WORKFLOW.md` bagian 7.
4. Kerjakan issue berurutan mulai #66.

## 3. Berkas yang tidak ada di git

Disimpan owner di arsip lokal bernama `BacteriaCV`, dengan struktur path yang sama.

| Berkas | Keterangan |
|--------|------------|
| `.env` | Variabel `CORS_ORIGINS`, `GITHUB_WEBHOOK_SECRET`, `NEXT_PUBLIC_API_URL` |
| `apps/mobile/assets/spike/model_int8.onnx` | 31.928.148 byte. Skrip pembuatnya tidak ada di repo ini |
| `apps/mobile/android/local.properties` | Path SDK lokal |
| `apps/site/package-lock.json` | Tidak pernah di-commit |
| `main.py`, `pyproject.toml`, `uv.lock`, `.python-version` | Berkas lokal di root, di-ignore |
| Catatan kerja dan konfigurasi agent lokal | Catatan serah terima dan folder alat bantu |

Yang tidak perlu dibackup karena bisa dibuat ulang: `node_modules`, `.next`,
`.venv`, cache Flutter dan Gradle, `graphify-out`, serta isi `data/raw` dan
`data/features` (dataset diunduh ulang, sekitar 4,1 GB).

## 4. Yang sudah dikerjakan

- Bangun ulang sebagai monorepo MVC (#1).
- Situs: landing, dokumentasi, changelog dari GitHub Releases, `/app` dengan mode
  demo, PWA, EN dan ID, tema terang, gelap, sistem, font di-host sendiri.
- API: CORS, `railway.json`, batas laju 20 panggilan per menit, galat 500 tidak
  lagi membocorkan detail.
- Mobile: struktur MVC, token desain, disclaimer, batas 20 MB, build release
  tidak pernah memakai kunci debug.
- Repo: CI, Dependabot, audit dependensi, SECURITY, CONTRIBUTING, kebijakan
  tanpa em-dash.
- Issue lama #1 sampai #64 sudah ditutup.

## 5. Yang belum selesai atau belum dibuktikan

- **XNNPACK di perangkat (#69).** Uji awal mencatat XNNPACK memberi label salah
  untuk model fp16. Aplikasi sekarang memakai XNNPACK dengan int8. Bukti
  kebenarannya di perangkat tidak ada di repo.
- Asal-usul model int8 (#70).
- Halaman live belum diperiksa manual: kontras, fokus keyboard, bahasa
  Indonesia, lebar 768 px, reduced motion (#77).
- `X-Forwarded-For` di hosting belum diverifikasi (#74).
- Temuan PostCSS pada Next 15 (#68).
- GitHub Discussions mati padahal ditautkan dari situs (#76).
- Angka uji (macro F1 1,00) berasal dari 66 gambar dataset yang sama. Bukan
  validasi klinis.
- Ada satu pasang gambar hampir kembar antara data latih dan uji (lihat
  `docs/SPEC.md` bagian 8 butir 7).
- Catatan yang tidak sempat diverifikasi: klaim "692 extracted from 33 species
  labels" di README, dan perbandingan visual font sebelum dan sesudah diganti.

## 6. Catatan tentang berkas lama

- Enam dokumen di `docs/` menggantikan `docs/v1-web-spec`. Dokumen mobile dan
  audit lama ada di riwayat git pada commit `2a3a0b0` dan di arsip lokal.
- `tools/publish.ps1` (skrip sekali pakai untuk publikasi pertama) dan
  `docs/review/` yang hanya dipakai skrip itu sudah dihapus.
