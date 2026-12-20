# FastEdit — Text & Code Editor Ringan untuk Android

Project Android native (Kotlin + Material 3) yang terinspirasi dari **QuickEdit**: cepat, responsif, mendukung banyak bahasa/format kode, serta tema gelap & terang.

## Fitur Utama
- **Multi-Tab Editor**: Buka dan kelola banyak file sekaligus.
- **Line Numbers Gutter**: Nomor baris terintegrasi di dalam `LineNumberEditText` (ringan tanpa lag sinkronisasi scroll).
- **Syntax Highlighting (16+ Bahasa & Format)**:
  Kotlin, Java, Python, JavaScript, TypeScript, HTML, CSS/SCSS, XML/SVG, JSON, YAML, SQL, C/C++, PHP, Bash/Shell, Markdown, Config/INI/Properties/Gradle, dan Plain Text.
- **Cepat & Responsif**:
  - Highlighting berjalan di background thread (`Dispatchers.Default`) dengan debounce 160ms agar pengetikan tetap mulus.
  - Otomatis menonaktifkan regex highlighting pada file sangat besar (> 250 KB) supaya bebas freeze/ANR.
  - Baca/simpan file async (`Dispatchers.IO`) menggunakan Android Storage Access Framework (tanpa izin penyimpanan berlebihan).
- **Tema Gelap, Terang, & Ikuti Sistem**: Palet warna *One Dark Pro* untuk mode gelap dan *GitHub Light* untuk mode terang.
- **Produktivitas**: Undo/Redo per tab, Cari & Ganti (case-sensitive), Pergi ke Baris, Word Wrap, Ukuran Font, Baris Simbol Cepat (`{ } ( ) [ ] < > ; =`), Status Bar (baris, kolom, jumlah karakter, bahasa, UTF-8), dan Bagikan Teks.

## Cara Build menjadi APK

### Opsi 1: Android Studio (Direkomendasikan)
1. Ekstrak file `FastEdit-Android-Project.zip`.
2. Buka folder `FastEdit` di **Android Studio**.
3. Tunggu proses *Gradle Sync* selesai.
4. Klik menu **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. File APK akan tersedia di `app/build/outputs/apk/debug/app-debug.apk`.

### Opsi 2: Build Otomatis via GitHub Actions (Tanpa Install Android Studio)
1. Upload seluruh isi folder `FastEdit` ke repository GitHub baru.
2. Buka tab **Actions** → pilih workflow **Build FastEdit APK**.
3. Setelah selesai, unduh artifact **FastEdit-debug-apk** untuk mendapatkan file `.apk` siap install.
