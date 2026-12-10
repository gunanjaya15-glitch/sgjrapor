# SGJ-RAPOR — PKBM Sunan Gunung Jati Kota Cirebon

Aplikasi web E-Rapor Pendidikan Kesetaraan Kurikulum Merdeka (Paket A Fase A/B/C, Paket B Fase D, Paket C Fase E/F).

## Fitur Utama
- Impor & Ekspor Excel Biodata Siswa 18 kolom resmi dengan pemisahan tegas NISN & NIS.
- Penyimpanan permanen otomatis (IndexedDB + Persistent Storage + LocalStorage + Auto-Sync GitHub).
- Input Nilai & Capaian Kompetensi lengkap dengan Ekstrakurikuler, Absensi, dan Catatan Wali Kelas.
- Sampul (Cover) resmi PKBM Sunan Gunung Jati Kota Cirebon.
- Cetak 1 laman penuh proporsional untuk kertas **A4**, **F4 / Folio**, dan **Legal** berfont **Times New Roman** tanpa watermark Netlify.

## Deploy ke Netlify
1. Push `index.html` dan `netlify.toml` ke GitHub Repository.
2. Hubungkan repository di Netlify dengan Publish Directory `.` dan Build Command kosong.