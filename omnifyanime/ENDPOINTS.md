# OmnifyAnime — Peta Endpoint

Dipetakan 2026-12-09 dari respons root publik `GET https://anime.omnifylabs.sbs/` (sumber primer), uji live tanpa API key, dan uji live dengan API key milik Akwila (tersimpan sebagai konektor `custom.omnifyanime`, nilai key tidak ditulis di mana pun). Penanda bukti:

- ✅ = diverifikasi live dari proyek ini (2026-12-09)
- 📄 = tercatat di respons root, belum teruji dengan key
- 🚫 = terkunci autentikasi, diuji tanpa key dan ditolak

Batas: endpoint data butuh API key milik sendiri (header `X-API-Key` atau query `api_key`, registrasi lewat bot Telegram @omnifylabs1_bot menurut root). Key Akwila terverifikasi live 2026-12-09. Tidak ada autentikasi dilewati dan tidak ada data member lain diambil. Nilai tautan stream/download/gambar chapter tidak disimpan; sampel dipotong dan URL disamarkan.

## Identitas ✅

- Nama: OmnifyAnime, developer OmnifyLabs, versi 1.5.0, status online, stage Production
- Deskripsi root: "Unified White-Label REST API Streaming & Metadata Anime, Donghua & Comics"
- Root memuat 41 entri endpoint contoh (26 anime, 15 komik; beberapa entri varian parameter dari path yang sama)

## Terverifikasi live tanpa key ✅

| Endpoint | Hasil | Sampel |
|---|---|---|
| `GET /` | 200, JSON identitas + auth + daftar endpoint | `data/samples/root.json` |
| `GET /health` | 200, `status: ok`, environment production, checks kv + rate_limiter_do | `data/samples/health.json` |
| `GET /robots.txt` | 200, text/plain (content signals) | — |
| `GET /docs` | 404 `NOT_FOUND` | `data/samples/docs_not_found.json` |
| `GET /openapi.json` | 404 `NOT_FOUND` | `data/samples/openapi_not_found.json` |

Tidak ditemukan dokumentasi/OpenAPI publik di jalur lazim tersebut; peta endpoint bersumber dari root.

## Uji tanpa key — ditolak autentikasi 🚫

8 endpoint representatif diuji tanpa key (jeda 1,3 detik), semuanya HTTP 401 `UNAUTHORIZED` — "Invalid or missing API key":

- `GET /anime/list?page=1&per_page=5` → 401
- `GET /anime/latest?page=1&per_page=5` → 401
- `GET /anime/genres` → 401
- `GET /anime/detail?id=gintama-movie-3-yoshiwara-daienjou-sub-indo` → 401
- `GET /anime/episode?id=gintama-movie-3-yoshiwara-daienjou-sub-indo-ep-1` → 401
- `GET /comic/popular?period=trending&type=manga&lang=all&page=1&per_page=5` → 401
- `GET /comic/genres` → 401
- `GET /comic/detail?id=l9vj2-the-demon-king-overrun-by-heroes` → 401

Sampel galatnya ada di `data/samples/*_unauthorized.json`. Endpoint data lain di bawah diasumsikan terkunci sama berdasarkan keterangan auth di root, tetapi belum diuji satu per satu.

## Terverifikasi live dengan key milik Akwila ✅

Uji 2026-12-09, jeda 1,4 detik, header `X-API-Key`. Header rate limit pada respons: `x-ratelimit-limit: 80` (durasi jendela tidak dinyatakan), `x-ratelimit-remaining` berkurang per request, `x-ratelimit-reset` epoch.

