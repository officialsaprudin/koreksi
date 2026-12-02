# Koreksi & Absensi Kelas — Android Offline

Aplikasi Android 100% offline (tanpa izin internet) untuk:
- Kelola Kelas & Daftar Siswa (tambah satuan & impor Excel `.xlsx`/`.xls`/`.csv`)
- Absensi Kehadiran Siswa (`H / S / I / A` + keterangan & rekap kehadiran)
- Pengaturan Soal & Kunci + Nilai Harian Langsung (`0–100`)
- Template LJK A4 & Scan LJK lewat Kamera HP / Upload Foto
- Koreksi Manual, Rekap Penilaian, Rekap Gabungan Kelas, Analisis Butir Soal
- Ekspor Excel (`.xls`), CSV, Word (`.doc`), Cetak/Simpan PDF, dan Backup/Restore `.json`

## Cara Build APK Otomatis lewat GitHub Actions

1. Buat repository baru di GitHub (mis. `koreksi-absensi-android`).
2. Unggah **seluruh isi folder `koreksi-android/`** ke root repository tersebut (pastikan folder `.github/workflows/build-apk.yml` ikut terunggah), lalu push ke branch `main` atau `master`:
   ```bash
   cd koreksi-android
   git init
   git add .
   git commit -m "Initial Android offline app"
   git branch -M main
   git remote add origin https://github.com/USERNAME/REPO_ANDA.git
   git push -u origin main
   ```
3. Buka tab **Actions** di GitHub repository Anda. Workflow **Build Android APK** akan berjalan otomatis (atau klik **Run workflow** secara manual).
4. Setelah selesai (ikon centang hijau), buka run workflow tersebut → bagian **Artifacts** → unduh **`koreksi-absensi-kelas-debug-apk`**.
5. Ekstrak ZIP tersebut untuk mendapatkan `app-debug.apk`, lalu kirim ke HP Android dan pasang.
