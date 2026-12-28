# SOP Deployment Aplikasi DIBGI

Dec 28, 2026 · @Dibgi\_Jakarta

Dua aplikasi dipasang di satu akun hosting cPanel lewat enam tahap. Kerjakan berurutan, dan jangan lanjut sebelum hasil tahap sebelumnya tercapai.

## Urutan kerja

| Tahap | Yang dikerjakan | Selesai bila |
| --- | --- | --- |
| 1. Persiapan | Backup, subdomain, PHP, database, email, SSL | Subdomain terbuka dengan HTTPS |
| 2. DIBGI Apps v1.4 | CRM, Kasir, dan AI Creator | Superadmin bisa login |
| 3. Ad Studio v1.5 | Studio iklan | Pemeriksaan server lulus |
| 4. Sambungan | OpenAI, n8n, WhatsApp | AI menjawab dan peringatan uji masuk |
| 5. Uji dan rilis | Uji penerimaan, lalu buka ke pelanggan | Semua uji lulus |
| 6. Pemeliharaan | Backup, pemantauan, pembaruan, rollback | Backup terbukti bisa dipulihkan |

| Aplikasi | File yang dipasang | Alamat | Folder di hosting |
| --- | --- | --- | --- |
| DIBGI Apps | `DIBGI_Apps_v1.4_CRM_Kasir_AICreator_AI.zip` | `appai.dibgi.id` | `dibgi-apps` |
| Ad Studio | `dibgi-ai-ad-studio-v1.5.zip` | `ads.dibgi.id` | `dibgi-ad-studio` |

Bila alamat atau nama folder diganti, ganti juga di semua langkah.

## Tools yang dipakai

Sebagian besar pekerjaan dilakukan di cPanel. Tidak perlu memasang program di laptop selain browser dan pengelola kata sandi.

| Tools | Dipakai untuk | Tahap | Wajib? |
| --- | --- | --- | --- |
| cPanel: Domains | Membuat subdomain dan Document Root | 1 | Ya |
| cPanel: MultiPHP Manager | Memilih PHP 8.3 | 1 | Ya |
| cPanel: MySQL Databases | Membuat database dan penggunanya | 1 | Ya |
| cPanel: Email Accounts | Membuat `noreply@dibgi.id` | 1 | Ya |
| cPanel: SSL/TLS Status | Memasang HTTPS dengan AutoSSL | 1 | Ya |
| cPanel: File Manager | Mengunggah ZIP dan mengisi pengaturan | 2, 3, 4 | Ya |
| cPanel: Terminal | Menjalankan perintah Ad Studio | 3, 4, 6 | Ya |
| cPanel: phpMyAdmin | Backup dan impor SQL saat pembaruan | 1, 6 | Ya |
| cPanel: Cron Jobs | Backup dan pemeriksaan otomatis | 3, 6 | Ya |
| OpenAI Platform | API key dan saldo AI | 4 | Ya, untuk fitur AI |
| n8n | Meneruskan peringatan ke WhatsApp | 4 | Opsional |
| Pengirim WhatsApp | Mengirim pesan dari n8n ke HP admin | 4 | Opsional |
| Google Chrome dan HP | Uji penerimaan | 5 | Ya |
| Pengelola kata sandi | Menyimpan sandi, API key, dan salinan `.env` | Semua | Ya |
| Layanan pemantau situs | Memberi tahu bila aplikasi mati | 6 | Disarankan |

### Aturan keamanan

- Jangan kirim kata sandi, API key, isi `.env`, `config.php`, atau `config.ai.php` lewat chat atau email.
- Pakai API key, database, dan kata sandi yang berbeda untuk setiap aplikasi.
- Aktifkan verifikasi dua langkah di akun cPanel, OpenAI, dan n8n.

## Tahap 1: Persiapan

1. **Backup.** Bila sudah ada versi lama, buka phpMyAdmin, pilih databasenya, lalu Export. Di File Manager, Compress folder aplikasinya. Unduh keduanya ke komputer.
2. **Unggah ZIP.** Di File Manager, buka folder utama akun (`/home/NAMAAKUN`), bukan `public_html`. Unggah kedua ZIP, lalu Extract.
3. **Rapikan nama folder.** Ubah `DIBGI_Apps_v1.4` menjadi `dibgi-apps`. Folder `dibgi-ad-studio` tidak perlu diubah.
4. **Subdomain.** Di Domains, buat dua subdomain dengan Document Root ini:
   - `appai.dibgi.id` ke `dibgi-apps/public`
   - `ads.dibgi.id` ke `dibgi-ad-studio/public`
