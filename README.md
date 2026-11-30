# Surat Jalan Generator — Creator Center ID

Aplikasi web sederhana untuk mengumpulkan data penerima dan membuat surat jalan secara massal.

## Fitur
- Input nama lengkap, email, nomor WhatsApp, dan alamat lengkap.
- Tambah banyak penerima ke daftar.
- Edit dan hapus data penerima.
- Data tersimpan di browser menggunakan `localStorage`.
- Export daftar penerima ke CSV.
- Generate dan print surat jalan sekaligus (gunakan Print / Save as PDF).

## Menjalankan secara lokal
1. Download atau clone repository ini.
2. Buka `index.html` di browser modern.

## Deploy ke GitHub Pages
Workflow deploy otomatis sudah disediakan di `.github/workflows/pages.yml`.

1. Buat repository baru di GitHub.
2. Upload seluruh isi folder project ini ke repository (pastikan `index.html` berada di root).
3. Buka **Settings → Pages**.
4. Pada bagian **Build and deployment**, pilih **Source: GitHub Actions**.
5. Push ke branch `main` (atau jalankan workflow dari tab Actions). Workflow akan deploy ke GitHub Pages.
6. Tunggu workflow selesai, lalu buka URL Pages yang muncul di Settings → Pages.

## Privasi & penyimpanan
Aplikasi ini tidak memiliki backend dan tidak mengirim data ke server. Data penerima disimpan pada browser/perangkat yang digunakan. Jika dibuka di perangkat atau browser lain, daftar data tidak otomatis tersinkron.

**Catatan:** Hindari memasukkan data pribadi penerima di perangkat bersama. Export CSV berisi data personal, simpan dan bagikan dengan hati-hati.

## Kustomisasi pengirim
Informasi pengirim saat ini ditulis di bagian fungsi `printSheets()` pada `index.html`. Ubah nama, alamat, dan nomor telepon Creator Center ID di sana jika diperlukan.
