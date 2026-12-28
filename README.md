# Penjaga Selat — Selat Maut

Game defense-grid Android (portrait) buatan Danryu & Rias.

Ular laut menyerbu lewat Selat Maut! Rekrut pasukan, seret ke petak biru,
gabungkan dua pasukan sama untuk naik level, dan jaga Raja (3 nyawa).

## Tampilan

| Menu utama | Gameplay |
|---|---|
| ![Menu utama](docs/screenshots/menu.png) | ![Gameplay](docs/screenshots/gameplay.png) |

## Fitur

- **Quest 50 map** — 5 zona (Selat Maut, Teluk Karang, Laut Es, Gunung Api,
  Jurang Naga), bintang 1–3, progres tersimpan.
- **Endless** — bertahan sejauh mungkin.
- **Hero combine** — gabungkan 2 token pasangan: Dewa Petir, Dewi Bulan,
  Raja Laut. Panel Koleksi Hero 📖.
- **3 bos** bergilir: Kraken, Naga Laut, Raja Kepiting.
- Apel Emas (gold berkala), Sekop (buka petak + dekat jalur),
  skill BADAI, Auto Wave, kecepatan 1x/2x.
- Pindah/gabung wajib seret; klik unit untuk kartu info + lingkaran jarak.
- Kill musuh +1 coin — ekonomi menantang.

## Teknologi

Satu file HTML/canvas (`app/src/main/assets/index.html`) di dalam WebView
Android. Semua gambar original gaya lukisan tangan.

## Build

Butuh JDK 17 + Android SDK 35. Signing keystore tidak disertakan di repo;
buat keystore sendiri lalu sesuaikan `signingConfigs` di `app/build.gradle`.

Versi saat ini: **5.2.4**
