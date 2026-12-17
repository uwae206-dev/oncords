# On-Cords — Proyek APK Android (WebView)

Dibuat oleh **uwae206** dan diterbitkan melalui Perchance (https://perchance.org/on-cords).
Kode On-Cords berlisensi MIT (lihat LICENSE pada versi generator).

Proyek ini adalah aplikasi Android *WebView* berisi berkas `oncords-lengkap.html`
(versi satu-berkas mandiri dari On-Cords) di folder `app/src/main/assets/`.
Tidak ada dependensi AndroidX; hanya WebView bawaan Android.

## Cara build APK

### Cara 1 — Android Studio (disarankan)
1. Ekstrak zip ini, buka foldernya lewat **Android Studio → Open**.
2. Tunggu Gradle sync selesai (pertama kali akan mengunduh Gradle 8.7 + Android SDK 34).
3. Menu **Build → Build APK(s)**.
4. APK debug ada di `app/build/outputs/apk/debug/app-debug.apk` — bisa langsung dipasang di HP (izinkan "sumber tidak dikenal" saat instalasi pertama).

### Cara 2 — GitHub Actions (tanpa install apa pun di PC)
1. Buat repo baru di GitHub, unggah seluruh isi folder ini (termasuk folder `.github`).
2. Push ke branch `main` (atau jalankan manual dari tab **Actions → Build APK On-Cords → Run workflow**).
3. Setelah selesai (~beberapa menit), unduh berkas `oncords-debug-apk` dari halaman run tersebut — isinya `app-debug.apk`.

### Cara 3 — Terminal (butuh JDK 17 + Android SDK + Gradle 8.7)
```
gradle assembleDebug
```

## Catatan
- Ekspor **MP3/FLAC/M4A** memuat encoder dari CDN jsdelivr saat pertama kali dipakai (perlu internet); Play, editor, piano roll, ekspor WAV/MIDI, dan pemilih berkas berfungsi offline.
- Hasil ekspor unduhan disimpan ke folder **Download** HP (Android 10+); pada versi lebih lama ke folder data aplikasi.
- Nama paket: `com.uwae206.oncords` — ganti di `app/build.gradle` (`namespace` + `applicationId`) dan pindahkan folder `java/com/uwae206/oncords` bila ingin nama lain.
- Untuk rilis resmi ke Play Store perlu signing key, rilis `assembleRelease`, dan kebijakan privasi — di luar cakupan proyek contoh ini.
