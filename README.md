# Kalender Falak v89

Proyek Android *Kalender Falak* siap build otomatis melalui **GitHub Actions** (tanpa perlu install Android Studio).

## Pembaruan Utama (v89)
- **Isolasi Penuh Panel Kontrol Per Halaman (Bukan Sistem):**
  - Seluruh pilihan di panel **Waktu Sholat**, **Ijtima'**, **Gerhana**, dan **Hisab Falak** (Lokasi, Deklinasi/Thul asy-Syams, Format WIB/WIS, Ihtiyat, Mathla', Standar Imkan) kini hanya berlaku untuk halaman yang sedang dibuka — **tidak mengubah Pengaturan Sistem, Kalender, Notifikasi, maupun Widget**.
  - Dilengkapi pita penanda **Cek Halaman Ini** beserta tombol 1-ketuk **Reset ke Pengaturan** untuk kembali ke setelan sistem.
- **Kalender Hijriyah Berbasis Ghurub (Maghrib) & Agenda Malam/Siang:**
  - Pergantian hari Kalender Hijriyah (grid kalender, sorotan Hari Ini, dan tanggal Hijriyah di Widget Android) dihitung sejak **Ghurub (Maghrib)**, bukan jam 00:00.
  - Saat menambah/mengedit agenda dari Kalender Hijriyah, tersedia pemilih **Malam [Hari]** vs **[Hari] Siang** beserta konversi jam WIB & WIS. Agenda malam sebelum jam 24:00 (mis. Malam Rabu) otomatis tersinkron ke hari sebelumnya di Kalender Masehi & Google Kalender (Selasa), dan tetap tampil pada hari Rabu di Kalender Hijriyah dengan lencana `Malam Rabu`.
- **Sinkronisasi Google Kalender 2 Arah (v88) & Widget Tunggal 3 Gaya (v87) Dipertahankan Utuh.**

## Cara Build APK di GitHub Actions
1. Hapus file `.zip` lama (jika ada) dan ekstrak/unggah seluruh isi **v89** ke repositori GitHub Anda.
2. Push ke branch `main` atau jalankan workflow **Build Kalender Falak APK** di tab **Actions**.
3. Unduh artefak **`Kalender-Falak-v89.apk`** setelah build selesai.
