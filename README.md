# Kartu Pintar Anak (Android)

Proyek Android Studio sederhana untuk permainan edukasi anak usia 5-7 tahun.

## Sudah tersedia
- 6 kategori; masing-masing 2 contoh pertanyaan (total 12).
- Mode Flash Card dan Kuis empat jawaban.
- Berjalan offline: HTML/CSS/JS disimpan di assets aplikasi.
- Tidak meminta izin internet, tidak memuat iklan, tanpa login.

**PENTING:** Ini proyek sumber demo, **bukan APK**, dan belum memuat 1.133 pertanyaan. Konten lengkap perlu ditulis dan diperiksa sebelum dirilis.

## Membuat APK di Android Studio
1. Buka Android Studio dan pilih **Open** lalu pilih folder proyek ini.
2. Izinkan Gradle sinkronisasi dan pemasangan Android SDK yang dibutuhkan bila diminta.
3. Pilih menu **Build > Generate Bundle(s) / APK(s) > Generate APK(s)** atau jalankan `gradle assembleDebug` dari terminal jika Gradle terpasang.
4. File debug APK akan berada di `app/build/outputs/apk/debug/app-debug.apk`.
5. Pindahkan APK ke HP Android, lalu buka file untuk menginstalnya. Perangkat mungkin meminta izin memasang dari sumber tersebut.

Untuk publikasi komersial, ubah target SDK sesuai kebijakan Android yang berlaku dan buat APK rilis ditandatangani dengan kunci pribadi. Aplikasi belum dites pada perangkat fisik.
