# Panduan Konfigurasi SPS MASTER FRONTEND (Draf)

## 1. Siapkan project Supabase pesantren
Pastikan empat file SQL MASTER sudah dijalankan pada project Supabase baru milik pesantren tersebut dan proses bootstrap Admin sudah berhasil. Jangan gunakan project produksi SPS V1.

## 2. Ambil dua informasi koneksi
Di Dashboard Supabase project pelanggan, buka **Project Settings → API** (nama menu dapat berbeda pada tampilan dashboard). Salin:
- **Project URL**
- **Publishable Key** (bukan Secret Key)

Jangan menyalin atau memasukkan Secret Key / Service Role Key.

## 3. Isi file konfigurasi
Buka `assets/js/supabase-config.js`. Ganti baris `window.SUPABASE_CONFIG = null;` menjadi bentuk berikut dan isi nilainya:

```js
window.SUPABASE_CONFIG = {
  url: "https://PROJECT-REF.supabase.co",
  publishableKey: "sb_publishable_ISI_PUBLISHABLE_KEY"
};
```

Jangan gunakan URL `/rest/v1/`; gunakan URL project utama yang berakhiran `.supabase.co`.

## 4. Sesuaikan identitas tampilan
Pada objek `window.SPS_BRANDING` di file yang sama, ubah:
- `shortName`: teks singkat pada simbol logo.
- `appName`: nama aplikasi yang ditampilkan.
- `providerName`: nama penyedia pada footer.

## 5. Pengujian awal
Setelah konfigurasi diisi, buka aplikasi melalui GitHub Pages dan periksa:
1. Halaman login tampil tanpa peringatan konfigurasi.
2. Login Admin menggunakan akun yang sudah dibuat pada project pelanggan.
3. Nama pesantren muncul sesuai data database.
4. Logout dan login kembali berhasil.

Pengujian ini baru pemeriksaan koneksi awal. Semua fitur harus melalui checklist pengujian sebelum paket dinyatakan siap.

## 6. Catatan
- Jangan deploy saat `SUPABASE_CONFIG` masih `null`.
- Publishable Key memang digunakan di browser dan bukan pengganti kebijakan RLS. Keamanan data tetap bergantung pada RLS, Storage policies, dan pemeriksaan role di database.
- Pada Supabase Free yang digunakan dalam proyek ini, Leaked Password Protection tidak tersedia di pengaturan yang diperiksa. Jangan menyatakan fitur tersebut aktif.
