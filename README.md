# DEUA (com.deua.app)

Aplikasi Android native (Kotlin) yang membungkus web app **DEUA — X DKV 2 SMKN 9 Bandung**
(Google Apps Script) di dalam `WebView`. Aplikasi tidak menyimpan isi halaman: setiap dibuka,
halaman dimuat langsung dari URL Apps Script, jadi setiap pembaruan di server langsung terlihat
tanpa membuat APK baru.

URL yang dibungkus ada di `app/src/main/res/values/strings.xml` (`app_url`).

> Tips: saat memperbarui kode Apps Script, pakai **Deploy → Manage deployments → Edit → New version**
> pada deployment yang sama. Jika kamu membuat *deployment baru*, URL-nya berubah dan `app_url`
> harus diganti.

## Struktur proyek

```
DEUA/
├── .github/workflows/build-apk.yml      # GitHub Actions: build otomatis -> DEUA.apk
├── .gitignore
├── README.md
├── settings.gradle.kts
├── build.gradle.kts
├── gradle.properties
├── gradlew / gradlew.bat                # Gradle Wrapper (otomatis mengunduh Gradle 8.9)
├── gradle/wrapper/{gradle-wrapper.jar,gradle-wrapper.properties}
└── app/
    ├── build.gradle.kts
    ├── proguard-rules.pro
    └── src/main/
        ├── AndroidManifest.xml
        ├── java/com/deua/app/MainActivity.kt
        └── res/
            ├── layout/activity_main.xml
            ├── values/{strings,colors,themes}.xml
            ├── values-v29/themes.xml
            ├── drawable/{ic_offline,ic_launcher_foreground}.xml
            └── mipmap-anydpi-v26/{ic_launcher,ic_launcher_round}.xml
```

Persyaratan: Android 8.0 (API 26) ke atas. Build memakai JDK 17, Gradle 8.9, Android Gradle Plugin 8.7.3,
Kotlin 2.0.21, compileSdk 35.

## Cara 1 — Build otomatis lewat GitHub Actions (tanpa install apa pun)

1. Buat repositori baru di GitHub, lalu unggah seluruh isi folder proyek ini:

   ```bash
   git init
   git add .
   git commit -m "DEUA Android app"
   git branch -M main
   git remote add origin https://github.com/<username>/<repo>.git
   git push -u origin main
   ```

2. Buka tab **Actions** → workflow **Build DEUA APK** (jalan otomatis setiap push; bisa juga
   dijalankan manual lewat **Run workflow**).
3. Setelah hijau, buka run tersebut → bagian **Artifacts** → unduh **DEUA-apk**
   (berupa ZIP berisi `DEUA.apk`).
4. Mau tautan unduh permanen? Buat tag, maka `DEUA.apk` muncul di halaman **Releases**:

   ```bash
   git tag v1.0.0
   git push origin v1.0.0
   ```

## Cara 2 — Build lokal dengan Android Studio

1. **File → Open**, pilih folder `DEUA`, tunggu Gradle sync selesai.
2. **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
3. Hasil: `app/build/outputs/apk/debug/app-debug.apk`.

## Cara 3 — Build lokal lewat terminal (Gradle)

Prasyarat: JDK 17 dan Android SDK (set `ANDROID_HOME`, atau isi `sdk.dir=/path/ke/Android/Sdk`
di file `local.properties`). Gradle tidak perlu dipasang: `gradlew` mengunduhnya sendiri
saat pertama dijalankan (di Windows pakai `gradlew.bat`).

```bash
# Linux / macOS: beri izin eksekusi sekali saja (jika perlu)
chmod +x gradlew

# APK debug  -> app/build/outputs/apk/debug/app-debug.apk
./gradlew assembleDebug

# APK release (ditandatangani kunci debug, langsung bisa dipasang)
# -> app/build/outputs/apk/release/app-release.apk
./gradlew assembleRelease

# Pasang ke HP lewat USB (aktifkan USB debugging)
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

Jika sudah punya Gradle 8.9+ sendiri, `gradle assembleDebug` juga bisa dipakai.

## Fitur utama

- WebView dengan `javaScriptEnabled`, `domStorageEnabled`, `databaseEnabled`, `allowFileAccess`,
  serta cookie (termasuk pihak ketiga) untuk iframe Apps Script.
- Redirect internal `script.google.com` / `script.googleusercontent.com` tetap di dalam aplikasi;
  tautan ke situs lain (YouTube, Spotify, Instagram, dll.) dibuka di aplikasi/browser luar.
- Unggah foto/file dari halaman web lewat pemilih file sistem (`onShowFileChooser`).
- Layar penuh dengan tema `NoActionBar`, status bar putih bersih, dan progress bar tipis di atas.
- Tombol Back kembali ke halaman sebelumnya; di halaman awal muncul konfirmasi keluar.
- Layar offline dengan tombol **Coba Lagi** (otomatis memuat ulang saat internet kembali).
- Video layar penuh (mis. pemutar YouTube) dan pemulihan jika proses render WebView mati.