5. **Versi PHP.** Di MultiPHP Manager, pilih PHP 8.3 untuk kedua subdomain.
6. **Ekstensi PHP.** Pastikan aktif: `pdo_mysql`, `mbstring`, `openssl`, `ctype`, `fileinfo`, `dom`, `xml`, `curl`, `intl`.
7. **Database.** Di MySQL Databases, buat dua database dan dua pengguna, satu pasang per aplikasi. Beri ALL PRIVILEGES. Simpan nama lengkapnya, biasanya berawalan nama akun.
8. **Email.** Di Email Accounts, buat `noreply@dibgi.id`. Catat server SMTP dan port-nya dari menu Connect Devices.
9. **SSL.** Di SSL/TLS Status, jalankan AutoSSL. Setelah berhasil, aktifkan Force HTTPS Redirect untuk kedua subdomain.

**Hasil:** `https://appai.dibgi.id` dan `https://ads.dibgi.id` terbuka tanpa peringatan keamanan. Pesan “belum dikonfigurasi” atau error 500 masih wajar di tahap ini.

## Tahap 2: Pasang DIBGI Apps v1.4

Langkah ini untuk pemasangan baru. Bila v1.3 atau versi lebih lama sudah berisi data, pakai langkah pembaruan di Tahap 6.

1. Di File Manager, pastikan folder `storage` dan `storage/uploads` berizin 750 atau 770. Jangan memakai 777.
2. Buka `https://appai.dibgi.id/install.php` di browser.
3. Isi data database aplikasi ini, nama usaha pemilik, dan akun superadmin. Kata sandinya minimal 14 karakter.
4. Tekan **Instal aplikasi** dan tunggu tulisan “Instalasi berhasil”.
5. Hapus file `public/install.php` lewat File Manager. Langkah ini wajib.
6. Login di `https://appai.dibgi.id/login.php`.
7. Buka menu **Klien**, lalu buat satu klien uji bernama “Toko Uji”. Centang CRM, Kasir, dan AI Creator.

**Hasil:** menu Klien dan **AI & saldo** tampil untuk superadmin, dan `install.php` tidak bisa dibuka lagi.

## Tahap 3: Pasang Ad Studio v1.5

1. Di File Manager, tampilkan file tersembunyi lewat Settings. Buka folder `dibgi-ad-studio`, lalu salin `.env.production.example` menjadi `.env`.
2. Isi `.env` sesuai tabel ini. Tulis kata sandi di antara tanda kutip.

| Baris | Isi |
| --- | --- |
| `APP_URL` | `https://ads.dibgi.id` |
| `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD` | Database aplikasi ini dari Tahap 1 |
| `MAIL_HOST`, `MAIL_USERNAME`, `MAIL_PASSWORD`, `MAIL_FROM_ADDRESS` | Akun `noreply@dibgi.id` |
| `ALERT_EMAIL` | Email admin DIBGI |
| `APP_DEBUG` | Tetap `false` |

3. Buka Terminal di cPanel, lalu jalankan:

```
cd ~/dibgi-ad-studio
chmod 600 .env
php artisan key:generate --force
php artisan migrate --force
php artisan config:cache && php artisan route:cache && php artisan view:cache
```

4. Buka `https://ads.dibgi.id/daftar`, buat akun admin DIBGI, lalu verifikasi emailnya.
5. Beri akun itu akses panel admin:

```
php artisan adstudio:admin EMAIL-ADMIN
```

6. Di Cron Jobs, tambahkan satu cron setiap menit (`* * * * *`):

```
cd ~/dibgi-ad-studio && php artisan schedule:run >/dev/null 2>&1
```

7. Buat backup pertama, lalu periksa server:

```
php artisan adstudio:backup
php artisan adstudio:periksa
```

**Hasil:** semua baris `adstudio:periksa` berstatus OK. Bila ada yang GAGAL, ikuti petunjuk di kolom Tindakan.

Setiap kali `.env` diubah, jalankan `php artisan config:cache`. Jangan mengganti `APP_KEY` setelah aplikasi dipakai.

## Tahap 4: Sambungkan OpenAI, n8n, dan WhatsApp

