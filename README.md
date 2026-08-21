# Data Uang Masuk (PWA)

Aplikasi rekap **Uang Masuk** (Piutang Tempo & Cash Dropping) — bisa diinstal di browser / ponsel.

## Deploy ke GitHub Pages

1. Buat repository baru di GitHub.
2. Upload semua file di folder ini ke **root** repo (atau branch `gh-pages`):
   - `index.html`
   - `manifest.webmanifest`
   - `sw.js`
   - `icon-192.png`, `icon-512.png`, `icon-512-maskable.png`, `apple-touch-icon.png`
3. Settings → **Pages** → Source: Deploy from branch → `main` / `/ (root)`.
4. Buka URL Pages, misalnya: `https://USERNAME.github.io/NAMA-REPO/`

## Install di browser

- **Chrome / Edge (desktop):** ikon Install di bilah alamat, atau tombol ⬇️ di pojok kanan atas aplikasi (muncul jika eligible).
- **Android Chrome:** Menu → **Install app** / **Tambahkan ke layar utama**.
- **iOS Safari:** Share → **Add to Home Screen**.

## Fitur

- Upload Excel, rekap bulanan/harian, filter, hapus per bulan
- Save Excel (semua / tab aktif)
- Mode gelap/terang
- Data disimpan di IndexedDB (Dexie), tabel virtualized, parsing Web Worker
- Offline lewat Service Worker (cache aset)

## Catatan

- Wajib HTTPS (GitHub Pages sudah HTTPS).
- Buka lewat URL Pages, bukan `file://`.
