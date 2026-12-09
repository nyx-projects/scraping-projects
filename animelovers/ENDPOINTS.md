# AnimeLovers V3 — Peta Host & Endpoint

Dipetakan 2026-12-09 dari bedah statis APK 1.3.1 (versionCode 58) dan
probe live ke backend produksi. Setiap entri ditandai buktinya:

- ✅ = diverifikasi dengan request nyata dari proyek ini (2026-12-09)
- 🔍 = terbaca dari APK (string `libapp.so`, manifest, `resources.arsc`)
- 📄 = dari dokumentasi sniffing pihak ketiga
  (`data/raw/thirdparty_sniff_api_docs.md`, repo GitHub
  `tiyanzxbellas/animelovers3-sniff`) — sebagian sudah dicek ulang ✅

Batasan: hanya endpoint katalog/konten publik yang diuji. Tidak ada
akun dibuat, tidak ada login, permukaan chat/Family/member tidak
diakses isinya.

## 1. Terverifikasi live — API katalog `apps.animekita.org` ✅

Basis: `https://apps.animekita.org/api/v1.1.9` — aplikasi Flutter
mengirim `User-Agent: Dart/3.1 (dart:io)`; respons JSON (kadang
gzip). Tanpa header khusus pun endpoint menjawab, tetapi scraper
proyek ini meniru header aplikasi. Basis versi `v1.1.8` juga hidup
✅; dokumen pihak ketiga menyebut `v1.0.0` dan `v1.1.0` setara 📄.

| Endpoint | Parameter | Respons (terverifikasi) | Sampel |
|---|---|---|---|
| `GET /baruupload.php` | `page` (bawaan 1) | Array 25 item/halaman: `id, url (slug), judul, cover, lastch, lastup` | `data/samples/baruupload_page1.json` |
| `GET /anime-list.php` | — | Objek 27 grup huruf (`#`, `A`–`Z`) berisi **total 4.818 judul**: `id, judul, url, cover` (±901 KB) | `data/samples/anime_list_sample.json`; mentah `data/raw/api_anime_list.json` |
| `GET /jadwal.php` | — | `data`: 7 hari (Minggu–Sabtu), total 51 anime terjadwal saat probe | `data/samples/jadwal.json` |
| `GET /genrelist.php` | — | `data[0]`: `jumlah: 37` + daftar genre (`genre_name, id, link, image_link`); tautan genre menunjuk struktur `otakudesu.lol/genres/...` | `data/samples/genrelist.json` |
| `GET /genreseries.php` | `url=<genre>/`, `page` | Array 25 item/halaman: `link, anime_name, thumb, episode` | `data/samples/genreseries_action_page1.json` |
| `GET /movie.php` | — | Array 20 film: `url, judul, cover` | `data/samples/movie.json` |
| `GET /search.php` | `keyword` | `data[0]`: `jumlah` + `result[]` (uji "naruto": 9 hasil) | `data/samples/search_naruto.json` |
| `GET /series.php` | `url=<slug>` | `data[0]`: metadata lengkap (`judul, type, status, rating, published, author, genre[], sinopsis`) + `chapter[]` berisi `id, ch, url (kode episode), date` | `data/samples/series_detail.json` |
| `GET /chapter.php` | `url=<kode episode>`, `reso` (320p/480p/720p/1080p/4K) | `data[0]`: `episode_id, likeCount, dislikeCount, reso[], stream[]` — stream berisi tautan MP4 langsung & cermin (lihat host stream) | `data/samples/chapter_episode.json` |
| `GET /model/report/laporanOtomatis.php` | — (endpoint laporan otomatis) | HTTP 200, JSON `{status, message}` — endpoint tulis/laporan; keberadaannya dicatat, tidak dipakai | — |

Genre yang dikenal (37) 📄✅: action, adventure, comedy, demons,
drama, ecchi, fantasy, game, harem, historical, horror, josei, magic,
martial-arts, mecha, military, music, mystery, psychological, parody,
police, romance, samurai, school, sci-fi, seinen, shoujo, shoujo-ai,
shounen, slice-of-life, sports, space, super-power, supernatural,
thriller, vampire, yaoi, yuri.

## 2. Terverifikasi live — host pendukung

| Host/path | Bukti | Catatan |
|---|---|---|
| `GET https://api.animeverse.id/assets/rank_frames/manifest.json` | ✅ 🔍 | Manifest bingkai peringkat (LEGEND, MYTHIC, SSR, SS, S, …) berisi nama berkas WebP + ukuran + sha256; basis `https://api.animeverse.id/assets/rank_frames/` |
| `GET https://go.animeverse.id/series.php?...` | ✅ 🔍 | Host deep link berbagi (terdaftar di manifest: scheme https, host `go.animeverse.id`, pathPrefix `/series.php`). Menjawab 200 dengan teks "Series dengan ID = 0 tidak ditemukan." untuk parameter `url=` maupun `id=` yang dicoba — skema parameter persisnya tidak terkonfirmasi dari luar |

## 3. Ditemukan di APK, belum teruji 🔍

