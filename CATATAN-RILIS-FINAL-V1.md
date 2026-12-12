# Catatan Paket — SPS MASTER FRONTEND DRAF

**Produk:** Sistem Pembayaran Santri (SPS)
**Status:** Draf persiapan master frontend

## Yang dilakukan pada tahap ini
- Menyalin sumber frontend V1 ke paket kerja terpisah.
- Menghapus URL project dan Publishable Key Supabase produksi V1 dari konfigurasi master.
- Menyiapkan konfigurasi Supabase kosong agar setiap pelanggan mengisi project miliknya sendiri.
- Menambahkan pengaturan nama aplikasi, nama singkat, dan penyedia pada `window.SPS_BRANDING`.
- Menambahkan peringatan jika konfigurasi Supabase belum diisi dan menonaktifkan tombol pratinjau demo pada kondisi tersebut.
- Menghapus tautan repository dan aplikasi produksi V1 dari panduan paket.

## Pemeriksaan teknis yang dilakukan
- 19/19 file JavaScript lolos pemeriksaan sintaks Node.js.
- 34/34 referensi aset lokal yang digunakan `index.html` ditemukan.
- Tidak ditemukan project reference maupun Publishable Key produksi V1 di paket master.
- Tidak ditemukan Service Role Key atau Secret Key pada sumber frontend yang diperiksa.

## Belum dilakukan
- Pengujian browser setelah konfigurasi project pelanggan.
- Pengujian seluruh alur Admin, Pimpinan, dan Petugas.
- Pengujian foto, bukti transfer, QR/barcode, transaksi, laporan, audit, kapasitas, dan backup.
- Penyesuaian seluruh elemen branding dan warna untuk white-label penuh.
- Uji responsivitas pada perangkat HP, tablet, dan desktop.

## Keputusan keamanan
Gunakan hanya Project URL dan Publishable Key. Jangan pernah menaruh Secret Key atau Service Role Key di browser. Leaked Password Protection tidak tersedia pada project Supabase Free yang diperiksa; hal ini harus dicatat sebagai keterbatasan paket.

## Status
Paket ini merupakan draf kerja untuk tahap konfigurasi dan pengujian. Jangan distribusikan ke pelanggan sebagai versi final sebelum seluruh pengujian selesai.
