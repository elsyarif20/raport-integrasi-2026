# Raport Integrasi — Vercel dan Sites

Versi Vercel kini memakai antarmuka terbaru yang sama dengan Raport Pondok di Sites: navigasi di kiri, satu area kerja, rapor formal ringkas, akun massal dengan PIN otomatis, admin dari data guru, Excel akun, dan Ubah PIN saya.

## Data dan login

Frontend Vercel mengakses API pusat Sites melalui `api/raport.ts`. Siswa, nilai, penugasan, akun, dan PIN memakai database Sites yang sama; perubahan tersimpan langsung untuk kedua alamat aplikasi. Backend tetap memeriksa sesi dan kewenangan pada setiap permintaan.

Guru, wali kelas, dan admin tambahan masuk menggunakan nama dan PIN yang sama dengan Sites. Link pribadi dapat dibagikan dari masing-masing alamat. Sesi browser terpisah untuk setiap domain. Super Admin menggunakan tab **Super admin** di Vercel dengan pendaftaran dan login nama, email, serta password. Google OAuth untuk Super Admin sudah dinonaktifkan. Pendaftaran dibatasi ke dua email pemilik yang telah ditetapkan: `lionxmumtaz@gmail.com` dan `liyazsyarifuddin@gmail.com`. Password di-hash PBKDF2 dan tidak disimpan sebagai teks biasa. Admin tambahan, guru, dan wali kelas tetap menggunakan akun internal dengan PIN yang dibuat atau dikelola Super Admin.

Pendaftaran Super Admin hanya dilakukan sekali per email yang diizinkan. Setelah terdaftar, gunakan email dan password untuk masuk. Batas 10 admin tetap berlaku; akun Super Admin kedua dihitung setelah terdaftar.

## Keamanan koneksi

- API Vercel meneruskan hanya endpoint rapor yang ditentukan dan cookie sesi PIN/Google aplikasi. Header identitas ChatGPT, kredensial Vercel, serta cookie lain tidak diteruskan.
- Perubahan data hanya menerima Origin aplikasi yang sama. Ukuran body dan tipe berkas diperiksa sebelum diteruskan.
- `RAPORT_PROXY_KEY` adalah secret server 64 karakter heksadesimal yang sama pada Vercel dan runtime Sites. Tanda tangan HMAC dengan waktu kedaluwarsa menjaga identitas IP untuk pembatasan percobaan PIN; tanda tangan ini tidak memberikan hak akses akun.
- PIN tetap diperiksa, di-hash, dan disimpan oleh backend Sites. Secret dan database produksi tidak dimasukkan ke repositori atau frontend.
- OAuth Google menggunakan authorization code, PKCE S256, state dan nonce, serta validasi tanda tangan ID token Google (issuer, audience, expiry, email terverifikasi). Flow cookie dienkripsi dan kedaluwarsa 10 menit. ID token Google tidak disimpan atau dikirim ke browser.
- Pendaftaran dan sesi Google disimpan pada tabel D1 tambahan melalui RPC HMAC dengan hash body, batas waktu, dan pencegahan replay. Cookie Google acak 256 bit bersifat HttpOnly, Secure, SameSite=Lax; database menyimpan hash token dan sesi kedaluwarsa 8 jam. Logout dan pergantian metode login mencabut sesi sebelumnya.
- Backend Sites hanya menerima sesi Google melalui permintaan bridge yang ditandatangani. Login ChatGPT dan PIN di Sites tetap tersedia. Migrasi Google hanya menambahkan tabel, tanpa mengubah siswa, nilai, atau akun yang sudah ada.

## Pengembangan dan deployment

Gunakan Node.js 24:

```sh
npm ci --include=dev
npm run typecheck
npm test
npm run build
```

`npm run dev` menjalankan frontend Vite. Build menghasilkan `dist/`. Vercel menggunakan `vercel.json` di root dengan install command eksplisit, output `dist`, dan fungsi `api/raport.ts`.

Set `RAPORT_PROXY_KEY` pada environment Production Vercel dan runtime Sites, lalu deploy kedua layanan. Jangan mengganti key hanya di salah satu sisi. `GET /api/raport?action=bridge-status` memeriksa koneksi bertanda tangan tanpa menampilkan data akun. Browser tidak memerlukan akses langsung lintas domain.

Pengujian memakai data sintetis dan menjalankan alur PIN terhadap API bersama. Pengujian ZIP santri asli bersifat opsional bila fixture privat tidak tersedia. Tidak ada bypass login pengembangan.


## Neon PostgreSQL + Vercel deployment

The application API is served by the Vercel Functions in `api/` and now connects to Neon PostgreSQL through the Vercel Storage Integration. It no longer proxies data/authentication calls to the retired ChatGPT Sites backend.

### Required environment variables (Vercel Project → Settings → Environment Variables)

- `DATABASE_URL` — Neon pooled connection string. Vercel Neon Storage normally provisions this automatically.
- `RAPORT_PIN_BULK_KEY` — long random secret used to encrypt PIN-bulk operation results.
- `RAPORT_PROXY_KEY` — at least 32 random characters; used to authenticate the Google-admin RPC endpoint.
- `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` — only required when enabling Google OAuth Super Admin login.

Keep all values server-side; never add them to `VITE_*` variables or commit `.env` files.

### First database setup

Run locally or in a secure deployment shell after `DATABASE_URL` is set:

```bash
npm install
npm run db:migrate:neon
```

The idempotent schema is in `drizzle/neon-schema.sql`. It creates account/session/security tables and the JSON-backed student records table; it does not delete or overwrite student records.

### Important data migration note

The ZIP includes the app's source and database schema, not the historical production database records from the old ChatGPT Sites/D1 service. Existing records must be exported from that service and imported separately to preserve them. The workbook-derived student roster can be imported through the app's supported import workflow after validating class/year labels.

### Local development

```bash
npm install
npm run db:migrate:neon
npm run dev
```

The server-side API reads `DATABASE_URL` only. Neon credentials are never exposed to the browser bundle.

### Import roster from validated JSON

Keep the student roster file private and outside GitHub. After the schema is migrated, run:

```bash
npm install
DATABASE_URL='your-neon-connection-string' node --import tsx scripts/import-students-neon.mjs /path/to/raport_integrasi_2026_import_siswa_kelas_nilai.json
```

The importer maps the 16 workbook class codes to the application's existing class IDs, imports student identities and numeric scores only, and skips duplicate student IDs. It prints imported/skipped counts; review the academic year/semester labels in the source before importing.
