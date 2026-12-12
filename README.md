# AX CHARGE

Aplikasi Android Native (Kotlin + Jetpack Compose) untuk memantau status baterai dan pengisian daya secara lokal.

## Fitur yang tersedia

- Dashboard status baterai, sumber daya, tegangan, arus, daya sisi baterai, dan suhu.
- Monitor real-time dengan grafik dan statistik.
- Analisis charger dengan pencatatan spesifikasi charger secara manual.
- Riwayat sesi pengisian yang disimpan secara lokal menggunakan Room.
- Ekspor riwayat ke CSV dan PDF.
- Estimasi waktu pengisian berdasarkan tren perubahan level baterai atau estimasi sistem Android.
- Informasi perangkat, tema, satuan, pengaturan interval, dan peringatan notifikasi.
- Foreground service untuk pemantauan latar belakang.

## Persyaratan build

- JDK 21
- Android Gradle Plugin dan Gradle sesuai konfigurasi project
- Android SDK Platform **36.1**
- Android SDK Build-Tools **36.1.0**

Project ini menggunakan `compileSdk` 36.1. Instal platform Android 36.1, bukan hanya Android 36.0.

## Build APK debug

### Android Studio

1. Ekstrak folder project.
2. Buka folder project `charger-main` melalui Android Studio.
3. Pastikan Android SDK Platform 36.1 dan Build-Tools 36.1.0 terpasang melalui SDK Manager.
4. Tunggu Gradle Sync selesai.
5. Pilih **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
6. APK akan berada di `app/build/outputs/apk/debug/app-debug.apk`.

### Terminal

```bash
./gradlew --no-daemon :app:assembleDebug
```

APK debug ditandatangani menggunakan debug key standar Gradle. APK ini dapat dipasang untuk penggunaan/testing langsung, tetapi bukan kunci rilis produksi untuk Play Store.

## Build otomatis melalui GitHub Actions

Workflow `.github/workflows/build-apk.yml` tersedia. Unggah project ke repository GitHub, buka tab **Actions**, jalankan workflow **Build AX CHARGE APK**, lalu unduh artifact `ax-charge-debug-apk` setelah job sukses.

## Catatan akurasi sensor

Android hanya melaporkan nilai yang diekspos BatteryManager oleh perangkat. Karena itu arus, tegangan, charge counter, energi, suhu, dan status kesehatan dapat bernilai `N/A` atau tidak tersedia pada model tertentu. Nilai daya yang dihitung aplikasi adalah estimasi **daya pada sisi baterai (tegangan baterai × arus baterai)**, bukan pengukuran langsung daya output adaptor/charger.

Fitur inti saat ini berjalan lokal dan tidak memerlukan `GEMINI_API_KEY` atau `google-services.json`.

## Identitas aplikasi

- Nama: AX CHARGE
- Application ID: `com.ax.charge`
- Minimum Android: API 24 (Android 7.0)
- Target SDK: API 36
