# All Auto Task Bot

Versi eksperimen dari PR Auto Task Bot. Fungsi dasarnya sama (bot microtask lewat Accessibility + OCR),
dipakai sebagai tempat mencoba situs/aplikasi tugas baru di luar PR.SOCIAL.

- Nama app: **All Auto Task Bot** (applicationId `com.allautotaskbot`, bisa dipasang berdampingan dengan PR Auto Task Bot lama).
- File APK: `AllAutoTaskBot-debug.apk`.

## Situs yang didukung

- **PR.SOCIAL** (Follow Instagram/TikTok) — mode asli.
- **luckywatch.pro** (tonton YouTube) — mode satu layar, otomatis terdeteksi begitu halamannya terlihat di Chrome.
  Alur: WATCH VIDEO → aplikasi YouTube terbuka → bot menunggu 16–19 detik → kembali ke Chrome →
  "Your view has been counted" → NEXT VIDEO. Batas aman: 55 view/jam, 500 view/hari (batas situs 60/jam, 510/hari).
  Penarikan saldo di situs ini **manual**.

## Build APK

Otomatis lewat GitHub Actions (tab **Actions** → *Build All Auto Task Bot APK*):
1. Setiap `push` ke branch `main` APK dibangun otomatis, atau jalankan manual lewat **Run workflow**.
2. Unduh APK dari **Releases → latest** (langsung dari HP), atau dari **Artifacts** di halaman run.

> Saran: buat repo ini **Private**.

## Catatan kode

Kode utama bot ada di `app/src/main/java/com/prautotaskbot/service/AutomationService.kt`.
Nama paket kode (`com.prautotaskbot`) sengaja tidak diubah, hanya identitas app yang berbeda.
