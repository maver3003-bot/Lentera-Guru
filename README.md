# Lentera Guru — Proyek Android (Siap Kompilasi ke APK)

Proyek ini berisi aplikasi **Lentera Guru** (Quote Harian & Penyemangat Pendidik) dalam format proyek Android Studio (Kotlin + WebView) yang siap dikompilasi menjadi file instalasi `.apk`.

## Cara 1: Build APK dengan Android Studio (Rekomendasi)
1. Ekstrak file ZIP ini ke folder di komputer Anda.
2. Buka **Android Studio**, pilih **Open**, lalu arahkan ke folder `LenteraGuruAndroid`.
3. Tunggu proses *Gradle Sync* selesai.
4. Klik menu **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. Setelah selesai, klik **locate** untuk mengambil file `app-debug.apk` di `app/build/outputs/apk/debug/app-debug.apk`, lalu pindahkan ke HP Android Anda untuk dipasang.

## Cara 2: Build APK Otomatis di Cloud (Tanpa Instal Android Studio)
1. Buat repositori baru (gratis) di [GitHub](https://github.com).
2. Unggah seluruh isi folder ini ke repositori tersebut (pastikan folder `.github/workflows/build-apk.yml` ikut terunggah).
3. Buka tab **Actions** di repositori GitHub Anda, lalu tunggu proses **Build Lentera Guru APK** selesai (±2 menit).
4. Unduh file `LenteraGuru-debug-apk` pada bagian **Artifacts**, ekstrak, lalu pasang `app-debug.apk` di HP Android Anda.
