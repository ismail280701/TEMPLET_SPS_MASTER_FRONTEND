# CATATAN AUDIT MASTER FRONTEND — DRAF

Dokumen ini menyertai draf MASTER FRONTEND SPS. Ini bukan laporan pengujian fitur menyeluruh.

## Sumber
- Sumber frontend berasal dari arsip SPS V1 yang diberikan pemilik proyek.
- Struktur asli dipertahankan; konfigurasi koneksi dipisahkan pada `assets/js/supabase-config.js`.

## Pemeriksaan statis yang telah dilakukan
- 19 file JavaScript diperiksa dengan `node --check`: seluruhnya lolos.
- URL project Supabase V1 dan Publishable Key V1 dihapus dari konfigurasi paket master.
- Tidak ditemukan Service Role Key atau Secret Key pada sumber frontend yang diperiksa.
- Integrasi tetap menggunakan Supabase JS v2 dan satu client pada `sps-core.js`.

## Belum diuji
- Login dan pemulihan sesi pada instalasi pelanggan.
- Seluruh alur Admin, Pimpinan, dan Petugas.
- CRUD santri, foto, QR/barcode, tagihan, pembayaran tunai/transfer, bukti transfer, void transaksi, laporan, audit, kapasitas, dan backup ZIP.
- Tampilan dan interaksi pada HP, tablet, dan desktop setelah konfigurasi pelanggan.

## Batasan yang diketahui
- Leaked Password Protection tidak tersedia pada project Supabase Free yang digunakan dalam pengujian. Catat sebagai keterbatasan paket, bukan sebagai fitur aktif.
- Backup ZIP pada V1 merupakan arsip; pemulihan otomatis belum disediakan.

## Status
Draf frontend telah disiapkan untuk tahap konfigurasi. Jangan distribusikan kepada pelanggan sebelum konfigurasi, branding, dan pengujian fungsional selesai.


## Perbaikan penghapusan tampilan demonstrasi

- Mesin render lama pada `assets/js/app.js` yang memuat data santri, transaksi, staf, tagihan, dan angka contoh telah diganti dengan pengendali shell/navigasi tanpa data contoh.
- Blok tombol pratinjau role di halaman login telah dihapus dari `index.html`.
- Pemulihan sesi dijalankan setelah seluruh modul halaman mendaftarkan listener, agar event pemulihan tidak mendahului modul integrasi.
- Halaman menampilkan indikator pemuatan netral sampai modul terkait menampilkan data dari Supabase atau pesan kesalahan.
- Pemeriksaan sintaks JavaScript dan pencarian string demonstrasi pada HTML/JS/CSS dilakukan pada paket ini. Pengujian browser setelah mengganti file masih diperlukan.
