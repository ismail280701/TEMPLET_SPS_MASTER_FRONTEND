# SPS MASTER FRONTEND — DRAF

Paket ini adalah salinan kerja dari frontend SPS V1 untuk dikembangkan menjadi template instalasi banyak pesantren.

## Status
- Struktur dan modul frontend V1 dipertahankan.
- Konfigurasi project produksi V1 telah dilepas dari file konfigurasi paket master.
- Belum siap dipasang ke pelanggan sebelum konfigurasi Supabase dan pengujian fungsional selesai.

## Mulai konfigurasi
Baca `PANDUAN-KONFIGURASI-MASTER.md`.

## Keamanan
Gunakan hanya URL project dan Publishable Key dari project Supabase pesantren yang bersangkutan. Jangan pernah memasukkan Secret Key atau Service Role Key ke frontend.


## Catatan pembaruan pengujian

Paket ini menggunakan alur autentikasi dan data Supabase. Kode dashboard dan halaman demonstrasi V1 telah diganti dengan pengendali navigasi tanpa data contoh. Konten halaman hanya ditampilkan oleh modul integrasi setelah mengambil data dari database. Paket ini tetap merupakan konfigurasi pengujian, bukan paket distribusi pelanggan.
