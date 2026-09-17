# 09. Feature Specification (Tambahan — V2: Multi-Format Upload)

## Feature List (Tambahan V2)

| ID | Feature | Priority | Status |
|---|---|---|---|
| F-005 | Multi-File Upload per Laporan | Must | Planned |
| F-006 | Tampilan Multi-Lampiran di Detail Laporan | Must | Planned |
| F-007 | Validasi Tipe & Ukuran File per Jenis | Must | Planned |
| F-008 | Hapus Lampiran Sebelum Submit | Should | Planned |

## Feature Details

### F-005 — Multi-File Upload per Laporan

**Objective:** Memungkinkan bendahara melampirkan lebih dari satu file (kombinasi gambar/PDF/Excel) dalam satu laporan mingguan.

**User:** Bendahara DKM

**Input:** Beberapa file sekaligus (dipilih lewat file picker multi-select atau drag-drop beberapa file), tanggal laporan, pengunggah

**Process:**
- Setiap file yang dipilih ditampilkan sebagai preview/list sebelum submit (agar bendahara bisa cek dulu)
- Saat submit, setiap file diunggah ke Supabase Storage secara individual
- Untuk setiap file yang berhasil, satu record `Attachment` dibuat, semuanya terhubung ke satu `Report` yang sama

**Output:** Satu laporan dengan banyak lampiran, semua tersimpan dan terhubung dengan benar

**Business Rules:**
- Minimal 1 file wajib ada (laporan tidak boleh kosong)
- Tidak ada batas maksimum jumlah file per laporan di V2 (bisa ditambah pembatasan nanti jika diperlukan)

**Acceptance Criteria:**
- [ ] Bisa memilih 3+ file sekaligus dalam satu form
- [ ] Bisa kombinasi tipe file berbeda dalam satu submit
- [ ] Semua file yang dipilih berhasil tersimpan sebagai lampiran terpisah, bukan tertimpa satu sama lain

---

### F-006 — Tampilan Multi-Lampiran di Detail Laporan

**Objective:** Menampilkan seluruh lampiran sebuah laporan dengan cara yang sesuai tipe filenya masing-masing.

**User:** Pengurus DKM

**Input:** Laporan yang dipilih dari Arsip/Cari

**Process:** Sistem mengambil semua `Attachment` yang terhubung ke `Report` tersebut, merender preview berbeda tergantung `fileType`

**Output:**
- Gambar → ditampilkan sebagai foto (bisa diperbesar)
- PDF → kartu dengan ikon PDF, nama file asli, tombol "Buka" (tab baru) dan "Unduh"
- Excel → kartu dengan ikon Excel, nama file asli, tombol "Unduh" (tidak ada preview langsung di V2)

**Business Rules:**
- Urutan tampilan default: berdasarkan `uploadedAt` (yang diunggah duluan tampil duluan), kecuali fitur reorder (Should Have) diimplementasi

**Acceptance Criteria:**
- [ ] Semua lampiran dari satu laporan tampil, tidak ada yang hilang/tertimpa
- [ ] Preview/ikon sesuai dengan tipe file masing-masing
- [ ] Tombol unduh berfungsi untuk semua tipe file

---

### F-007 — Validasi Tipe & Ukuran File per Jenis

**Objective:** Mencegah file yang tidak didukung atau terlalu besar merusak sistem atau membengkakkan storage.

**User:** Sistem (validasi otomatis)

**Business Rules:**
| Tipe File | Ekstensi Diterima | Ukuran Maksimum (usulan, bisa disesuaikan) |
|---|---|---|
| Gambar | .jpg, .jpeg, .png | 5 MB (sesuai V1) |
| PDF | .pdf | 10 MB |
| Excel | .xlsx, .xls | 5 MB |

**Acceptance Criteria:**
- [ ] File dengan ekstensi di luar daftar ditolak dengan pesan jelas ("Tipe file tidak didukung")
- [ ] File yang melebihi ukuran maksimum ditolak dengan pesan jelas menyebutkan batas ukurannya

---

### F-008 — Hapus Lampiran Sebelum Submit

**Objective:** Memberi kesempatan bendahara membatalkan salah satu file yang sudah dipilih sebelum submit final, tanpa perlu mengulang seluruh form.

**User:** Bendahara DKM

**Process:** Di daftar preview file yang sudah dipilih (sebelum submit), setiap item punya tombol "hapus" kecil

**Acceptance Criteria:**
- [ ] Klik hapus pada satu file menghilangkannya dari daftar, tanpa mempengaruhi file lain yang sudah dipilih
