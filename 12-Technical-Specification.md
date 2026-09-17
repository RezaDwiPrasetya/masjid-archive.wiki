# 12. Technical Specification (Revisi — Kondisi Produksi Aktual)

> **Catatan revisi:** Dokumen ini memperbarui Technical Specification versi awal (yang masih menyebut SQLite lokal & filesystem lokal untuk foto) agar sesuai kondisi nyata setelah deploy ke production. Perubahan besar: database pindah ke Vercel Postgres, file storage pindah ke Supabase Storage, keduanya BUKAN lagi SQLite/filesystem lokal seperti rencana awal prototype.

## Tech Stack (Diperbarui)

| Layer | Tools | Catatan |
|---|---|---|
| Frontend Framework | Next.js (App Router) | Tidak berubah dari V1 |
| UI Components | shadcn/ui | Tidak berubah |
| Styling | Tailwind CSS | Tidak berubah |
| Icons | Lucide Icons | Tidak berubah |
| **Database** | **Vercel Postgres** (native integration, diakses lewat Prisma) | **Berubah dari rencana awal (SQLite).** PostgreSQL sungguhan, cocok untuk lingkungan serverless Vercel (SQLite berbasis file tidak bisa dipakai di Vercel karena filesystem-nya read-only) |
| ORM | Prisma (v5.22.0, **di-pin**, jangan upgrade) | Tidak berubah; versi tetap dikunci karena Prisma v6+ memperkenalkan `prisma.config.ts` yang tidak kompatibel dengan setup ini |
| **File Storage (foto & lampiran laporan)** | **Supabase Storage** (bucket `report-photos`) | **Berubah dari rencana awal (filesystem lokal `/public/uploads/`).** Filesystem lokal tidak bisa dipakai di Vercel (serverless, read-only) — foto disimpan di object storage eksternal, `photoUrl` di database menyimpan URL publik dari Supabase |
| Hosting | Vercel | |
| Auth | Session cookie (`iron-session`), kredensial bersama dari environment variable | Tidak berubah dari V1 |

## Kenapa 2 Provider Berbeda (Database vs Storage)?

Ini keputusan arsitektur yang disengaja, bukan konfigurasi darurat yang belum sempat dirapikan:

- **Database (Vercel Postgres)** menyimpan data terstruktur (User, Report, dan nanti Attachment/Transaction/Donor di V2+) yang butuh query relasional (join, filter, agregasi)
- **File Storage (Supabase Storage)** menyimpan file besar (foto, nanti PDF/Excel) yang lebih efisien disimpan sebagai object storage, bukan sebagai data biner di dalam database

Ini pola **separation of concerns** yang umum dipakai di banyak aplikasi production (mirip pola: database di satu layanan, object storage di layanan lain seperti S3/Cloudinary). Tidak ada rencana untuk menyatukan keduanya kecuali muncul kebutuhan teknis nyata (misal limit tier gratis salah satu provider).

## Environment Variables (Diperbarui)

```
# Database (Vercel Postgres)
DATABASE_URL=

# File Storage (Supabase Storage)
SUPABASE_URL=
SUPABASE_SERVICE_ROLE_KEY=

# Auth
AUTH_USERNAME=
AUTH_PASSWORD=
SESSION_SECRET=
```

> `SUPABASE_SERVICE_ROLE_KEY` hanya boleh diakses di sisi server (API routes), tidak boleh diberi prefix `NEXT_PUBLIC_`, dan tidak boleh pernah dikirim ke client/browser.

## Build & Deployment Notes

- `package.json` scripts penting:
  ```json
  "build": "prisma generate && next build",
  "vercel-build": "prisma generate && next build",
  "postinstall": "prisma generate"
  ```
  *(Vercel meng-cache dependencies antar-deploy, sehingga `prisma generate` perlu dipaksa jalan ulang tiap build/install, jika tidak Prisma Client bisa jadi tidak sinkron dengan schema terbaru)*
- `generator client` di `schema.prisma` menambahkan `binaryTargets = ["native", "rhel-openssl-3.0.x"]` — diperlukan supaya Prisma Client punya binary yang kompatibel dengan runtime Linux di Vercel, tidak hanya binary untuk OS lokal developer (Windows)
- Halaman yang mengambil data live dari database (bukan halaman statis) perlu ditandai dengan dynamic export agar Next.js tidak mencoba melakukan static generation saat build (yang akan gagal karena butuh koneksi database saat itu)

## Prisma Schema (Kondisi Aktual)

```prisma
generator client {
  provider = "prisma-client-js"
  binaryTargets = ["native", "rhel-openssl-3.0.x"]
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}
```

*(Model `User` dan `Report` tidak berubah dari V1 — lihat 13-Data-Model.md untuk skema lengkap termasuk revisi V2+)*

## Catatan untuk V2 (Multi-Format Upload)

Dengan storage yang sekarang sudah berbasis Supabase Storage (bukan lagi filesystem lokal), fitur V2 (upload gambar/PDF/Excel) **tidak memerlukan migrasi storage tambahan** — bucket `report-photos` (atau bucket baru khusus lampiran jika ingin dipisah) sudah bisa menyimpan tipe file apa pun, tidak terbatas pada gambar. Perubahan yang diperlukan murni di sisi kode aplikasi (validasi tipe file, penyimpanan multi-`Attachment` per `Report`), bukan di sisi infrastruktur.