| Endpoint | Hasil | Sampel |
|---|---|---|
| `GET /anime/genres` | 200, `data` 98 genre (`name`, `slug`) | `data/samples/anime_genres.json` (dipotong 5) |
| `GET /anime/list?page=1&per_page=5` | 200, item `id, title, origin`; `pagination.total_items: 4865`, `total_pages: 973` pada per_page=5 | `data/samples/anime_list_page1.json` |
| `GET /anime/latest?page=1&per_page=5` | 200, item metadata lengkap (poster/rating/type/status/genres/current_episode/available_qualities), paginasi tanpa total | `data/samples/anime_latest.json` |
| `GET /anime/search?q=gintama&page=1&per_page=5` | 200, bentuk item seperti latest | `data/samples/anime_search.json` |
| `GET /anime/detail?id=<id dari list>` | 200, metadata + `episodes`, `characters`, `relations` | `data/samples/anime_detail.json` |
| `GET /anime/episode?id=...-ep-1` | 200, field `streams`/`stream_url`/`quality`/`server` ada; nilai tautan tidak disimpan | `data/samples/anime_episode_structure.json` (struktur saja) |
| `GET /comic/popular?period=trending&type=manga&lang=all&page=1&per_page=5` | 200, `pagination.total_items: 52` untuk filter itu | `data/samples/comic_popular.json` |
| `GET /comic/genres` | 200, `data.genres` + `data.demographics` | `data/samples/comic_genres.json` (dipotong) |
| `GET /comic/detail?id=<id dari popular>` | 200, metadata + authors/artists/genres/tags/recommendations | `data/samples/comic_detail.json` |

Total katalog anime menurut `/anime/list`: **4.865 judul**. Dengan `per_page=50` (contoh root) itu 98 halaman; pada jeda 1,3 detik estimasi panen metadata katalog ±2–3 menit, dengan catatan header limit 80 request per jendela (durasi jendela belum diketahui) bisa memaksa jeda reset. Belum dipanen; cakupan panen keputusan Akwila.

## Endpoint anime

| Nama di root | Contoh path persis dari root | Auth | Status |
|---|---|---|---|
| `completed` | `GET /anime/completed?page=1&per_page=20` | API key | 📄 dari root, belum teruji |
| `ongoing` | `GET /anime/ongoing?page=1&per_page=20` | API key | 📄 dari root, belum teruji |
| `latest` | `GET /anime/latest?page=1&per_page=20` | API key | ✅ 200 dengan key (tanpa key 401) |
| `popular` | `GET /anime/popular?period=all&page=1&per_page=20` | API key | 📄 dari root, belum teruji |
| `popular_today` | `GET /anime/popular?period=today&page=1&per_page=20` | API key | 📄 dari root, belum teruji |
| `popular_weekly` | `GET /anime/popular?period=weekly&page=1&per_page=20` | API key | 📄 dari root, belum teruji |
| `popular_monthly` | `GET /anime/popular?period=monthly&page=1&per_page=20` | API key | 📄 dari root, belum teruji |
| `recommendations` | `GET /anime/recommendations?page=1&per_page=20` | API key | 📄 dari root, belum teruji |
| `donghua` | `GET /anime/donghua?page=1&per_page=20` | API key | 📄 dari root, belum teruji |
| `movies` | `GET /anime/movies?page=1&per_page=20` | API key | 📄 dari root, belum teruji |
| `adult` | `GET /anime/adult?page=1&per_page=20` | API key | 📄 dari root, belum teruji |
| `schedule` | `GET /anime/schedule?day=senin` | API key | 📄 dari root, belum teruji |
| `genres` | `GET /anime/genres` | API key | ✅ 200 dengan key, 98 genre |
| `genres_adult` | `GET /anime/genres?adult=only` | API key | 🚫 diuji tanpa key → 401 |
| `by_genre` | `GET /anime/genre/action?page=1&per_page=20` | API key | 📄 dari root, belum teruji |
| `random` | `GET /anime/random?limit=10` | API key | 📄 dari root, belum teruji |
| `list` | `GET /anime/list?page=1&per_page=50` | API key | ✅ 200 dengan key, total 4.865 |
| `season` | `GET /anime/season?season=fall&year=2026&page=1&per_page=20` | API key | 📄 dari root, belum teruji |
| `upcoming` | `GET /anime/upcoming?page=1&per_page=20` | API key | 📄 dari root, belum teruji |
| `search` | `GET /anime/search?q=gintama&page=1&per_page=20` | API key | ✅ 200 dengan key |
| `suggest` | `GET /anime/suggest?q=naruto` | API key | 📄 dari root, belum teruji |
| `filter` | `GET /anime/filter?genre=action&status=completed&type=anime&page=1&per_page=20` | API key | 📄 dari root, belum teruji |
| `detail` | `GET /anime/detail?id=gintama-movie-3-yoshiwara-daienjou-sub-indo` | API key | ✅ 200 dengan key (id dari list) |
| `similar` | `GET /anime/similar?id=gintama-movie-3-yoshiwara-daienjou-sub-indo&limit=10` | API key | 📄 dari root, belum teruji |
| `trailer` | `GET /anime/trailer?id=gintama-movie-3-yoshiwara-daienjou-sub-indo` | API key | 📄 dari root, belum teruji |
| `episode_streams` | `GET /anime/episode?id=gintama-movie-3-yoshiwara-daienjou-sub-indo-ep-1` | API key | ✅ 200 dengan key, field stream ada (nilai tidak disimpan) |

