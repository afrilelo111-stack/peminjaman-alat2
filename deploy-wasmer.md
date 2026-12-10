# Panduan Deploy Wasmer (Peminjaman Alat 3.0)

> Disiapkan otomatis (Tahap 5). **Belum dideploy.** Jangan jalankan `migrate:fresh` / `db:wipe`.

## 1) File yang disiapkan
- `wasmer.toml` : runtime PHP Wasmer (`php/php=8.3.4`), mount `/app=.`, start `php -S localhost:8080 -t /app/public` (sesuai pola resmi Wasmer).
- `app.yaml` : config Wasmer Edge (owner=`Wasmer`, name=`peminjaman-alat`, single_concurrency, region `fr-roub1`, managed MySQL, volume upload `/app/storage/app/public`).
- `config/wasmer/php.ini` : setting PHP dasar.
- `public/build/*` : hasil `npm ci && npm run build` (Vite). `.gitignore` sudah disesuaikan agar `public/build` bisa ikut dipublish (sesuai izin).

## 2) Sebelum deploy (wajib)
1. Pastikan akun Wasmer `Wasmer` benar dan punya akses (login CLI / dashboard).
2. Pastikan repo GitHub `afrilelo111-stack/peminjaman-alat2` branch `main` berisi file config di atas + `public/build`.
3. **JANGAN commit `.env` / secret.**

## 3) Secrets / Environment Variables (Dashboard Wasmer / `wasmer app secrets create`)
Wajib:
- `APP_KEY` = `base64:...` (generate aman; jangan tampilkan di log)
- `DB_DATABASE` = **nilai yang sama dengan `DB_NAME` yang diinject Wasmer Managed MySQL** (Laravel pakai `DB_DATABASE`, Wasmer inject `DB_NAME`)

Sudah ada di `app.yaml` (non-rahasia): APP_NAME/ENV/DEBUG/URL, LOG_*, SESSION_*/CACHE_*/QUEUE_*/FILESYSTEM_*, DB_CONNECTION.

Diinject otomatis oleh Wasmer Managed DB: `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USERNAME`, `DB_PASSWORD`.

## 4) Deploy (manual, aman)
Opsi A - dari dashboard Wasmer (GitHub): hubungkan repo+branch `main`, deploy.
Opsi B - dari CLI (setelah login):
```bash
wasmer login
# dari root repo yang berisi wasmer.toml + app.yaml
wasmer deploy
```

## 5) Setelah deploy pertama (sekali, hati-hati)
Jalankan migrasi (bukan fresh/wipe) pada environment app:
```bash
php artisan migrate --force
```
Jika butuh storage link untuk public disk:
```bash
php artisan storage:link
```
Catatan: di runtime Wasmer/WASI symlink bisa berbeda; verifikasi akses `/storage/...` untuk upload.

## 6) Uji
- Buka URL publik HTTPS (`APP_URL`).
- Login admin/petugas/user, dashboard, CRUD alat/kategori, pengajuan/approve peminjaman, pengembalian + upload bukti, export laporan, cek CSS/JS.

## 7) Risiko yang perlu dipantau
- TLS MySQL managed DB (private CA) bisa butuh penyesuaian PDO SSL.
- `php/php:8.3.4` Wasmer harus punya ekstensi pdo_mysql/gd/zip/mbstring/fileinfo/openssl.
- Volume hanya mount `/app/storage/app/public` (upload). Log/cache/view framework non-persisten.
- Jika nama app/owner ditolak, sesuaikan `app.yaml` (nama harus slug lowercase).
