# Pool Magelang – Aplikasi Monitoring DO, SLA & Produktivitas

Aplikasi web multi-pengguna berbahasa Indonesia untuk memasukkan dan mengubah data DO, melihat ringkasan grafik, rekap bulanan, mengunduh Excel, dan mencetak PDF.

## Aturan perhitungan yang dipakai
- Penyebut SLA = jumlah DO berstatus **Finish + LKPB**.
- Pembilang SLA = jumlah DO berstatus **Finish** yang dicentang **Selesai tepat waktu**.
- Pending Customer, Cancel, LJI, dan On Progress tidak masuk denominator SLA.
- Jumlah DO produktif teknisi = jumlah DO Finish + LKPB per teknisi.
- Prod Bobot = total bobot pada DO Finish + LKPB.
- Aturan SLA ini mengikuti ketentuan operasional yang disampaikan. Pastikan definisi numerator sudah sesuai SOP internal sebelum dipakai sebagai laporan resmi.

## A. Buat database dan login (Supabase)
1. Buka https://supabase.com lalu buat akun dan **New project**.
2. Setelah proyek aktif, buka menu **SQL Editor > New query**.
3. Salin seluruh isi file `supabase.sql` dari paket ini, lalu klik **Run**.
4. Buka **Project Settings > API**. Salin **Project URL** dan **anon/public key** (bukan service_role key).
5. Di dashboard Supabase, buka **Authentication > Providers > Email** dan pastikan Email provider aktif.
6. Untuk pengujian mudah, buka **Authentication > Settings** lalu atur email confirmation sesuai kebutuhan. Jika konfirmasi aktif, pengguna baru perlu memverifikasi email.
7. Semua akun yang berhasil login akan berbagi database dan dapat membaca, menambah, mengubah, serta menghapus seluruh data. Undang hanya pengguna yang dipercaya.

## B. Jalankan aplikasi di komputer
1. Instal Node.js versi LTS dari https://nodejs.org.
2. Ekstrak ZIP aplikasi.
3. Buka folder hasil ekstrak melalui Terminal/Command Prompt.
4. Jalankan `npm install`.
5. Salin `.env.example` menjadi `.env`.
6. Isi `.env`:
   ```
   VITE_SUPABASE_URL=https://PROJECT_ID.supabase.co
   VITE_SUPABASE_ANON_KEY=ANON_PUBLIC_KEY
   ```
7. Jalankan `npm run dev`, lalu buka alamat lokal yang ditampilkan (umumnya http://localhost:5173).

## C. Publikasikan menjadi link internet (Vercel)
1. Buat akun di https://github.com dan https://vercel.com.
2. Upload/push seluruh isi folder aplikasi ke repository GitHub baru.
3. Di Vercel pilih **Add New > Project**, lalu import repository GitHub tersebut.
4. Framework preset: **Vite**. Build command `npm run build`, output directory `dist`.
5. Di bagian **Environment Variables**, tambahkan:
   - `VITE_SUPABASE_URL` = Project URL Supabase
   - `VITE_SUPABASE_ANON_KEY` = anon/public key Supabase
6. Klik **Deploy**. Vercel akan memberikan URL seperti `nama-aplikasi.vercel.app` (URL final dibuat oleh akun Anda).
7. Jika mengubah Environment Variables, lakukan redeploy.
8. Bagikan link Vercel kepada staf. Setiap pengguna mendaftar/login dengan akun masing-masing.

## D. Catatan keamanan dan operasional
- Jangan pernah memasukkan `service_role` key ke aplikasi web atau membagikannya.
- Kebijakan RLS saat ini mengizinkan semua pengguna terautentikasi mengelola semua data bersama. Cocok untuk tim kecil yang saling dipercaya, tetapi belum membatasi hak berdasarkan peran.
- Untuk operasional produksi, batasi pendaftaran akun (misalnya undangan admin), tambahkan peran admin/operator/teknisi, audit log, dan backup database berkala.
- Ekspor Excel/PDF mengikuti data dan filter bulan yang sedang dipilih.
- Saat ini aplikasi mengambil hingga 5.000 baris terbaru. Untuk data jauh lebih besar, perlu pagination.
- SLA menilai tepat waktu melalui centang manual pada form. Tanggal target dan tanggal selesai tersedia sebagai data pendukung, tetapi belum otomatis menentukan centang SLA.

## E. Kolom data
Nomor DO, Customer, Teknisi, Tanggal DO, Target Selesai, Tanggal Selesai, Status, Selesai Tepat Waktu, Bobot Produktivitas, Catatan.
