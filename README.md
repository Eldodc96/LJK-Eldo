# Scan LJK

Aplikasi koreksi LJK pilihan ganda dengan kamera HP. Berjalan **offline**: tidak perlu internet, tidak perlu akun, dan semua data tersimpan di perangkat masing-masing.

Fitur:
- Cetak LJK: 1 per A4, atau 2 per A4 lanskap (hemat kertas)
- 1–99 paket soal, nomor paket diisi mahasiswa atau sudah tercetak
- Import kunci semua paket dari Excel
- Scan dengan kamera langsung (otomatis) atau foto/galeri (bisa banyak sekaligus)
- Koreksi manual dengan mengetuk bulatan
- Gabung hasil scan dari beberapa asisten
- Ekspor Excel (nilai, jawaban, analisis butir) dan rekap nilai Word siap tanda tangan

---

## 1. Unggah ke GitHub Pages (sekali saja, ±10 menit)

1. Masuk ke **github.com** (buat akun bila belum punya).
2. Klik **New repository** → beri nama `scan-ljk` → pilih **Public** → **Create repository**.
3. Klik **uploading an existing file**, lalu seret **semua file di folder ini**:
   `index.html`, `sw.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `README.md`.
   Klik **Commit changes**.
4. Buka **Settings → Pages**. Pada *Build and deployment*, pilih **Deploy from a branch**, branch **main**, folder **/ (root)**, lalu **Save**.
5. Tunggu 1–2 menit. Alamat aplikasi akan tampil di halaman itu, misalnya
   `https://NAMA-AKUN.github.io/scan-ljk/`

> Repositori GitHub Pages gratis bersifat publik. **Jangan unggah file kunci jawaban atau nilai mahasiswa ke repositori.** Kunci dan nilai cukup ada di HP/laptop masing-masing.

## 2. Pasang di HP (dosen dan setiap asisten)

1. Buka alamat aplikasi di **Chrome** (perlu internet sekali ini saja).
2. Ketuk menu **⋮** → **Tambahkan ke layar utama** / **Instal aplikasi**.
3. Setelah itu aplikasi bisa dibuka dari ikon **Scan LJK**, termasuk tanpa internet.
4. Saat pertama memakai kamera, izinkan akses kamera.

## 3. Alur memeriksa bersama asisten

| Langkah | Dosen | Asisten |
|---|---|---|
| Siapkan | Tab **Ujian**: isi nama ujian, digit NIM, nama pemindai. Tab **Kunci** → **Import Excel / CSV**. | Sama: buat ujian, **digit NIM sama dengan LJK**, isi nama pemindai, import file kunci Excel yang sama. |
| Periksa | Tab **Scan** → foto LJK → **Simpan** | Sama |
| Kumpulkan | — | Tab **Ujian** → **Ekspor hasil scan (.json)** → kirim file ke dosen (WhatsApp, dsb.) |
| Gabung | Tab **Ujian** atau **Hasil** → **Impor hasil asisten (.json)**, boleh pilih banyak file | — |
| Rekap | Tab **Hasil** → **Unduh Word (.docx)** atau **Unduh Excel (.xlsx)** | — |

Catatan:
- Lembar yang sama tidak terhitung dua kali walaupun file diimpor ulang.
- Bila satu NIM di-scan oleh dua orang, keduanya diberi tanda **NIM ganda**. Hapus salah satunya lewat tombol **Ubah**.
- Nilai selalu dihitung dengan kunci di perangkat dosen.
- Daftar mahasiswa (NIM + nama) bisa ditempel dari Excel di tab **Ujian**, supaya nama muncul otomatis di rekap.

## 4. Menjaga data

- Data tersimpan di penyimpanan browser HP/laptop. Jangan **hapus data situs/cache Chrome** sebelum hasil diekspor.
- Unduh cadangan secara berkala: tab **Ujian** → **Unduh cadangan (.json)**.

## 5. Memperbarui aplikasi

Unggah `index.html` versi baru (menimpa file lama). Di `sw.js`, ganti `scan-ljk-v1` menjadi `scan-ljk-v2` (dan seterusnya), lalu unggah juga. HP akan memakai versi baru saat aplikasi dibuka dengan internet.
