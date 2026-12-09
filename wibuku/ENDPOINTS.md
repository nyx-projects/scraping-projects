# Wibuku — Peta Permukaan Publik

Dicek 9 Des 2026. Wibuku adalah aplikasi Android, bukan situs katalog:
tidak ditemukan API publik atau situs web katalognya. Yang tercatat di
sini hanya permukaan publiknya; backend privat di dalam aplikasi
(katalog, episode, stream, akun, minigame/gacha) tidak dipetakan dan
tidak dipanen di proyek ini.

## Permukaan publik yang ditemukan

| Permukaan | Alamat | Keterangan |
|---|---|---|
| Listing Google Play | `https://play.google.com/store/apps/details?id=wibuku.app.wibuku` | Paket `wibuku.app.wibuku`; deskripsi, rating, tanggal update — ini yang dipanen scraper |
| Kebijakan privasi | `https://wibuku.app/privacy.html` | Satu-satunya halaman publik di domain `wibuku.app` yang ditemukan terindeks |
| Listing APK pihak ketiga | APKMirror / Uptodown / APKPure | Riwayat versi paket yang sama; bukan sumber data proyek ini |

## Yang tidak ada / tidak dipetakan

- Tidak ada dokumentasi API publik, situs katalog web, atau endpoint
  JSON publik yang ditemukan untuk Wibuku.
- Fitur aplikasi (streaming, download offline, riwayat, subscribe,
  notifikasi, minigame) berjalan lewat backend privat aplikasi Android;
  endpoint-nya tidak dicatat di sini.
- Subdomain admin yang terindeks mesin pencari tidak disentuh.

## Yang dipakai scraper

```
GET https://play.google.com/store/apps/details?id=wibuku.app.wibuku
```

Diambil sebagai HTML dengan User-Agent deskriptif, lalu diekstrak:
judul, deskripsi, `ratingValue`, `ratingCount`, dan tanggal
"Updated on". Field yang tidak ditemukan ditulis `null`, bukan ditebak.
