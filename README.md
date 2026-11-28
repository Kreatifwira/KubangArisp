# Kubang Arsip

Dashboard lokal untuk mengarsipkan MP4 Shorts, mengisi metadata manual, lalu mengunggah video satu per satu ke YouTube dan menjadwalkan publikasinya.

## Isi versi awal
- Pilih banyak file MP4 sekaligus.
- Isi judul, deskripsi, hashtag, thumbnail, dan jadwal per video.
- Simpan daftar dan file di IndexedDB browser komputer.
- Hubungkan akun melalui Google OAuth.
- Upload langsung dari browser ke YouTube Data API v3 dengan resumable upload.
- Atur video menjadi Private terjadwal, Private, Unlisted, atau Public.

## Menjalankan
Website ini statis. Deploy root repository ke Cloudflare Pages dengan:
- Framework preset: None
- Build command: kosong
- Build output directory: /

## Konfigurasi Google
1. Buat project di Google Cloud Console.
2. Aktifkan YouTube Data API v3.
3. Configure OAuth consent screen dan tambahkan akun pemilik channel sebagai test user bila aplikasi masih Testing.
4. Buat OAuth Client ID tipe Web application.
5. Tambahkan domain dashboard sebagai Authorized JavaScript origin.
6. Buka dashboard > Pengaturan Google API > masukkan Client ID > Hubungkan YouTube.

Aplikasi menggunakan Google Identity Services token model di browser. Token akses hanya disimpan dalam memori halaman, tidak disimpan ke Supabase.

## Catatan penting
- Komputer dan tab dashboard harus tetap terbuka selama antrean upload berjalan.
- File MP4 dan metadata disimpan di browser komputer yang digunakan. Jangan hapus data situs sebelum selesai.
- Supabase belum dipakai oleh versi awal ini; tidak diperlukan untuk upload langsung dari browser.
- Penjadwalan memakai zona waktu lokal komputer (atur komputer ke WIB jika ingin jadwal WIB).
- Thumbnail khusus Shorts mungkin tidak selalu dapat ditetapkan melalui API untuk semua akun/format. Jika gagal, video tetap terunggah dan thumbnail bisa diatur di YouTube Studio.
- Dokumentasi YouTube per 2 November 2026 menyatakan upload dari project API yang belum diverifikasi tidak lagi otomatis dibatasi ke Private. Tetap periksa kuota dan status project Google Cloud.
- Periksa semua metadata dan jadwal sebelum menekan tombol upload.
