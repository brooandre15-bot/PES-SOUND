# PES Soundtrack (APK)

Aplikasi Android untuk mengubah MP3 menjadi ADX, mengemasnya jadi `dt02.img`, dan mengganti judul + band lagu di `pes2013.exe`. Semua diproses di HP, tanpa internet.

## Cara bikin APK lewat GitHub (tanpa Android Studio)

1. Buat repository baru di GitHub.
2. Ekstrak zip ini, lalu upload **semua isinya** ke repository: **Add file → Upload files**, seret seluruh isi folder (termasuk folder `.github`), lalu **Commit changes**.
3. Buka tab **Actions**. Workflow **Build APK** jalan sendiri (kalau tidak, pilih **Build APK → Run workflow**). Tunggu 3–5 menit sampai ada centang hijau.
4. Klik run yang selesai, scroll ke **Artifacts**, unduh **PES-Soundtrack-APK**. Ekstrak zip-nya, di dalamnya ada `app-debug.apk`.
5. Pasang `app-debug.apk` di HP (izinkan "Install dari sumber tidak dikenal" bila diminta). Android 10 ke atas.

### Kalau folder `.github` tidak ikut terupload (sering terjadi dari HP)
Di GitHub: **Add file → Create new file**, isi nama file dengan `.github/workflows/build-apk.yml`, lalu tempel isi file `build-apk.yml` yang ada di root zip ini. Commit.

## Cara pakai aplikasi
1. Pilih `pes2013.exe` (untuk judul dan band).
2. **Import banyak MP3**: judul dan band terisi otomatis dari tag MP3 (atau nama file). Bisa diedit.
3. **Buat dt02.img** lalu **Patch pes2013.exe**, tekan **Simpan**. File masuk ke folder `Download/PES Soundtrack`.
4. Backup file asli game, lalu timpa `dt02.img` dan `pes2013.exe` dengan hasilnya.
