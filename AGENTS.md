# AGENTS.md — Lintas Space Project Guardrails

## 1. Identitas & Prioritas Proyek
- **Proyek:** Lintas Space (Coffee Shop / UMKM — Cilegon, Banten).
- **Prioritas Implementasi:** Aplikasi Internal Android lebih dulu (`DEC-003A`), baru Website Pelanggan.
- **Status Baseline:** Tahap 2 v1.5 (`APPROVED`, belum `FINAL` sampai PoC & validasi teknis lulus).

## 2. Tech Stack Wajib (Dilarang Mengganti Tanpa Persetujuan)
- **Android Internal (`DEC-001`, `DEC-013`):** Native Android (Kotlin, Gradle, Jetpack Compose). Satu codebase adaptif (portrait & landscape) untuk tablet kasir dan HP pemilik. **DILARANG menggunakan Flutter/Dart (`DEPRECATED`).**
- **Website Pelanggan (`DEC-014`):** Next.js, TypeScript, React, Tailwind CSS.
- **Backend & DB (`DEC-015`):** Supabase Cloud, PostgreSQL, Supabase Auth, Supabase Storage, dengan **Row Level Security (RLS) least privilege**.
- **Pembagian Backend (`DEC-005`):**
  - *Next.js Route Handlers:* API pemesanan, komunikasi website pelanggan, pengambilan data website.
  - *Supabase Edge Functions:* Webhook DANA QRIS, verifikasi pembayaran, dan integrasi eksternal.
  - Perubahan status pembayaran/pesanan **wajib divalidasi di sisi database/server**.
- **Pembayaran (`DEC-002`):** DANA QRIS Acquirer API (dilarang ganti provider).
- **Hosting Web (`DEC-004`):** Cloudflare Workers + OpenNext (wajib lulus PoC; fallback: Vercel jika PoC gagal).
- **Infra & Rilis (`DEC-016`, `DEC-022`):** GitHub private monorepo, 3 environment (Dev, Staging, Prod). Rilis Android MVP format **APK** (Dev/Staging via Firebase App Distribution; Prod via GitHub Releases).
- **Layanan Pendukung MVP (`DEC-017`):** Aktifkan Firebase Crashlytics & FCM lebih dulu. Resend & WhatsApp Cloud API ditunda ke tahap berikutnya.

## 3. Aturan Bisnis & Operasional Inti (Wajib Dipatuhi)
- **Akses MVP (`DEC-006A`):** 1 akun operasional bersama.
- **Alur Meja QR (`DEC-007`):**
  - Guest order tanpa login via QR permanen *opaque*.
  - 1 meja = 1 sesi aktif; bisa multi-pesanan per sesi; bayar per pesanan (tunai/QRIS).
  - Pembayaran **wajib terverifikasi server** sebelum masuk antrean produksi.
  - **Timer 30 detik:** dimulai saat pelanggan menekan *Konfirmasi Pesanan*; boleh diubah selama 30 detik; terkunci permanen setelah 30 detik.
- **Staf & Antrean (`DEC-010`, `DEC-020`):**
  - Layar kasir dan barista terpisah; antrean produksi **FIFO**.
  - Override prioritas hanya oleh pemilik secara manual (wajib catat nama pemilik + alasan); staf dilarang override.
  - Penutupan meja dilakukan **manual** setelah fisik meja kosong (bukan otomatis).
  - Dine-in diantar ke meja; kasir bisa memproses takeaway; menu habis tetap tampil di website dengan status tidak tersedia.
- **Inventaris & Keuangan (`DEC-011`, `DEC-021`):** Stok masuk/keluar/waste manual, peringatan stok minimum, FEFO/batch, pemisahan angka aktual/perhitungan/estimasi, perhitungan COGS, dan ekspor laporan PDF.

## 4. Batas Tegas MVP — DILARANG DIBANGUN SAAT INI
- Akun individual untuk 3 pemilik (`DEC-006B` — Ditunda).
- Pemesanan takeaway via website pelanggan (`DEC-008A` — Coming Soon).
- Pengurangan stok otomatis berbasis resep (`DEC-008A` — Coming Soon).
- Fitur promosi/diskon (`DEC-008B` — Ditunda).
- Modul saldo kas otomatis (`DEC-008C` — Dikecualikan dari MVP).
- Ulasan pelanggan & tanggapan pemilik (`DEC-023` — Digeser ke pasca-MVP).
- Agent tambahan di luar UI/UX Designer Agent (`DEC-003B`, `DEC-018`).

## 5. Aturan Keamanan & Kode
- **Zero Hardcoded Secrets (`DEC-026`):** Jangan pernah menaruh API key, signing key, atau kredensial di source code. Pisahkan env Dev/Staging/Prod.
- **Migrasi DB (`DEC-012`):** Semua migrasi SQL dikelola via GitHub dan diuji di Staging sebelum Production.
- **Verifikasi:** Jangan mengklaim fitur/integrasi selesai tanpa bukti uji aktual (`UNK-011`).