### OpenAI

1. Di `platform.openai.com`, buka Settings > Billing, lalu isi saldo. Mulai dari US$10.
2. Nyalakan auto-reload dan pasang batas bulanannya.
3. Buat dua API key: satu untuk DIBGI Apps, satu untuk Ad Studio.

### n8n dan WhatsApp

Lewati bagian ini bila peringatan lewat email sudah cukup.

1. Di n8n, buat workflow baru, pilih Import from File, lalu buka `docs/n8n/peringatan-admin.json` dari folder Ad Studio. Satu workflow cukup untuk kedua aplikasi.
2. Di node **Terima peringatan**, buat credential Header Auth. Name: `X-Dibgi-Secret`. Value: kata acak minimal 32 karakter.
3. Di node **Kirim WhatsApp**, ganti URL dengan alamat layanan pengirim WhatsApp yang tersambung ke nomor 0811-9730-0300. Tambahkan credential-nya, lalu samakan nama kolomnya dengan dokumentasi layanan itu.
4. Aktifkan workflow, lalu salin Production URL.

WhatsApp Business API resmi mewajibkan template yang disetujui Meta untuk pesan di luar 24 jam sejak admin terakhir menghubungi nomor pengirim ([dokumentasi Meta](https://developers.facebook.com/documentation/business-messaging/whatsapp/messages/send-messages)).

### Isi pengaturan di kedua aplikasi

| Isi | DIBGI Apps: `storage/config.ai.php` | Ad Studio: `.env` |
| --- | --- | --- |
| API key | `key` | `OPENAI_API_KEY` |
| Email admin | `email` | `ALERT_EMAIL` |
| Nomor WhatsApp admin, format 62... | `whatsapp` | `ALERT_WHATSAPP` |
| Production URL dari n8n | `webhook_url` | `ALERT_WEBHOOK_URL` |
| Kata acak dari n8n | `webhook_secret` | `ALERT_WEBHOOK_SECRET` |

Untuk DIBGI Apps, salin dulu `config.ai.contoh.php` menjadi `config.ai.php`, lalu atur izinnya ke 600.

### Uji sambungan

1. DIBGI Apps: buka menu **AI & saldo**, tekan **Uji AI**, lalu **Kirim peringatan uji**. Catat saldo OpenAI di halaman yang sama.
2. Ad Studio: jalankan perintah di bawah, lalu catat saldo di `https://ads.dibgi.id/admin`.

```
cd ~/dibgi-ad-studio
php artisan config:cache
php artisan adstudio:ai-tes
php artisan adstudio:alert-tes
```

**Hasil:** muncul “AI tersambung” di kedua aplikasi, dan pesan uji masuk ke email serta HP admin.

## Tahap 5: Uji penerimaan dan rilis

Satu uji yang gagal menahan rilis. Pakai data uji, bukan data pelanggan.

### DIBGI Apps

- [ ] Login 6 kali dengan sandi salah: muncul pesan terlalu banyak percobaan
- [ ] Admin Toko Uji login dan diminta mengganti sandi sementara
- [ ] CRM: tambah satu prospek
- [ ] Kasir: jual satu produk, stok berkurang, lalu batalkan dan stok kembali
- [ ] Dua kasir menjual stok terakhir bersamaan: hanya satu yang berhasil
- [ ] AI Creator: tekan **Buat dengan AI**, hasil muncul dan tercatat di **AI & saldo**
- [ ] Klien kedua tidak melihat data Toko Uji
- [ ] `https://appai.dibgi.id/storage/config.php` tidak bisa dibuka

### Ad Studio

- [ ] Daftar, verifikasi email, login, dan lupa kata sandi berhasil
- [ ] Satu proyek selesai dari tahap Kebutuhan sampai Evaluasi
- [ ] Tekan **Buat dengan AI**: tiga variasi muncul dan jatah berkurang 1
- [ ] Tulis “dijamin” di headline: statusnya BLOCKED
- [ ] Organisasi lain tidak bisa membuka proyek ini
- [ ] Akun pelanggan tidak bisa membuka `/admin`
- [ ] `https://ads.dibgi.id/.env` tidak bisa dibuka

### Sebelum dibuka ke pelanggan

- [ ] Semua uji di atas juga dicoba dari HP
- [ ] Kebijakan privasi menyebut data brief dan proyek diproses oleh OpenAI
- [ ] Klien dan akun uji dinonaktifkan
- [ ] Backup setelah pemasangan sudah diunduh ke luar hosting
- [ ] Penanggung jawab menyetujui rilis

## Tahap 6: Pemeliharaan, pembaruan, dan rollback

### Backup otomatis

Ad Studio sudah membuat backup sendiri setiap hari pukul 02.10 lewat cron Tahap 3. DIBGI Apps perlu cron terpisah:

1. Buat file `/home/NAMAAKUN/.dibgi-apps.cnf` berizin 600 dengan isi:

```
[mysqldump]
user=PENGGUNA_DATABASE
password="SANDI_DATABASE"
```

2. Buat folder `backup` di folder utama akun.
3. Di Cron Jobs, tambahkan jadwal setiap hari pukul 02.30 (`30 2 * * *`):

```
mysqldump --defaults-extra-file=$HOME/.dibgi-apps.cnf --single-transaction --no-tablespaces NAMA_DATABASE | gzip > $HOME/backup/apps_$(date +\%F).sql.gz
```

4. Besoknya, pastikan file backup ada dan ukurannya tidak 0.

### Jadwal rutin

| Kapan | Yang dikerjakan | Tools |
| --- | --- | --- |
| Setiap minggu | Unduh backup kedua aplikasi, `storage/uploads`, dan file pengaturan ke luar hosting | File Manager |
| Setiap minggu | Cocokkan saldo OpenAI dengan yang tercatat di kedua aplikasi | OpenAI, `/admin`, AI & saldo |
| Setiap bulan | Pulihkan satu backup ke database kosong dan periksa jumlah datanya | phpMyAdmin |
| Setiap bulan | Hapus backup DIBGI Apps yang lebih lama dari 30 hari | File Manager |
| Terus-menerus | Pantau `https://ads.dibgi.id/up` dan `https://appai.dibgi.id/login.php` | Layanan pemantau situs |

### Memperbarui DIBGI Apps

1. Backup database dan folder aplikasi.
2. Di phpMyAdmin, impor file `upgrade_...sql` sesuai versi lama, berurutan. Dari v1.3 cukup `upgrade_v1.3_ke_v1.4.sql`.
3. Extract versi baru ke folder sementara, lalu salin `app`, `public`, `database`, dan `docs` ke folder lama. Salin juga `storage/config.ai.contoh.php`.
4. Jangan menimpa `storage/config.php`, `storage/config.ai.php`, `storage/installed.lock`, dan `storage/uploads`.
5. Hapus `public/install.php`, lalu ulangi uji Tahap 5.

### Memperbarui Ad Studio

1. Jalankan `php artisan adstudio:backup`, lalu `php artisan down`.
2. Ubah nama folder menjadi `dibgi-ad-studio-lama`, lalu Extract versi baru.
3. Salin `.env` dan `storage/app/backups` dari folder lama. Tambahkan baris `.env` baru bila disebut di panduan versinya.
4. Jalankan:

```
cd ~/dibgi-ad-studio
php artisan migrate --force
php artisan config:cache && php artisan route:cache && php artisan view:cache
php artisan adstudio:periksa
```

5. Ulangi uji Tahap 5.

### Rollback bila pembaruan gagal

1. Kembalikan folder aplikasi versi lama.
2. Bila database ikut berubah, pulihkan backup yang dibuat sebelum pembaruan. Data yang masuk setelah backup itu akan hilang.
3. Untuk Ad Studio, jalankan `php artisan up` dan `php artisan config:cache`.
4. Uji login dan satu transaksi, lalu catat penyebab kegagalannya sebelum mencoba lagi.

### Masalah yang sering muncul

| Gejala | Periksa |
| --- | --- |
| Error 500 di Ad Studio | `storage/logs/laravel.log`, isi `.env`, dan versi PHP |
| “Aplikasi belum dikonfigurasi” di DIBGI Apps | Tahap 2 belum selesai, atau `storage/config.php` hilang |
| Email tidak masuk | Data SMTP, folder spam, lalu Email Deliverability di cPanel |
| AI gagal | Saldo dan API key di OpenAI, lalu ulangi uji sambungan |
| Error 504 setelah sekitar 60 detik | Minta hosting menaikkan batas waktu PHP ke 120 detik |
| WhatsApp tidak masuk | Tab Executions di n8n, lalu akun layanan pengirimnya |
