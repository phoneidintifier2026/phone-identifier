# Phone Identifier
Website komunitas untuk mencari dan mengirim laporan nomor telepon. Bukan layanan pelacak pemilik nomor dan tidak mengambil data kontak, WhatsApp, operator, atau database privat.

## Isi paket
- `index.html`: website.
- `supabase.sql`: tabel dan kebijakan Row Level Security.
- `README.md`: panduan.

## Hubungkan Supabase
1. Jalankan seluruh `supabase.sql` di SQL Editor project Supabase.
2. Ambil Project URL dan Publishable key dari Project Settings > API Keys.
3. Buka `index.html`, ganti `GANTI_DENGAN_PROJECT_URL_SUPABASE` dan `GANTI_DENGAN_PUBLISHABLE_KEY`.
4. Gunakan Publishable key saja. Jangan pernah masukkan Secret/service_role key ke HTML atau GitHub.

## Upload dan deploy
1. Upload ketiga file ke root repository GitHub `phoneidentifier2026/phone-identifier`, lalu Commit changes.
2. Masuk ke https://vercel.com dan pilih Continue with GitHub.
3. Import repository tersebut; Framework Preset: Other; Root Directory: `./`.
4. Klik Deploy. Vercel akan memberikan alamat `*.vercel.app`.

## Moderasi
Laporan publik otomatis berstatus `pending` dan tidak tampil dalam pencarian. Periksa Supabase Table Editor > `phone_reports`, lalu ubah status menjadi `approved` atau `rejected`.

## Privasi
Jangan unggah buku kontak atau data pribadi pihak ketiga. Laporan komunitas bisa keliru dan bukan bukti identitas. Sebelum penggunaan publik luas, tambahkan CAPTCHA, rate limit, mekanisme koreksi/penghapusan, dan kebijakan privasi.