## Endpoint komik

| Nama di root | Contoh path persis dari root | Auth | Status |
|---|---|---|---|
| `comic_popular` | `GET /comic/popular?period=trending&type=manga&lang=all&page=1&per_page=20` | API key | ✅ 200 dengan key |
| `comic_latest` | `GET /comic/latest?type=manhwa&lang=all&page=1&per_page=20` | API key | 📄 dari root, belum teruji |
| `comic_recent` | `GET /comic/recent?type=manhua&lang=all&page=1&per_page=20` | API key | 📄 dari root, belum teruji |
| `comic_recommendations` | `GET /comic/recommendations?slug=home` | API key | 📄 dari root, belum teruji |
| `comic_filter` | `GET /comic/filter?types=manhwa,manhua&genre=action&status=ongoing&sort=popularity&page=1&per_page=20` | API key | 📄 dari root, belum teruji |
| `comic_filters` | `GET /comic/filters` | API key | 📄 dari root, belum teruji |
| `comic_genres` | `GET /comic/genres` | API key | ✅ 200 dengan key |
| `comic_groups` | `GET /comic/groups?period=all&page=1&per_page=20` | API key | 📄 dari root, belum teruji |
| `comic_search` | `GET /comic/search?q=solo&types=manhwa&genre=action&status=ongoing&lang=all&page=1&per_page=20` | API key | 📄 dari root, belum teruji |
| `comic_suggest` | `GET /comic/suggest?q=solo+leveling&limit=6` | API key | 📄 dari root, belum teruji |
| `comic_similar` | `GET /comic/similar?id=<comic_id>` | API key | 📄 dari root, belum teruji |
| `comic_reviews` | `GET /comic/reviews?id=<comic_id>&limit=20` | API key | 📄 dari root, belum teruji |
| `comic_detail` | `GET /comic/detail?id=l9vj2-the-demon-king-overrun-by-heroes` | API key | ✅ 200 dengan key (id dari popular) |
| `comic_chapters` | `GET /comic/chapters?id=l9vj2-the-demon-king-overrun-by-heroes&lang=id&page=1&per_page=20&order=desc` | API key | 📄 dari root, belum teruji |
| `comic_read` | `GET /comic/read?id=11733822` | API key | 📄 dari root, belum teruji |

Catatan parameter hanya sejauh contoh di root dan uji di atas; nilai sah lain (mis. period, day, season, sort) belum terverifikasi. Endpoint `comic_read` tercatat keberadaannya saja dan belum diuji; nilai tautan stream `episode_streams` tidak disimpan proyek ini.
