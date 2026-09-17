# 10. MVP Scope (Revisi — V2: Multi-Format Upload)

> **Catatan revisi:** Dokumen ini menambahkan scope V2 di atas V1 (arsip visual dasar) yang sudah selesai. V2 fokus HANYA pada kemampuan menerima & menyimpan banyak jenis file per laporan — BELUM termasuk ekstraksi data (itu V3).

## V1 — Selesai (Referensi)

Unggah foto tunggal per laporan, arsip per periode, cari, detail, auth sederhana. (Lihat versi asli dokumen ini untuk detail lengkap.)

## V2 — Scope Baru: Multi-Format Upload

### MVP Objective (V2)

Membuktikan bahwa satu laporan mingguan bisa memiliki lebih dari satu lampiran file, dengan tipe file yang lebih beragam (gambar, PDF, Excel) — sebagai fondasi sebelum data di dalamnya bisa diekstrak (V3).

### Must Have (V2)

- Form Unggah mendukung **multi-file selection** (pilih beberapa file sekaligus, bukan cuma 1)
- Mendukung tipe file: **gambar** (jpg/png — sudah ada di V1), **PDF**, **Excel** (.xlsx)
- Validasi tipe file & ukuran maksimum per file (berbeda per tipe — PDF/Excel wajar lebih besar dari foto)
- Halaman Detail Laporan menampilkan **daftar semua lampiran** (bukan cuma 1 foto), dengan preview berbeda per tipe:
  - Gambar → preview langsung
  - PDF → ikon PDF + nama file + tombol buka/unduh
  - Excel → ikon Excel + nama file + tombol unduh
- Tombol **hapus lampiran individual** dari sebuah laporan (sebelum submit final — belum termasuk edit setelah tersimpan)

### Should Have (V2)

- Reorder/urutan tampilan lampiran (misal: tarik-lepas urutan file)
- Indikator progres upload per file saat multi-file sedang diunggah

### Could Have (V2)

- Preview thumbnail untuk halaman pertama PDF (bukan cuma ikon generik)

### Not Now (tetap di luar scope V2 — ini scope V3+)

- **Ekstraksi data dari file** (OCR/parsing) — ini scope V3, V2 hanya menyimpan file mentah
- Analitik/tren/dashboard — scope V4
- Multi-user/role — scope V5

### MVP Core Flow (V2)

Bendahara membuka form Unggah → memilih beberapa file sekaligus (kombinasi gambar/PDF/Excel) → mengisi tanggal laporan → submit → seluruh file tersimpan sebagai lampiran-lampiran yang terhubung ke satu laporan → pengurus lain membuka Detail Laporan dan melihat semua lampiran itu, bisa membuka/mengunduh masing-masing.

### MVP Success Criteria (V2)

- [ ] Bendahara berhasil mengunggah 1 laporan dengan kombinasi minimal 2 tipe file berbeda (misal: 1 foto + 1 PDF) dalam sekali submit
- [ ] Semua lampiran tersimpan dan bisa diakses kembali dari halaman Detail Laporan
- [ ] Validasi menolak tipe file yang tidak didukung (misal .docx, .zip) dengan pesan error yang jelas
