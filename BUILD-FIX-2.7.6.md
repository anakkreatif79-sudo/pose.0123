# Pisee Android v2.7.6 — perbaikan "tidak jadi APK"

## Gejala
Ringkasan GitHub Actions hanya menampilkan "No Gradle build results detected" dan
Gradle User Home berukuran ±550 B. Artinya job berhenti **sebelum Gradle sempat
berjalan**, jadi tidak ada APK. Ini bukan error kompilasi.

## Penyebab yang paling mungkin (semuanya terjadi sebelum `assembleDebug`)
1. Langkah unduh uBlock Origin memanggil `api.github.com` tanpa token memakai
   `curl --fail`. Runner GitHub berbagi IP, batas anonim hanya 60 permintaan/jam
   per IP, sehingga respons 403 sering muncul dan langsung mematikan job.
   (Saat v2.7.6 diuji, panggilan anonim yang sama juga sempat menerima 403.)
2. Langkah pemasangan paket SDK memakai `set -euo pipefail` dan sebelumnya
   memakai `yes | sdkmanager --licenses`; kombinasi itu bisa menggagalkan job
   (SIGPIPE) walau SDK sebenarnya baik-baik saja.
3. Wrapper Gradle dibuat saat job berjalan lewat `gradle wrapper`, sehingga satu
   kegagalan kecil di rantai langkah itu menghentikan semuanya.

## Perubahan (UI dan fitur aplikasi TIDAK diubah)
- `gradle/wrapper/gradle-wrapper.jar`, `gradlew`, `gradlew.bat` resmi Gradle kini
  disertakan di repo. Build memakai `./gradlew` (Gradle 9.3.1 sesuai
  `gradle-wrapper.properties`); tidak lagi bergantung pada `gradle wrapper`.
  Workflow tetap menambal otomatis bila berkas itu tidak ikut terunggah, dan
  membersihkan CRLF di `gradlew` bila diunggah dari Windows.
- `.gitattributes` menjaga `gradlew`/`.jar` tidak rusak saat diunggah.
- Workflow `.github/workflows/build-apk.yml` ditulis ulang:
  - Mendeteksi otomatis folder yang berisi `settings.gradle.kts`.
  - Langkah SDK dan uBlock tidak lagi menggagalkan job. Bila paket SDK kurang,
    Android Gradle Plugin mengunduhnya sendiri.
  - uBlock Origin: memakai `github.token` (bebas rate-limit anonim), mengutamakan
    rilis stabil, memverifikasi SHA-256, cadangan ke addons.mozilla.org, dan
    memastikan ID ekstensi `uBlock0@raymondhill.net`. Versi yang ditulis ke
    `ublock_origin.version` kini diambil dari manifest di dalam XPI. Sebelumnya
    memakai nama tag (mis. `1.77.5rc3`) yang tidak sama dengan versi terpasang
    (`1.77.5.103`), sehingga aplikasi mencopot-pasang uBlock tiap dibuka.
  - Build dijalankan dengan `./gradlew assembleDebug` dan lognya disimpan; bila
    gagal, artifact **Build-Log** berisi log lengkap untuk dibaca.
- Kode Kotlin/JS, UI, `build.gradle.kts`, dan `gradle.properties` tidak diubah.

## Status verifikasi
- Diuji nyata di lingkungan penyusunan: sintaks YAML dan semua skrip `run`,
  deteksi folder proyek, penambalan wrapper (jar resmi valid, `GradleWrapperMain`
  ada), unduh + verifikasi uBlock dari GitHub, dan pengumpul APK (termasuk kasus
  tanpa APK yang harus gagal).
- BELUM diuji: kompilasi Gradle/AGP/Kotlin penuh. Lingkungan ini tidak bisa
  menjangkau Google Maven dan Android SDK. Jika run berikutnya gagal di tahap
  kompilasi, itu error baru yang kini akan terlihat jelas di artifact Build-Log.
