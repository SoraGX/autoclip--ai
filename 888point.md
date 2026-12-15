# Catatan Diskusi — STOCK HUNTER AI

Terakhir diperbarui: 14 Des 2026 (Tahap 2 versi "fixed": Pexels tanpa API key)

## 1. Tujuan proyek
- Website **STOCK HUNTER AI**, dibangun dari nol: pencari video stock footage gratis berdasarkan instruksi pengguna.

## 2. Fitur yang diminta
1. Kolom pencarian bahasa alami. 2. Bisa deskripsi atau naskah panjang. 3. Deskripsi diubah jadi kata kunci.
4. Sumber Pexels, Pixabay, Coverr. 5. Thumbnail + preview. 6. Resolusi, durasi, sumber.
7. Link sumber + download resmi. 8. Filter 16:9, 9:16, 1:1, 720p, 1080p, 4K. 9. Favorit. 10. Riwayat.

## 3. Desain
- Modern, profesional, dark mode, responsif Android dan PC, dashboard sederhana, grid, thumbnail besar.

## 4. Teknologi
- Frontend Next.js 16 + TypeScript, backend FastAPI (Python).

## 5. Aturan kerja dari pengguna
- Pengguna memakai Claude lewat browser Android; jangan berasumsi pengguna punya terminal.
- Kode lengkap tiap file, instruksi bertahap, jangan terlalu banyak langkah sekaligus.
- Jangan klaim berjalan sebelum diuji. Jangan API palsu / hasil buatan / data tiruan. Jangan scraping ilegal; pakai API resmi.
- Jangan lanjut tahap berikutnya sebelum tahap sebelumnya selesai. Jangan hapus fitur Tahap 1 dan Tahap 2 (Favorit, Riwayat, Filter, Preview).
- API key wajib di environment variable backend, tidak boleh di frontend.
- Jangan mengklaim koneksi Pexels asli berhasil diuji bila belum dilakukan.
- Pixabay dan Coverr JANGAN diaktifkan dulu.

## 6. Status tahap
- Tahap 1 (fondasi frontend): selesai.
- **Tahap 2 (backend FastAPI + Pexels): selesai dibuat, versi "fixed" 14 Des 2026**, diuji di workspace Claude. Pengguna BELUM punya API key Pexels, jadi aplikasi harus berjalan penuh tanpa key.
- Tahap 3 (Pixabay, Coverr, pengolah kata kunci lebih pintar): belum dimulai.

## 7. Permintaan perbaikan terakhir (14 Des 2026) dan hasilnya
1. Website + backend tetap jalan tanpa API key -> DIKERJAKAN.
2. `jalankan.sh` tidak berhenti karena key kosong -> hanya mencetak catatan, lalu lanjut.
3. Status backend tetap online -> `/health` selalu `ok`; pil "Backend online" tetap hijau; field `sources.pexels.configured` memberi tahu status key.
4. Pencarian tanpa key -> HTTP 503 dengan pesan "Sumber Pexels belum dikonfigurasi: PEXELS_API_KEY belum diisi di backend/.env..."; dashboard juga menampilkan pemberitahuan dan kartu "Backend · Pexels belum dikonfigurasi".
5. Tidak ada hasil/data tiruan di kode yang dikirim (respons 503 hanya berisi `detail`).
6. Key ditambahkan nanti -> `backend/app/runtime.py` memantau `backend/.env` (mtime); key baru/ganti terbaca otomatis pada permintaan berikutnya TANPA restart. Frontend memperbarui status dalam ±15 detik. `.env` rusak tidak menjatuhkan backend (pengaturan lama dipertahankan). Hanya `CORS_*` dan `CACHE_TTL_SECONDS` butuh restart.
7. Semua fitur Tahap 1 dan 2 dipertahankan.
8. Pixabay/Coverr tetap nonaktif: bila dipilih di filter, backend memberi peringatan dan melewatinya.
9. Semua tes dijalankan (lihat bagian 9).
10. ZIP: `stock-hunter-ai-tahap2-fixed.zip`; file berubah tercatat di `CHANGES-TAHAP2.md`.

