SPS MASTER FRONTEND — DRAF

Paket ini adalah salinan kerja frontend SPS V1 yang disiapkan untuk menjadi template instalasi per pesantren.

STATUS
- Koneksi Supabase produksi V1 sudah dilepas dari konfigurasi paket ini.
- Isi URL dan Publishable Key milik project pesantren pada assets/js/supabase-config.js.
- Sesuaikan identitas tampilan pada window.SPS_BRANDING di file yang sama.
- Jangan deploy sebelum konfigurasi Supabase diisi dan diuji.

CARA PAKAI
1. Ekstrak ZIP.
2. Baca PANDUAN-KONFIGURASI-MASTER.md.
3. Siapkan project Supabase pelanggan yang terpisah.
4. Jalankan empat SQL MASTER dan bootstrap Admin.
5. Isi konfigurasi frontend menggunakan URL project dan Publishable Key.
6. Upload isi folder ke repository GitHub Pages pelanggan.
7. Jalankan pengujian koneksi dan checklist audit sebelum aplikasi digunakan.

KEAMANAN
- Dilarang memasukkan Secret Key atau Service Role Key ke frontend.
- Setiap pesantren wajib menggunakan project Supabase dan repository frontend sendiri.
- RLS dan kebijakan Storage harus tetap aktif.

CATATAN
Paket ini masih berstatus DRAF. Belum dinyatakan lulus pengujian seluruh fitur dan belum siap didistribusikan kepada pelanggan.
