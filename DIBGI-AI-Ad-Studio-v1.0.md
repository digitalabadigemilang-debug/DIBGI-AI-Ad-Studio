# DIBGI AI Ad Studio v1.5

Dibuat 28 Des 2026, melanjutkan obrolan ChatGPT "framework iklan memengaruhi minat audience" (DIBGI-APCF, PRD, checklist Tahap 1). Paket terbaru: `dibgi-ai-ad-studio-v1.5.zip` (dikirim di chat, tidak tersimpan di project). SOP cPanel dan ERD ada di folder `docs/` dalam ZIP.

## KEPUTUSAN PEMILIK (28 Des 2026): paket dan harga
| Paket | Harga/bulan | User | Tambah user | Usaha | Proyek baru/bulan | Pembeda |
|---|---|---|---|---|---|---|
| Starter | Rp99.000 | 2 | tidak bisa | 1 | 5 | Peran Owner & Editor, tanpa alur persetujuan |
| Bisnis | Rp399.000 | 10 | Rp35.000 | 5 | 30 | 5 peran, persetujuan, riwayat 90 hari, laporan Excel/PDF |
| Korporat | Rp999.000 | 30 | Rp25.000 | 20 | tanpa batas | + riwayat penuh, laporan gabungan. Agensi masuk paket ini |

- **AI memakai API key DIBGI** (OpenAI gpt-6-luna, teks saja). Jatah permintaan AI/bulan per pelanggan: Starter 200, Bisnis 1.000, Korporat 2.500 (disetujui 28 Des 2026). Uji coba 50 (pilihan Claude, belum dikonfirmasi). Perkiraan ±Rp51 per permintaan materi. Tambahan jatah diatur admin di `/admin`; harganya belum diputuskan. Pelanggan bertambah: cukup tambah saldo di platform.openai.com.
- Fitur inti dan keamanan ada di semua paket. Uji coba 14 hari dengan fitur Bisnis, sekali per pengguna.
- User = anggota aktif + undangan belum diterima, dihitung per akun pelanggan (gabungan semua organisasinya).
- Paket habis/turun: data tidak dihapus, hanya bisa dilihat.
- **Produk tetap TERPISAH dari DIBGI AI Creator** (keputusan 28 Des 2026), karena promosi dan pendekatannya berbeda.
- Harga AI Creator turun menjadi Rp99.000 (dikonfirmasi 28 Des 2026). Rincian di `DIBGI-AI-Creator.md` bagian 3.

## Teknologi
Laravel 13.49, PHP 8.3+, MySQL 8.0.16+. Blade + CSS sendiri supaya tidak butuh Node.js. Folder `vendor` disertakan. 32 tabel.

## Alur
Usaha & produk → audience → strategi (8 formula, skor + alasan) → persetujuan → 3 variasi (masalah, manfaat, bukti; isi & CTA sama) → cek PASS/NEEDS_REVISION/BLOCKED → persetujuan → rencana uji → input hasil harian → KPI & kesimpulan → laporan.

**Tahap SDLC (v1.4, permintaan pemilik 28 Des 2026):** Kebutuhan → Analisis → Rancangan → Pembuatan → Pengujian → Tayang → Evaluasi, tampil di setiap proyek. Metode yang sama ada di skill Claude `sdlc-iklan`.

## Keputusan teknis
- Peta Kesesuaian (masalah, kebutuhan, cara kerja, bukti, pesan, adegan) wajib disimpan sebelum strategi diajukan (`ad_strategies.message_map`), dan menjadi dasar templat serta prompt AI CP-001 dan AN-001.
- Halaman Pengujian mencocokkan kata (bukan makna) di hook, teks utama, prompt gambar, dan prompt video. Hasil "Perlu dicek" hanya penanda dan tidak menahan persetujuan. Gambar/video jadi dicek manual.
- Isolasi: keanggotaan dicek tiap request + scope query + FK gabungan `(organization_id, induk_id)`.
- `accounts` = pemegang paket; `subscriptions` = riwayat pembayaran. Harga dan batas di `config/adstudio.php` → `plans`.
- Aktivasi paket manual oleh admin DIBGI di `/admin` (akses lewat `php artisan adstudio:admin EMAIL`). Pemesanan lewat WhatsApp 0857-1450-1100.
- Tombol "Buat dengan AI" (audience, materi, analisis) lewat OpenAI Responses API; key di `.env`, jatah dan biaya dicatat di `ai_usages`; permintaan gagal tidak memakan jatah. Cara salin prompt tetap ada sebagai cadangan.
- **Peringatan admin (v1.5, keputusan pemilik 28 Des 2026):** lewat email dan WhatsApp admin (n8n), pelanggan tidak melihatnya. Pemicu: saldo OpenAI tinggal 30%/10%/habis, jatah pelanggan habis, AI gagal. Saldo dicatat manual di `/admin` (tabel `ai_balances`), sisanya perkiraan; pemakaian aplikasi lain di akun OpenAI yang sama tidak terhitung. Workflow: `docs/n8n/peringatan-admin.json`; uji: `php artisan adstudio:alert-tes`.
- Pemenang uji baru disebut bila tiap variasi punya minimal 20 kejadian, hari minimum tercapai, dan selisihnya lolos uji statistik.
- Skor formula adalah aturan kerja, belum terbukti ilmiah.
- `adstudio:backup` harian dan `adstudio:periksa` (23 pemeriksaan + email).

## Checklist Tahap 1: 126 dari 145 selesai
Lembar kerja: https://claude.ai/artifact/VAMZAb6LY8Lc6GgAJZtRxj
Sisa 19 butir (106, 107, 128–144) hanya bisa ditutup di hosting. 18 sudah lulus gladi HTTPS (v1.1); nomor 130 (GitHub) belum dicoba.

## Status
- [x] 82 uji otomatis lulus di SQLite dan MySQL 8.0; pembaruan v1.4 → v1.5 dan klik AI bersamaan sudah diuji; workflow peringatan diuji di n8n 1.123 dengan pengirim WA tiruan
- [ ] n8n: sambungkan node Kirim WhatsApp ke pengirim WA asli, isi ALERT_* di `.env`
- [ ] AI baru diuji dengan server tiruan sesuai dokumentasi OpenAI; uji sungguhan dengan `php artisan adstudio:ai-tes` setelah key dipasang
- [ ] Kebijakan privasi: sebutkan data proyek diproses OpenAI
- [x] Hosting punya PHP 8.3 dan menu Terminal (konfirmasi pemilik 28 Des 2026), jadi dipasang lewat Terminal
- [ ] Pasang di hosting cPanel, SMTP, uji penerimaan 13 langkah
- [ ] Isi data asli Laundry, Tanur, Coway, ERP Pro (data contoh berasal dari rancangan, belum dicek)
- [ ] Belum ada: pembayaran online, pembuatan gambar/video, API Meta/TikTok
- [ ] KEPUTUSAN PEMILIK: subdomain (contoh di SOP: ads.dibgi.id)
