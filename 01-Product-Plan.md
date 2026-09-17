# 01. Product Plan (Revisi — Pivot Komprehensif)

> **Catatan revisi:** Dokumen ini merevisi Product Plan versi awal (arsip visual sederhana) menjadi visi yang lebih komprehensif, berdasarkan arahan mentor setelah demo prototype MVP (Task 05). Perubahan filosofi utama: dari "jangan digitalkan pencatatan transaksi" menjadi "digitalkan dan olah data transaksi secara cerdas."

## Product Vision (Baru)

Mengubah arsip laporan keuangan masjid dari sekadar salinan visual pasif menjadi **platform manajemen keuangan masjid yang cerdas** — mampu membaca, mengekstrak, dan menganalisis data dari laporan yang diunggah (foto, PDF, Excel), sehingga pengurus tidak hanya menyimpan riwayat, tapi juga mendapatkan wawasan (tren, tracking donatur, visualisasi keuangan) tanpa perlu mencatat ulang data secara manual.

## Product Goal (Baru)

1. **Tetap mempertahankan** kemudahan alur kerja bendahara yang sudah terbukti di MVP (foto/unggah laporan tanpa mengubah cara pencatatan manual sehari-hari)
2. **Menambahkan lapisan kecerdasan**: sistem mengekstrak data mentah dari file yang diunggah (OCR untuk gambar, parsing untuk PDF/Excel), sehingga data laporan tidak lagi sekadar "gambar", tapi juga **data terstruktur** yang bisa diolah
3. **Menyediakan wawasan**: tren pemasukan/pengeluaran dari waktu ke waktu, tracking kontribusi donatur, visualisasi (grafik/dashboard)
4. **Mendukung banyak pengguna** dengan peran berbeda (bukan lagi 1 kredensial bersama), termasuk manajemen profil pengurus
5. Menjaga potensi **skalabilitas & monetisasi** — desain data & arsitektur mempertimbangkan kemungkinan dipakai lebih dari satu masjid di masa depan (multi-tenant), meski belum jadi prioritas fase awal

## Target User (Diperluas)

- **Bendahara** (primary — sama seperti sebelumnya): kini juga mendapat manfaat dari wawasan otomatis (tren, ringkasan), bukan cuma tempat penyimpanan
- **Pengurus DKM lain**: bisa melihat dashboard/tren tanpa harus menelusuri laporan satu-satu
- **(Potensial, jangka panjang)** Donatur/jemaah: kemungkinan akses terbatas untuk transparansi (belum masuk scope dekat)

## Problem (Diperluas)

Selain masalah awal (arsip fisik menumpuk, sulit dicari, berisiko hilang), ditemukan masalah lanjutan:
- Data di dalam laporan (angka pemasukan/pengeluaran, nama donatur) **tidak bisa dianalisis** karena masih berupa gambar/scan, bukan data terstruktur
- Pengurus tidak punya cara cepat melihat **tren** keuangan dari waktu ke waktu tanpa membuka & menjumlahkan laporan manual satu-satu
- Sistem kredensial bersama (1 akun untuk semua) tidak mencerminkan struktur organisasi yang sebenarnya (ada peran berbeda: Bendahara 1, Bendahara 2, Pengurus lain)

## Value Proposition (Baru)

Bendahara tetap bekerja seperti biasa (unggah foto/file laporan), tapi sistem sekarang **bekerja lebih keras di baliknya** — otomatis membaca angka dari laporan, menyimpannya sebagai data yang bisa dicari & dianalisis, dan menyajikan insight (tren, grafik, ringkasan donatur) yang sebelumnya harus dihitung manual atau tidak pernah dilakukan sama sekali.

## Strategi Peluncuran (Bertahap — Baru)

Mengingat besarnya lingkup baru ini, dikerjakan dalam fase, bukan sekaligus:

| Fase | Fokus | Status |
|---|---|---|
| **V1 (selesai)** | Arsip visual dasar: unggah foto, arsip per periode, cari, detail, auth sederhana | ✅ Selesai (Task 05) |
| **V2** | Dukungan multi-format file per laporan (gambar, PDF, Excel); satu laporan bisa punya beberapa lampiran | Berikutnya |
| **V3** | Ekstraksi data: OCR untuk gambar, parsing terstruktur untuk PDF/Excel → data mentah tersimpan di database | Menyusul |
| **V4** | Financial intelligence: tren keuangan, tracking donatur, visualisasi/dashboard | Menyusul |
| **V5** | Multi-user & manajemen peran: akun individual per pengurus, edit profil, role-based access | Menyusul |
| **V6 (opsional, jangka panjang)** | Multi-tenant — mendukung lebih dari satu masjid, potensi monetisasi | Belum diprioritaskan |

## Out of Scope (Direvisi)

- ~~Input transaksi terstruktur ke database~~ → **DIHAPUS**, ini sekarang justru jadi tujuan utama (via OCR/parsing)
- ~~Laporan otomatis/analitik keuangan~~ → **DIHAPUS**, ini sekarang V4
- Multi-masjid / multi-tenant → **tetap out of scope untuk fase dekat**, dipertimbangkan di V6
- Integrasi pembayaran online / donasi digital langsung → belum masuk scope manapun saat ini

## Success Metrics (Ditambahkan)

| Metric | Target |
|---|---|
| Akurasi ekstraksi data OCR/parsing | Dievaluasi di V3, target awal: cukup akurat untuk angka besar, koreksi manual tetap dimungkinkan |
| Adopsi fitur dashboard/tren oleh pengurus | Dievaluasi di V4 lewat user testing |
| Waktu pengurus mendapat insight keuangan | Berkurang signifikan dibanding menghitung manual |
