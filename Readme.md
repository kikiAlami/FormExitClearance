# Web Exit Clearance SSI

| File | Fungsi |
|---|---|
| `index.html` | Dashboard Umum, Form Exit Clearance, Login Akses, Dashboard Hak Akses, pembuat PDF |
| `Code.gs` | Backend Google Apps Script (sheet `Exit` dan `Akses`, penyimpanan berkas di Drive) |

## Alur
1. Pegawai mengisi **Form Exit Clearance** (bagian A dan B). Item 1 harus **Clear** dan wajib upload pernyataan PDF; **Tidak Clear** menonaktifkan tombol Kirim. Item 2 wajib upload bukti (semua format). Setelah **Kirim**, pengguna diarahkan ke https://webketerangankerja-ssi.vercel.app.
2. **PLM**, **IT**, dan **HCC** login lewat **Login Akses**. Tiap peran hanya bisa mengubah kolomnya sendiri (Clear / Tidak Clear). HCC juga melihat tautan berkas.
3. Jika PLM, IT, dan HCC semuanya **Clear**, tombol **PDF** muncul di **Dashboard Hak Akses khusus HCC**. Pegawai, PLM, IT, dan pengunjung Dashboard Umum tidak dapat melihat atau mengunduhnya. PDF memuat watermark logo SSI dan mengikuti template F.HCC-003 Rev - 00 (tanggal approval = tanggal PDF dibuat, tanda tangan Bayu Dwi Prasetyo).

## Pemasangan
1. Buat Google Spreadsheet baru, buka **Extensions > Apps Script**, tempel `Code.gs`, simpan.
2. Jalankan fungsi **`setup`** dan setujui izin. Sheet `Exit` dan `Akses` terbentuk. Ubah username dan password di sheet `Akses` (kolom Peran: `PLM`, `IT`, atau `HCC`).
3. **Deploy > New deployment > Web app**: Execute as **Me**, Who has access **Anyone**. Salin URL `/exec`.
4. Di `index.html` ganti `const API="GANTI_DENGAN_URL_WEB_APP"` dengan URL tersebut.
5. Unggah `index.html` ke Vercel (di root proyek).

Setelah mengubah `Code.gs`: **Deploy > Manage deployments > pensil > New version > Deploy** (URL tetap).

## Catatan
- Dashboard Umum menampilkan waktu, NIK, nama, jabatan, lokasi, dan status. Data lengkap untuk PDF hanya diberikan server kepada akun HCC setelah ketiga bagian Clear.
- Password di sheet `Akses` tersimpan sebagai teks: batasi akses sheet hanya untuk admin.
- Ukuran berkas dibatasi Apps Script (sekitar 50 MB per kiriman). PDF dibuat di browser dengan jsPDF (dimuat dari cdnjs, perlu internet).
