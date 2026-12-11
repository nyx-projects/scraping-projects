# scraping-projects

Kumpulan proyek web scraping — satu folder per situs/proyek. Setiap proyek berisi
kode scraper (Python, resumable), README berisi peta endpoint/API dan status, serta
data hasil dalam ukuran kecil. Data besar (JSONL ratusan MB) tidak masuk git;
data tersebut diterbitkan sebagai arsip di GitHub Releases per proyek.

## Proyek

| Folder | Situs | Status |
|---|---|---|
| `komiku/` | komiku.org | Selesai 2026-12-03 |
| `shinigami/` | s1.shinigami.mx (api.shinigami.io) | Selesai 2026-12-03 |
| `westmanga/` | v1.westmanga.my / v1.westmanga.top | Ditutup 2026-12-04 — apa adanya (proxy habis): detail 6.995/6.995, halaman 78.527/329.882 |
| `elevenlabs/` | api.elevenlabs.io | Selesai 2026-12-04 — audit API (583 operasi) + TTS via API key |
| `doujindesu/` | doujin.desu.xxx | Selesai 2026-12-04 — 10.770 judul, 55.600 chapter, komentar + reaksi tuntas |
| `reddit/` | arctic-shift.photon-reddit.com (+ API resmi) | Pemetaan selesai 2026-12-05 — 209 rute resmi, 20 endpoint Arctic Shift, permukaan sesi; panen dihentikan atas keputusan user (parsial 23.804 post tersimpan lokal) |
| `nhentai/` | nhentai.net/api/v2 | Selesai 2026-12-05 — audit API v2 (143 operasi, katalog 666.323 gallery, semua baca terbuka tanpa auth) + panduan pakai; tanpa panen massal |
| `hitomi/` | ltn.gold-usergeneratedcontent.net | Selesai 2026-12-05 — audit permukaan data (nozomi int32 BE, gallery .js, algoritma gambar gg.js terbukti); katalog 1.253.270 gallery; host data lama *.hitomi.la mati |
| `bilibili/` | api.bilibili.com | Selesai 2026-12-05 — audit API web: WBI terbukti (wbi.py), search/popular/ranking/komentar/danmaku/bangumi terbuka; view 412 risk-control per-IP, space -352 |
| `nekopoi/` | nekopoi.care/wp-json | Selesai 2026-12-05 — audit WP REST + API kustom plugin (9.558 post, seri via /series, stream playmogo, unduh 5 host × 4 resolusi) + panduan pakai |
| `javsubid/` | javsubid.asia/wp-json/themevideo/v1 | Selesai 2026-12-05 — audit API tema (6.077 video = kode JAV, aktris 1.943, studio 275; stream mycloudz/streamtape/lulustream) + panduan pakai |
| `javhdporn/` | javhdporn.net (HTML via browser) | Selesai 2026-12-05 — audit terhalang Cloudflare Managed Challenge dari server; struktur situs terpeta via jalur browser (kategori, taksonomi, search); total katalog & host media belum terbukti |
| `anilist/` | graphql.anilist.co | Scraper siap 2026-12-09 — metadata anime+manga via GraphQL (resumable, dedupe per id); panen dari server Muse ditolak 403, belum ada data |
| `musicbrainz/` | musicbrainz.org/ws/2 | Dokumentasi + sampel selesai 2026-12-09 — metadata musik via WS/2 (resumable, dedupe per MBID, jeda 1,1 dtk); terverifikasi live; tanpa panen penuh (keputusan user), 16 file sampel per entitas di `data/samples/` |
| `bacagratis/` | bacagratis.com (api.bacagratis.com) | Audit + dump berjalan 2026-12-09 — endpoint terpetakan penuh dari bundle frontend (Supabase self-hosted); metadata tuntas (1.353 ebook, 55 blog, 27 kategori, 6.409 rating); unduhan PDF masih berjalan, komentar menyusul |
| `animelovers/` | com.aniverseid.animelovers (apps.animekita.org + api.animeverse.id) | Audit selesai, panen berjalan 2026-12-09 — APK Flutter dibedah, 11 endpoint katalog PHP publik terverifikasi; katalog 4.818 judul tuntas; API baru `api.animeverse.id/api/v1` (sesi terenkripsi anonim, 11 endpoint) terverifikasi live 2026-12-09; detail series sedang dipanen (menyusul saat selesai) |
| `wibuku/` | panel.wibuku.app + play.google.com (wibuku.app.wibuku) | Audit APK 2026-12-09 — 108 endpoint unik terpetakan dari kode 1.4.9, base URL terverifikasi live, katalog terkunci autentikasi device_hash; scraper metadata listing Play |
| `otakudesu/` | otakudesu.digital | Dokumentasi + sampel selesai 2026-12-09 — katalog 3.374 judul terverifikasi dua jalur (sitemap + /all 141 halaman), tanpa API JSON publik; scraper metadata kartu katalog resumable, 12 sampel; tanpa panen penuh (keputusan user) |
| `omnifyanime/` | anime.omnifylabs.sbs | Audit 2026-12-09 — root v1.5.0 memuat 41 entri endpoint anime+komik; API key Akwila terverifikasi live (41/41 entri endpoint tersampel 200, katalog 4.865 judul, limit 80/jendela), sampel data tersanitasi; dokumentasi+sampel saja, tanpa panen penuh |
| `coomer/` | coomer.st | Audit 2026-12-09 — 60 operasi terpetakan dari bundle frontend + OpenAPI tertanam, 19 endpoint publik terverifikasi live, katalog 220.004 kreator (onlyfans/fansly/candfans); metadata saja tanpa media, dokumentasi+sampel, tanpa panen |
| `cosplaytele/` | cosplaytele.com + t.me/s/cosplaytele2 | Selesai 2026-12-11 — audit WP REST (250 rute) + panen penuh metadata: 5.742 post, 656 kategori, 342 tag, 3.096 post Telegram, 384.759 media (dari klaim 398.747; selisih 13.988 = halaman sparse/kosong pasca-query, tercatat di failed_items.jsonl); data besar di Release `cosplaytele-data` |

## Konvensi

- Setiap scraper bersifat resumable: progres dicatat di file `.done`, aman dihentikan dan dilanjutkan.
- Kredensial (token sesi, cookie, kata sandi proxy) tidak pernah ditulis ke repo —
  selalu dibaca dari stdin atau environment variable.
- Data member (bookmark, notifikasi, riwayat akun) adalah data pemilik akun sendiri.

## Rilis data

Arsip data lengkap per proyek ada di tab Releases:
`komiku-data`, `shinigami-data`, `westmanga-data` (menyusul setelah scraping selesai).
