# Pisee Android v2.7.7 — compileSdk 37

## Penyebab (dari log GitHub Actions asli)
Gradle sudah berjalan (perbaikan v2.7.6 berhasil), lalu gagal di
`:app:checkDebugAarMetadata`: empat dependensi mewajibkan compile terhadap
Android API 37 atau lebih baru, sedangkan proyek memakai `compileSdk = 36`:

- `org.mozilla.geckoview:geckoview:162.0.20261214154921`
- `androidx.mediarouter:mediarouter:1.9.0`
- `androidx.core:core-ktx:1.19.1`
- `androidx.core:core:1.19.1`

Kompilasi Kotlin (`compileDebugKotlin`) sendiri tidak menghasilkan error, hanya peringatan.

## Perubahan
- `app/build.gradle.kts`: `compileSdk = 36` -> `compileSdk = 37`.
  `targetSdk = 35` dan `minSdk = 26` TIDAK diubah, jadi perilaku aplikasi di HP sama.
- Workflow: `ANDROID_API_LEVEL` menjadi `37.0`, sehingga paket yang dipasang adalah
  `platforms;android-37.0`. (Nama `android-37` yang dipakai v2.7.1 salah; itulah
  sebabnya v2.7.2 sempat mundur ke API 36.) AGP 9.1.1 mendukung API 37.0.
- UI, fitur, dan kode Kotlin/JS tidak diubah.

## Status verifikasi
Belum bisa dikompilasi di lingkungan penyusunan (tanpa akses Google Maven/Android SDK).
Pengecekan metadata AAR melaporkan semua masalahnya sekaligus, dan keempatnya hanya
soal compileSdk, jadi tahap itu diharapkan lolos. Tahap setelahnya (dexing, packaging
GeckoView) belum pernah dijalankan; bila gagal di sana, kirim log-nya.
