# 13. Data Model (Revisi — Pivot Komprehensif)

> **Catatan revisi:** Menambahkan entity baru untuk mendukung visi V2-V5 (multi-format file, ekstraksi data, tracking donatur, multi-user). Entity `User` dan `Report` yang sudah ada di V1 tetap dipertahankan strukturnya sebisa mungkin, dengan penyesuaian relasi.

## Entities

### User (Pengurus DKM) — Direvisi untuk V5

| Field | Type | Required | Catatan |
|---|---|---|---|
| id | identifier | Yes | |
| name | text | Yes | |
| role | text (Bendahara 1 / Bendahara 2 / Pengurus / Admin) | Yes | |
| **username** | text, unique | Yes (baru) | Untuk login individual (V5) |
| **passwordHash** | text | Yes (baru) | Password di-hash, bukan plain text |
| **email** | text, unique | Optional (baru) | Untuk reset password/notifikasi |
| **isActive** | boolean, default true | Yes (baru) | Bendahara bisa berganti orang — akun lama dinonaktifkan, bukan dihapus (jaga riwayat siapa yang unggah apa) |

*(Field `username`/`passwordHash`/`email`/`isActive` baru dipakai mulai V5 — di V2-V4 masih boleh pakai auth sederhana yang sudah ada)*

### Report (Laporan Mingguan) — Direvisi untuk V2

| Field | Type | Required | Catatan |
|---|---|---|---|
| id | identifier | Yes | |
| reportDate | date | Yes | Tetap sama seperti V1 |
| year / month / weekOfMonth | number (auto) | Yes | Tetap sama seperti V1 |
| uploadedAt | timestamp | Yes | Tetap sama seperti V1 |
| uploadedById | reference ke User | Yes | Tetap sama seperti V1 |
| ~~photoUrl~~ | ~~file/image~~ | — | **DIHAPUS dari Report**, dipindah ke entity `Attachment` baru (satu Report kini bisa punya banyak Attachment) |

### Attachment (Lampiran File) — BARU untuk V2

Satu `Report` kini bisa memiliki banyak `Attachment` (gambar, PDF, atau Excel).

| Field | Type | Required | Catatan |
|---|---|---|---|
| id | identifier | Yes | |
| reportId | reference ke Report | Yes | |
| fileUrl | text | Yes | URL publik dari Supabase Storage |
| fileType | enum (image / pdf / excel) | Yes | Menentukan cara ekstraksi data di V3 |
| originalFileName | text | Yes | Nama file asli saat diunggah |
| fileSizeBytes | number | Yes | Untuk validasi ukuran maksimum |
| extractionStatus | enum (pending / processing / done / failed) | Yes (baru, untuk V3) | Status proses OCR/parsing |
| uploadedAt | timestamp | Yes | |

### Transaction (Data Transaksi Mentah) — BARU untuk V3

Hasil ekstraksi OCR (dari gambar) atau parsing (dari PDF/Excel) — data mentah yang bisa dianalisis di V4.

| Field | Type | Required | Catatan |
|---|---|---|---|
| id | identifier | Yes | |
| attachmentId | reference ke Attachment | Yes | Transaksi ini diekstrak dari lampiran mana |
| reportId | reference ke Report | Yes | Denormalisasi, mempermudah query tren per periode tanpa join berlapis |
| type | enum (pemasukan / pengeluaran) | Yes | |
| amount | decimal | Yes | Nominal |
| description | text | Optional | Keterangan transaksi, hasil OCR/parsing (bisa berantakan, perlu ditinjau) |
| transactionDate | date | Optional | Tanggal transaksi jika berhasil diekstrak (bisa beda dari reportDate) |
| donorId | reference ke Donor | Optional | Diisi jika transaksi teridentifikasi sebagai donasi dari donatur tertentu |
| isVerified | boolean, default false | Yes | Menandai apakah data hasil ekstraksi sudah dikonfirmasi manual oleh bendahara (OCR tidak selalu akurat) |
| rawExtractedText | text | Optional | Teks mentah hasil OCR sebelum diparse ke field terstruktur — untuk audit/debug |

### Donor (Donatur) — BARU untuk V4

| Field | Type | Required | Catatan |
|---|---|---|---|
| id | identifier | Yes | |
| name | text | Yes | |
| contact | text | Optional | Nomor HP/alamat, jika tersedia dari data laporan |
| totalContribution | decimal (computed/cached) | — | Bisa dihitung on-the-fly dari sum(Transaction), atau di-cache untuk performa — keputusan teknis di V4 |

## Relationships (Baru)

```
User
 ├── Report (satu user mengunggah banyak laporan)

Report
 ├── Attachment (satu laporan punya banyak lampiran file)
 └── Transaction (satu laporan punya banyak transaksi hasil ekstraksi)

Attachment
 └── Transaction (satu lampiran diekstrak jadi banyak transaksi)

Donor
 └── Transaction (satu donatur bisa muncul di banyak transaksi/laporan)
```

## Database Rules (Baru/Direvisi)

- Satu `Report` wajib punya minimal 1 `Attachment` (tidak boleh laporan kosong tanpa file)
- `Attachment.extractionStatus` dimulai dari `pending`, diproses asinkron (tidak blocking saat upload), diupdate ke `done`/`failed`
- `Transaction` yang `isVerified = false` **tidak** dihitung dalam kalkulasi tren/dashboard di V4, sampai dikonfirmasi manual — supaya data OCR yang salah tidak merusak laporan
- `Donor` dicocokkan berdasarkan nama (fuzzy matching sederhana di awal), bisa digabung manual oleh bendahara jika ada duplikat/typo

## Notes

- Perubahan terbesar dari V1: `Report` tidak lagi langsung menyimpan file, tapi jadi "wadah" untuk banyak `Attachment` dan `Transaction`
- Struktur ini disengaja modular per fase — V2 hanya butuh `Attachment`, V3 baru butuh `Transaction`, V4 baru butuh `Donor` — supaya tidak perlu migrasi besar ulang tiap fase, cukup tambah tabel baru
