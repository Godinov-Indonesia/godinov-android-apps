# Godinov POS — Android Releases

Repository resmi distribusi aplikasi Android untuk **OS-GODINOV**, sebuah ekosistem POS dan ERP berbasis SaaS dengan arsitektur **Offline-First dan Multi-Tenant**.

Repository ini digunakan khusus untuk menyediakan file instalasi Android (`.apk`) melalui GitHub Releases. Source code dan pengembangan aplikasi dikelola secara terpisah.

## 📦 Daftar Aplikasi

| Aplikasi | Platform | Deskripsi |
|---|---|---|
| **Godinov POS** | Android | Aplikasi kasir untuk transaksi penjualan, operasional outlet, dan manajemen pesanan. |
| **Godinov Stock Opname** | Android | Aplikasi mobile untuk penghitungan fisik inventaris dan rekonsiliasi stok. |

## 📥 Download Aplikasi

Seluruh file instalasi tersedia melalui halaman **GitHub Releases**.

- **Godinov POS:** [Lihat Releases](../../releases)
- **Godinov Stock Opname:** [Lihat Releases](../../releases)

Pilih versi aplikasi yang dibutuhkan, kemudian unduh file `.apk` pada bagian *Assets*.

> Gunakan versi terbaru yang tersedia kecuali terdapat instruksi khusus dari tim Godinov.

## 📱 Panduan Instalasi

1. Buka halaman Releases.
2. Pilih aplikasi dan versi yang ingin diunduh.
3. Unduh file APK pada bagian **Assets**.
4. Buka file APK pada perangkat Android.
5. Jika diminta, aktifkan izin **Install unknown apps** untuk browser atau file manager yang digunakan.
6. Lanjutkan proses instalasi.

**Persyaratan:** Perangkat Android yang kompatibel dengan versi aplikasi yang diunduh.

## 🔄 Riwayat Versi

Setiap pembaruan aplikasi diterbitkan sebagai GitHub Release dengan versioning tersendiri.

Format penamaan versi:

- `v1.0.0` — Godinov POS
- `so-v1.0.0` — Godinov Stock Opname

Setiap release dapat memuat:
- File APK terbaru.
- Nomor versi aplikasi.
- Catatan pembaruan (*Release Notes*).
- Perbaikan bug dan peningkatan fitur.

Versi sebelumnya tetap tersedia untuk kebutuhan kompatibilitas dan rollback.

## 🏗️ Tentang OS-GODINOV

OS-GODINOV merupakan sistem POS dan ERP SaaS multi-tenant yang dirancang dengan pendekatan Offline-First.

Ekosistem utamanya terdiri dari:

1. **Backend:** Go 1.26.1, PostgreSQL 17, REST API, dan PASETO v4 local.
2. **Admin Dashboard:** Next.js, React 19, dan TailwindCSS.
3. **POS Mobile:** Flutter, Drift/SQLite, dan background synchronization.
4. **Stock Opname Mobile:** Flutter dengan collaborative blind counting dan barcode scanning.
5. **Landing Page:** Website pemasaran dan informasi produk.

## ⚠️ Catatan

- Repository ini hanya menyediakan file distribusi aplikasi Android.
- Source code tidak disimpan di repository ini.
- Pastikan mengunduh APK dari halaman Releases resmi repository ini.
- Jangan memasang APK dari sumber tidak dikenal.
- Koneksi internet diperlukan untuk sinkronisasi dan fitur yang membutuhkan akses backend, tetapi operasional POS dirancang tetap berjalan secara offline.

## 🏢 Godinov Indonesia

**Moving Towards Professional Results.**

Website: [Godinov Indonesia](https://godinov.id)

© 2026 Godinov Indonesia. All rights reserved.
