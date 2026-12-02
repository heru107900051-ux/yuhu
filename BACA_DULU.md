# RuangKelas X MP 1 — proyek Android (WebView + Firebase Messaging)

Paket: com.xmpone.app · versi 2.1.0 · AGP 4.2.2 · Gradle 6.9.4 · compileSdk 30 · Java 8

## Build di AndroidIDE
1. Ekstrak folder ini, buka sebagai proyek, Sync, lalu Build APK.
   (File gradlew / gradle-wrapper.jar TIDAK disertakan karena tidak bisa dibuat di sini;
   AndroidIDE memakai Gradle bawaannya. Jika IDE meminta, pilih Gradle 6.9.4.)
2. `app/google-services.json` sudah ada (project x-mp-1).
3. Belum dikompilasi/diuji oleh pembuat — kalau ada error build, kirim lognya.

## Agar notifikasi benar-benar jalan
Ikuti langkah di `n8n/` dan `sql/` (lihat BACA_DULU di paket xmp1_fcm_n8n):
Neon tabel device_tokens, import 2 workflow n8n, credential service account Firebase,
dan ganti `GANTI_SECRET_INI` di `app/src/main/assets/index.html` (cari "GANTI_SECRET_INI") dan di n8n.

## Fitur native
- Halaman dimuat dari assets/index.html (di dalam APK, jalan offline; sinkron Supabase butuh internet).
- Pilih foto (galeri/banner), unduhan CSV/PDF/backup -> folder Download.
- Token FCM diambil, dikirim ke n8n oleh skrip di halaman saat anggota login.