| Host/path | Sumber di APK | Dugaan fungsi |
|---|---|---|
| `https://api.animeverse.id` (basis) | String `libapp.so` | API fitur baru (sosial/rank); jalur lengkap dirangkai dinamis di kode Dart sehingga tidak terbaca sebagai string utuh |
| `model/leaderboard.php`, `eventKontribusiReward.php` | Fragmen string `libapp.so` | Leaderboard & reward kontribusi; diuji di bawah `/api/v1.1.9/` dan di akar `api.animeverse.id` → 404/503, basis persisnya belum ketemu |
| `profile.php` | Fragmen string `libapp.so` | Profil pengguna — permukaan member, sengaja tidak diuji |
| `https://voice.animeverse.id/engine/` + `/engine/call.html` | String `libapp.so` | Halaman WebRTC untuk voice room & panggilan |
| `wss://voice.animeverse.id` | String `libapp.so` | WebSocket signaling voice/LIVE |
| `https://voice.animeverse.id/games/{gaple,ludo,onu,ulartangga,werewolf}/index.html` | String `libapp.so` | 5 game web untuk Family |
| `https://animekita.org/qris.php?code=` | String `libapp.so` | Pembayaran QRIS premium |
| `https://pay.animekita.org/` | 📄 dokumen sniffing | Halaman tarif premium (1 bln Rp8.000 … 12 bln Rp150.000 per dokumen pihak ketiga) |
| `https://otakudesu.lol/anime/`, `/genres/` | String `libapp.so` | Pola tautan sumber data (katalog bergaya Otakudesu) |

## 4. Host stream & aset (dari respons live) ✅

| Host | Peran |
|---|---|
| `s3.animeverse.id` | Penyimpanan MP4 episode, tautan langsung per resolusi (contoh terekam di `data/samples/chapter_episode.json`) |
| `pixeldrain.com/api/file/...` | Cermin unduh/stream per episode (kolom `provide` membedakan penyedia: 871 = S3 sendiri, 99 = Pixeldrain pada sampel) |
| `assets.animekita.org/cover/...` | Sampul series yang diunggah backend sendiri |
| `cdn.myanimelist.net`, `i0.wp.com/myanimelist.net` | Sampul dari MyAnimeList untuk sebagian besar katalog |

## 5. Butuh auth — dicatat, tidak diuji 🚫

Permukaan ini terlihat dari listing Play Store (changelog 1.3.5/1.3.6),
manifest, dan struktur paket Dart di APK. Semuanya berjalan di atas
**Firebase Auth + Firestore + FCM** (project `animelovers-v3`) dan
sengaja **tidak** diakses proyek ini:

- Login Google (Google Sign-In; plugin `firebase_auth` 📄) & profil
  pengguna, username `@`, level/rank, bingkai avatar
- Chat pribadi (stiker buatan sendiri, kunci PIN, pesan suara, video
  note), chat global, dan **Chat Family**
- Story & LIVE (filter wajah, gift, voice room, panggilan —
  `VoiceRoomService` + `CallFcmService`/`CallFcmReceiver` di manifest)
- Komentar episode, like/dislike (tulis), bookmark/subscribe/playlist,
  riwayat tonton (baca untuk publik hanya hitungan like/dislike yang
  ikut terbaca di `chapter.php`)
- Premium/VIP: Play Billing (`com.android.vending.BILLING`) + QRIS

Konfigurasi Firebase publik dari `resources.arsc` (tersimpan di
`data/raw/firebase_config.json`): project `animelovers-v3`, app id
`1:437467247983:android:822a80415a268cf34b249a`, sender
`437467247983`, bucket `animelovers-v3.appspot.com`. Tidak ada
`firebase_database_url` tertanam (tidak memakai Realtime Database).

## 6. SDK & komponen pihak ketiga (dari manifest/DEX) 🔍

| Komponen | Bukti |
|---|---|
| Google AdMob | Meta-data `com.google.android.gms.ads.APPLICATION_ID = ca-app-pub-4601885102785377~2448459192`; activity/service AdMob; host `googleads.g.doubleclick.net`, `fundingchoicesmessages.google.com` (UMP) |
| Unity Ads | `com.unity3d.services.ads.*` activities + `AdsSdkInitializer`; host `gateway.unityads.unity3d.com` |
| OM SDK (verifikasi iklan) | `assets/ad-viewer/omid-session-client-v1.js`, `omsdk-v1.js` |
| Firebase Analytics & FCM | Plugin FlutterFire di manifest; host `app-measurement.com`, `firebaseinstallations.googleapis.com`; `firebase_analytics_collection_enabled=false` & messaging auto-init nonaktif secara bawaan |
| Google Play Billing 8.0.0 | Meta-data billingclient + `ProxyBillingActivity` |
| ExoPlayer / Media3 | String DASH/HLS/TTML di DEX (`dashif.org`, `aomedia.org`) |
| AppLovin, ironSource | Masing-masing 1 sebutan di DEX — kemungkinan referensi adapter mediasi, **belum** terkonfirmasi terintegrasi |