## 8. Keputusan teknis (ringkas, berlaku sejak Tahap 2)
- Endpoint: `GET /health`, `POST /api/search` (docs di `/docs`). JSON camelCase sama dengan `frontend/src/lib/types.ts`; galat selalu `{ "detail": "pesan" }`. Kode: 422 input salah, 429 batas Pexels, 502 key ditolak/Pexels bermasalah, 503 Pexels belum dikonfigurasi, 504 timeout.
- Pexels: `GET https://api.pexels.com/v1/videos/search`, header `Authorization: <key>`, `orientation`, `locale` (bawaan `id-ID`, efek nyata BELUM diverifikasi), `per_page`. Parameter `size` tidak dikirim; filter rasio dan resolusi dilakukan di backend (resolusi dari sisi terpendek, sama dengan `video.ts`).
- Judul video diturunkan dari slug URL (API video Pexels tanpa judul). Preview = mp4 ringan >=480px; download = mp4 kualitas tertinggi; HLS diabaikan.
- Kata kunci: aturan sederhana (stopword Indonesia+Inggris), tanpa terjemahan. Teks pendek = 1 kueri; naskah panjang (>220 karakter, >1 kalimat) = maks. 3 kueri tersebar merata. Bila kosong: kueri lebih pendek, lalu locale en-US.
- Cache memori 10 menit (kuota Pexels 200 permintaan/jam, 20.000/bulan).
- Frontend memanggil `/backend/...`; `next.config.mjs` meneruskan ke `BACKEND_URL` (bawaan `http://127.0.0.1:8000`). Di Codespaces cukup buka port 3000.
- `jalankan.sh` (jalankan dengan `bash jalankan.sh`) memasang dependensi dan menjalankan backend + frontend.
- Atribusi Pexels: tautan "Video disediakan oleh Pexels" di bawah grid + nama kontributor di kartu.
- Struktur backend modular (`backend/app/sources/`) agar Pixabay/Coverr mudah ditambah nanti.

## 9. Hasil pengujian (workspace Claude)
- 40 tes pytest lolos (kata kunci, pemetaan Pexels, filter, validasi, 401/429/5xx/timeout/koneksi putus, cache, fallback, kegagalan sebagian, CORS, key tidak bocor, TANPA key, key ditambah/diganti saat berjalan, `.env` rusak). Typecheck frontend (`tsc`) lolos.
- Dari ZIP bersih: `bash jalankan.sh` tanpa key -> membuat `.env`, mencetak catatan, tetap menjalankan backend + frontend. Health lewat proxy `configured:false`; pencarian -> 503 pesan jelas.
- Browser (Chrome): tanpa key pil hijau "Backend online", kartu "Pexels belum dikonfigurasi", pencarian menampilkan pesan, 0 kartu video, Riwayat/Favorit/Filter tetap berfungsi. Lalu key diisi saat aplikasi berjalan -> pencarian berikutnya menampilkan 8 hasil tanpa restart, dan pemberitahuan hilang setelah polling.
- Sebelumnya (Tahap 2 awal): grid, preview hover/modal, favorit, riwayat, filter 9:16 + 1080p+ dan 4K, error 429/timeout/backend mati, tampilan HP tanpa scroll horizontal.
- **KETERBATASAN:** workspace Claude tidak dapat menjangkau api.pexels.com dan tidak punya API key. Uji dengan key memakai server Pexels TIRUAN lokal yang meniru skema dokumentasi (hanya untuk uji, tidak ikut dikirim). **Koneksi ke Pexels asli, kecocokan skema respons asli, dan efek `locale=id-ID` BELUM teruji.** Jalankan `cd backend && .venv/bin/python scripts/check_pexels.py` setelah punya key.
- Belum diuji di perangkat Android pengguna atau GitHub Codespaces.

## 10. Temuan API key Pexels
- Per 12 Des 2026, halaman bantuan resmi Pexels ("How do I get an API key?") menyatakan penerbitan API key BARU sedang dijeda, tanpa tanggal pembukaan. Key yang sudah ada tetap berfungsi.
- Opsi: (a) pakai key yang sudah ada, (b) majukan Pixabay sebagai sumber pertama (menunggu persetujuan pengguna), (c) tunggu Pexels membuka kembali.

## 11. Langkah berikutnya
1. Pengguna mencoba versi "fixed" di Codespaces (tanpa key pun harus jalan).
2. Setelah itu pengguna memilih: Pixabay dulu, atau menunggu key Pexels; lalu Coverr, kata kunci lebih pintar (terjemahan), "muat lebih banyak".

## 12. Cara melanjutkan di akun lain
Unggah `stock-hunter-ai-tahap2-fixed.zip` dan file ini, lalu kirim: "Lanjutkan proyek STOCK HUNTER AI. Baca point.md dan zip terlampir. Tahap 2 fixed sudah saya coba. Mulai Tahap 3: [pilihan]. Ikuti aturan kerja di point.md."
