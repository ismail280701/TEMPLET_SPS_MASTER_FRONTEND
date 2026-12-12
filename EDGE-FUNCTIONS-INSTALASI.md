# Instalasi Edge Functions SPS MASTER

Dua fungsi server ini dibutuhkan oleh menu **Tim Pembayaran**. Frontend sudah memanggil nama fungsi berikut, tetapi project Supabase pengujian yang diaudit belum memiliki Edge Functions tersebut.

## File yang disertakan

- `supabase/functions/admin-create-member/index.ts`
- `supabase/functions/admin-set-member-status/index.ts`
- `assets/js/audit-integration.js` — menambahkan label aktivitas pembuatan akun.

Kedua file `index.ts` dibuat mandiri agar masing-masing dapat dipasang sebagai satu Edge Function.

## Keamanan

- Kedua fungsi memerlukan JWT pengguna yang valid.
- Pemanggil harus memiliki tepat satu membership aktif dengan role `admin`.
- Admin hanya dapat mengelola anggota dalam lembaganya sendiri.
- Role yang boleh dibuat/diubah hanya `petugas` dan `pimpinan`.
- Secret Key hanya dibaca dari environment server Supabase. Tidak ada Secret Key yang ditulis ke frontend atau file kode.
- Pembuatan akun membuat user Auth dan membership. Jika penyimpanan membership atau audit gagal, fungsi mencoba membatalkan akun yang baru dibuat.
- Pengaktifan/nonaktifkan anggota dicatat ke `audit_logs`. Jika pencatatan audit gagal, fungsi mencoba mengembalikan status sebelumnya.
- Menonaktifkan membership memutus akses aplikasi melalui pemeriksaan membership dan RLS. Akun Auth tidak dihapus.

## Cara memasang pada project Supabase

Kerjakan pada project pengujian `SPS MASTER TEMPLET` terlebih dahulu. Jangan memasang atau menguji pada project produksi V1.

Untuk setiap fungsi:

1. Buka Dashboard Supabase project pengujian.
2. Pilih menu **Edge Functions**.
3. Pilih **Deploy a new function** atau pilihan pembuatan fungsi baru.
4. Beri nama persis seperti nama folder:
   - `admin-create-member`
   - `admin-set-member-status`
5. Buka file `index.ts` yang sesuai dari ZIP, salin seluruh isinya, lalu masukkan sebagai kode fungsi.
6. Pastikan **Verify JWT** tetap aktif.
7. Deploy fungsi tersebut.
8. Ulangi untuk fungsi kedua.

Jika editor Dashboard yang tersedia tidak dapat menerima kode fungsi dengan benar, gunakan Supabase CLI untuk deploy folder `supabase/functions/<nama-fungsi>` agar struktur folder dan entrypoint tetap terjaga.

## Environment server

Kode membaca URL dan key dari environment bawaan Supabase:
- `SUPABASE_URL`
- `SUPABASE_PUBLISHABLE_KEYS` atau fallback Publishable/Anon Key lama
- `SUPABASE_SECRET_KEYS` atau fallback Secret/Service Role Key lama

Pada format JSON key, fungsi menggunakan entri bernama `default`. Jangan menyalin Secret Key ke `supabase-config.js`, GitHub, browser, atau percakapan.

## Pengujian setelah deploy

Login sebagai Admin di aplikasi SPS, lalu uji:

1. Buat akun Petugas dengan email yang belum terdaftar.
2. Pastikan anggota muncul di daftar Tim Pembayaran.
3. Buka Riwayat Aktivitas dan pastikan aktivitas `Akun anggota dibuat` tercatat.
4. Nonaktifkan akun Petugas dan pastikan statusnya berubah.
5. Aktifkan kembali akun tersebut.
6. Uji login menggunakan akun Petugas.

**Status saat ZIP ini dibuat:** kode sudah diperiksa secara statis. Fungsi belum dianggap terpasang atau berhasil diuji sampai deploy dan pengujian langsung selesai.

## Catatan

- Email anggota dikonfirmasi langsung (`email_confirm: true`) karena alur V1 menggunakan email dan password awal yang diberikan Admin.
- Backup ZIP tetap berupa arsip. Pemulihan otomatis belum disediakan.
